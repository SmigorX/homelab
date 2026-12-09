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

The image is `ghcr.io/fuzzygrim/yamtrack:latest`, so a pod restart can pull a
newer release.
