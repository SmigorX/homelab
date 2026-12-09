# Yamtrack

Argo CD deploys Yamtrack and its Redis through
`argocd/apps/workloads/yamtrack.yaml`, published at
`yamtrack.k8s.internal.smigorx.eu`.

## Secrets

| Vault path | Secret | Keys |
| --- | --- | --- |
| `secret/yamtrack/app` | `yamtrack-secrets` | `secret` |
| `secret/yamtrack/oidc` | `yamtrack-oidc-secrets` | `SOCIALACCOUNT_PROVIDERS` |

`secret` is Django's secret key. Replacing it invalidates sessions and other
signed state.

    vault kv put secret/yamtrack/app secret=…

## Authentik OIDC

`SOCIALACCOUNT_PROVIDERS` is the whole django-allauth provider list as JSON,
with the client secret inside it:

    {"openid_connect": {"OAUTH_PKCE_ENABLED": true, "APPS": [{
      "provider_id": "authentik",
      "name": "Authentik",
      "client_id": "yamtrack",
      "secret": "<client secret>",
      "settings": {"server_url": "https://auth.k8s.internal.smigorx.eu/application/o/yamtrack/.well-known/openid-configuration"}
    }]}}

The Authentik provider is a public client with PKCE, but it still carries
`yamtrack-client-secret` from `secret/authentik/oidc`; keep the two equal.
Write the Authentik half first, with `patch` — see
[authentik/README.md](../authentik/README.md#adding-an-oidc-application).

Local authentication stays enabled, so an existing user can link their
Authentik identity under **Settings → Accounts**.

## Storage

`yamtrack-data` (5Gi), `local-path-core`, holds the SQLite database with
everything tracked. That claim is why the app pod carries
`nodeSelector: kubernetes.io/hostname: fedora-server`.

Redis has no claim and no volume. It had a 1Gi `local-path-core` one, described
here as holding "the task queue"; inspected before it was dropped, it held 488
keys of which **486 carried a TTL** averaging about five hours, so it was
overwhelmingly a cache. The two keys without a TTL look like kombu bindings, so
what a restart can actually lose is an import that is in flight. Persistence is
off at the server (`--save "" --appendonly no`) rather than pointed at an
`emptyDir`, since an `emptyDir` dies with the pod anyway and this way a cache
never touches the node's disk. The redis pod is therefore not pinned to a node.

### A redis restart breaks search until Yamtrack is restarted too

Searching returns **HTTP 500** with `redis.exceptions.NoScriptError: No matching
script. Please use EVAL.` whenever redis has restarted since Yamtrack started.
The fix is one command:

    kubectl --context default -n yamtrack rollout restart deploy/yamtrack

Yamtrack rate-limits its calls out to TMDB with `pyrate_limiter`, whose redis
bucket does `SCRIPT LOAD` once, keeps the returned SHA in process memory, and
calls `EVALSHA` from then on. Redis keeps its script cache **in memory only** —
neither RDB nor AOF persists it — so a redis restart empties it while the
application goes on sending a SHA that no longer resolves, and the library does
not reload the script when that fails.

So this is not caused by persistence being off; it would happen the same way
with an AOF. What changed is the exposure: redis used to be pinned beside the
app on `fedora-server`, where a node reboot restarted both and the app
reloaded its script on the way back up. Unpinned, redis can restart on its own
on the other node and leave the app holding a stale SHA. The trade was accepted
for 64Mi of requests on the busier node, with the symptom and the one-line cure
written down here rather than rediscovered from a 500.

The image is `ghcr.io/fuzzygrim/yamtrack:latest`, so a pod restart can pull a
newer release.
