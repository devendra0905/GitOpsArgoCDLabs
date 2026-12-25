# GitOpsArgoCDLabs

## Release Notes

**Date** - **24 December 2026**

- Create ArgoCD & GitOps commands (Basic to Advanced) reference document.

---
**Date** - **24 December 2026**

- Added `sample-app/deployment.yaml` with a 2-replica `nginx:1.27` Deployment (`nginx-gitops`).
- Added `sample-app/service.yaml` defining a `ClusterIP` Service (`nginx-gitops-svc`) on port `80`.
- Added `argocd-app/application.yaml` ArgoCD `Application` manifest configured with automated sync (`prune: true` and `selfHeal: true`) tracking the `master` branch.

---
**Date** - **24 December 2026**

- Initial standardized repository setup.
- Pre-configured centralized GitHub Actions workflows (gh-pages, Lint, Security Scan).
- Configured standard branch structure (`master`, `release`) and automated GitHub Pages deployment.

---

For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
