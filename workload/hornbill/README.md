# Hornbill

Self-hosted video editor. The `hornbill` ArgoCD Application syncs this folder
(namespace + [`application.yaml`](application.yaml)). That child Application,
`hornbill-chart`, deploys the upstream Helm chart (`github.com/awanlabs/hornbill`,
`deploy/helm/hornbill`) with [`values.yaml`](values.yaml).

- URL: https://hornbill.haziqhakimi.online (Traefik ingress)
- Node: everything pinned to `haziq-homelab` (amd64-only images, local-path RWO library)
- PVCs: `hornbill-library` (media), `data-hornbill-postgres-0`, `hornbill-backups` — kept on uninstall

## First install

1. Create the `hornbill` Application pointing at `workload/hornbill` (UI, or the
   `hornbill` document in `bootstrap/argocd-applications.yaml`). Namespace,
   chart and Postgres Secret (from `postgres.auth.password`) follow from sync.
2. Open the URL. No default login: the first account created is the admin.

## Upgrading

Bump `targetRevision` in `application.yaml` and `image.tag` / `webImage.tag` in
`values.yaml` together. Once releases are tagged, switch both to the release
tag (e.g. `v0.1.0-alpha.1` / `0.1.0-alpha.1`).
