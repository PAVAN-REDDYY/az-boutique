# Upstream source

| | |
|---|---|
| Project | Online Boutique (microservices-demo) |
| Source | https://github.com/GoogleCloudPlatform/microservices-demo |
| Commit copied | c7cb6d5bfd6ea3aed768634ebbcb98cb7a523712 |
| Commit date | 2026-10-27 |
| Release | "Release v0.10.7", commit 38e7348e. The only differences from the commit copied are 2 files in `.github/workflows/`, which we do not copy. |
| Copied on | 2026-11-29 |
| Licence | Apache-2.0 (see `LICENSE` in this folder) |

## Copied
`src/`, `protos/`, `kubernetes-manifests/`, `kustomize/`, `helm-chart/`, `release/`, `skaffold.yaml`, `LICENSE`, `README.md`

## Not copied, and why
- `.git`, `.github`: upstream's history and automation. We have our own.
- `terraform/`: builds Google's GKE. We write our own Azure Terraform.
- `cloudbuild.yaml`: runs on Google's build service only.
- `istio-manifests/`: a service mesh we haven't chosen to add. It could come back in Phase 7.
- `docs/`: upstream images and guides. Read them upstream when needed.

## Local changes
None yet. Every change to files in this folder is listed here, one line each.

## Updating from upstream
Compare the newer upstream commit against the one above, review the differences, and apply what we want by hand in a pull request. Then update the commit hash here.
