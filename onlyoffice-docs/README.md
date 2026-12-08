# OnlyOffice Docs

Argo CD deploys the ONLYOFFICE Document Server through
`argocd/apps/workloads/onlyoffice-docs.yaml`.

This runs the standalone `onlyoffice/documentserver` image. It has no
database or cache of its own to wire up — it is a stateless conversion and
editing API that Nextcloud calls into.

## Secret

JWT validation is enabled (`JWT_ENABLED=true`), so every request to the
Document Server must carry a token signed with the same secret.

| Vault path | Secret | Keys |
| --- | --- | --- |
| `secret/onlyoffice-docs/jwt` | `onlyoffice-docs-secret` | `JWT_SECRET` |

    vault kv put secret/onlyoffice-docs/jwt JWT_SECRET=…

Nextcloud syncs the same Vault path into its own namespace as
`nextcloud-onlyoffice`, so rotating it in Vault updates both; restart both
pods afterwards.

## Storage

Three `emptyDir`s, one per directory the image declares as a volume, and no
PersistentVolumeClaim at all. That is what lets this pod run on either node:
the claim it used to have was `local-path-core`, which pinned it to
`fedora-server` (see the root README, "Storage").

| Mount | Holds | `sizeLimit` |
| --- | --- | --- |
| `/var/www/onlyoffice/Data` | a WOPI keypair and `ds_release_date`, regenerated on start | 64Mi |
| `/var/log/onlyoffice` | logs, rotated in-container and also tailed to stdout by the entrypoint | 512Mi |
| `/var/lib/onlyoffice/documentserver/App_Data/cache/files` | conversion cache for open sessions | 2Gi |

Measured before the change, the 10Gi claim held **264Ki** across all three.

An earlier version of this file said `Data` holds "keys used to encrypt the
cache" and "must persist across restarts". What is in it is the WOPI keypair,
and WOPI is not the protocol in use here — Nextcloud's connector calls the
classic API with JWT (`JWT_IN_BODY`). Document Server regenerates the pair when
it is missing, and a WOPI host would re-read the proof key from discovery
anyway. `Data` and the cache are wiped together, so whatever relationship they
have, the two can never end up out of step.

The strongest argument that this image needs no persistence is that it already
has almost none: everything under `/var/lib/onlyoffice/documentserver/App_Data`
*except* `cache/files` sits on the container's own writable layer and has never
survived a restart.

`sizeLimit` on each because an `emptyDir` lands on the node's root filesystem
rather than on the mirror — a runaway conversion cache should get this pod
evicted, not fill the OS disk.

Two of the image's volumes are intentionally **not** mounted here:

- `/usr/share/fonts` — a PVC mount starts empty and hides whatever the image
  ships at that path, which would strip the built-in fonts and break text
  rendering in converted documents. For custom fonts, add an `initContainer`
  that seeds a volume from the image before the main container starts, rather
  than mounting straight over `/usr/share/fonts`.
- `/var/www/onlyoffice/documentserver-example/public/files` — backs the
  built-in `/welcome` demo page only; not needed for real usage.

## Access

Served at `https://onlyoffice.k8s.internal.smigorx.eu`, TLS terminated at
Traefik, backend plain HTTP (same pattern as the other apps in this repo).
There's no login page — access control is the JWT secret above plus whatever
network boundary `*.k8s.internal.smigorx.eu` already sits behind.
