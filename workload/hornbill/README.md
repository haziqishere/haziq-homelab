# Hornbill

Self-hosted video editor. Deployed from the upstream Helm chart
(`github.com/awanlabs/hornbill`, `deploy/helm/hornbill`) by the `hornbill`
ArgoCD Application in `bootstrap/argocd-applications.yaml`, using
[`values.yaml`](values.yaml) from this folder. This folder is also synced as a
kustomize source (`namespace.yaml`).

- URL: https://hornbill.haziqhakimi.online (Traefik ingress)
- Node: everything pinned to `haziq-homelab` (amd64-only images, local-path RWO library)
- PVCs: `hornbill-library` (media), `data-hornbill-postgres-0`, `hornbill-backups` — kept on uninstall

## First install

1. Create the Application (once): copy the `hornbill` document out of
   `bootstrap/argocd-applications.yaml` and `kubectl apply -f` it (applying the
   whole file would re-create apps that are no longer live). Namespace
   (`namespace.yaml`) and Postgres Secret (from `postgres.auth.password` in
   `values.yaml`) are created by the sync.
2. Open the URL and create the admin account.

## Upgrading

Bump `targetRevision` in the Application and `image.tag` / `webImage.tag` in
`values.yaml` together. Once releases are tagged, switch both to the release
tag (e.g. `v0.1.0-alpha.1` / `0.1.0-alpha.1`).
