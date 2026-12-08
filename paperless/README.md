# Paperless-ngx

Argo CD deploys Paperless-ngx through `argocd/apps/workloads/paperless.yaml`,
published at `paperless.k8s.internal.smigorx.eu`: the app, a Valkey task
broker, and a CloudNativePG `Cluster` for PostgreSQL.

## Storage

| Claim | Size, class | Holds |
| --- | --- | --- |
| `paperless-data` | 50Gi nominal, static PV over NFS (`manifests/pv.yaml`) | `media/` (the documents), `data/` (search index, classifier), `consume/`, `export/` |
| `Cluster/paperless-postgres` | 20Gi, `local-path-core` | tags, correspondents, metadata, users |

A restore needs both: the database without `media/` points at missing files,
and `media/` without the database is a pile of unnamed PDFs. `data/` is not in
that sentence — it is a search index and a classifier model, rebuildable from
the other two with `document_index reindex` and `document_create_classifier`.

The size is nominal because NFS enforces no quota; it only has to be at least
the claim's request for the two to bind. The tree is ~30M today, of which
`media/` is 7.6M over 13 documents.

## Runs on either node

Everything above is one volume, served over NFS from `fedora-server`, and that
is the point: an `nfs:` PersistentVolume carries no `nodeAffinity`, so nothing
here ties the pod to a node. Paperless moved off `fedora-server` because that
node was at 74% of its requestable memory while `fedora-server-2` sat at 31%,
and OCR — Tesseract and Ghostscript, which is what the 2Gi limit is for — is
better placed on the six-core node.

**The documents stay on `md0`, the HDD mirror, wherever the pod runs.**
`fedora-server-2`'s disk is not in the RAID and there are no backups yet, so
`media/` is served over the network rather than moved onto an unmirrored disk.

**Why not Jellyfin's split.** Jellyfin keeps its SQLite database on its node's
own disk and takes only media over NFS, because that database must not go over
NFS. The equivalent here would be `data/`, whose Whoosh index does use lock
files — but it is 332K over 13 documents, and the text it indexes lives in the
database (`documents_document.content`, 45 kB in total). A local volume would
have bought a marginally faster index at the price of `nodeAffinity` pinning
the pod to one node, which is the thing this arrangement exists to avoid. If
the index ever does misbehave over NFS, the exit is an `emptyDir` plus an init
container running `document_index reindex`; the residual risk is a lock file
left behind by an ungraceful kill, removed by hand from `data/index`.

**`strategy: Recreate` is load-bearing.** Kubernetes does not attach `nfs:`
volumes, so the PV's `ReadWriteOnce` is never enforced — it is a declaration of
intent. `Recreate` is the only thing keeping one writer on the index: under
`RollingUpdate` with no node pin, the surge pod could land on the other node
and write the same index in parallel.

**`PAPERLESS_CONSUMER_POLLING`.** `inotify` does not cross an NFS client
boundary, so a file written into `consume/` on `fedora-server` raises no event
on the node running the pod. Nothing feeds that directory from outside today —
samba exports only `/mnt/nas/core/SMB` — but polling keeps that from becoming a
silent trap later.

The pod only *prefers* `fedora-server-2`, through
`preferredDuringSchedulingIgnoredDuringExecution` rather than a `nodeSelector`.
Falling back to `fedora-server` means mounting NFS from the node it is running
on, which can deadlock under memory pressure; that is acceptable only in the
degraded case, which is also why there is a preference at all instead of no
affinity.

The tree was copied out of the old `local-path-core` claim rather than moved, so
`/mnt/nas/core/k3s/pvc-39e08338-…_paperless_paperless-data` is still in place
and its PV is `Released`. It is a snapshot as of the move, not a live backup.

`/mnt/nas/core/paperless-prek3s` is older still, and unrelated to that move: the
data directory of the install that preceded this one, left behind when Paperless
was redeployed in August 2026 and its documents re-uploaded by hand. It held
seven documents. The six PDFs among them are all in the cluster - matching ids 1
to 6 - but the one `.txt` is not, and no original in the current library is a
`.txt`. That is why the directory was renamed aside to free this path, rather
than deleted.

### The export

`fedora-server` exports `/mnt/nas/core/paperless` to **both** node addresses,
because the NFS client is the kubelet of whichever node the pod lands on. The
export lives in `/etc/exports.d/paperless.exports`, beside Jellyfin's:

    /mnt/nas/core/paperless 192.168.1.90(rw,sync,no_subtree_check,no_root_squash,mp=/mnt/nas/core) 192.168.1.10(rw,sync,no_subtree_check,no_root_squash,mp=/mnt/nas/core)

- The path sits beside `/mnt/nas/core/immich_library` and `/mnt/nas/core/SMB`,
  deliberately outside `/mnt/nas/core/k3s`: that directory belongs to
  local-path-provisioner, and exporting a `pvc-<uuid>` path would break the
  moment the claim were recreated.
- `mp=/mnt/nas/core` is the NFS counterpart of `hostPath.type: Directory`: the
  share is not exported while the core pool is unmounted, so the pod waits in
  `ContainerCreating` instead of booting onto an empty library.
- `no_root_squash` is required, not convenience, and is the one place this
  export is weaker than `jellyfin.exports` — which can afford `ro,root_squash`.
  The paperless-ngx entrypoint starts as root and fixes ownership of its
  directories before dropping to the `paperless` user; against a squashed root
  that `chown` fails with `EPERM`, even where the ownership is already correct.
  It grants the client's root real root on this one directory: two trusted hosts
  on the LAN in the same administrative domain, which is what the `hostPath` it
  replaced already assumed.
- An NFS mount is `nfs_t`, not `container_file_t`, so the `semanage fcontext`
  recipe in the root README does not apply here. Container access depends on the
  `virt_use_nfs` boolean, which has to be on **both** nodes — including
  `fedora-server`, or the fallback lands in `CrashLoopBackOff` with permission
  denied at the worst possible moment.

## Secrets

| Vault path | Secret | Keys |
| --- | --- | --- |
| `secret/paperless/postgres` | `paperless-postgres-app` | `username`, `password` |
| `secret/paperless/app` | `paperless-secret` | `PAPERLESS_SECRET_KEY` |
| `secret/paperless/oidc` | `paperless-oidc` | `config`, `client-secret` |

`paperless-postgres-ca` is deliberately not in that table: CloudNativePG owns
it and regenerates it.

    vault kv put secret/paperless/postgres username=paperless password=…
    vault kv put secret/paperless/app PAPERLESS_SECRET_KEY=…

## Authentik OIDC

Paperless reads its OIDC client from `PAPERLESS_SOCIALACCOUNT_PROVIDERS`, a
JSON blob for django-allauth, so `config` holds the whole thing with the client
secret inside it:

    {"openid_connect": {"APPS": [{
      "provider_id": "authentik",
      "name": "Authentik",
      "client_id": "paperless",
      "secret": "<client secret>",
      "settings": {"server_url": "https://auth.k8s.internal.smigorx.eu/application/o/paperless/.well-known/openid-configuration"}
    }]}}

The secret inside it must stay equal to `paperless-client-secret` in
`secret/authentik/oidc`. Write the Authentik half first, with `patch` — see
[authentik/README.md](../authentik/README.md#adding-an-oidc-application):

    vault kv patch secret/authentik/oidc paperless-client-secret=…
    vault kv put secret/paperless/oidc client-secret=… config=@config.json

`PAPERLESS_SOCIAL_AUTO_SIGNUP` creates a Paperless account on first login
through Authentik.
