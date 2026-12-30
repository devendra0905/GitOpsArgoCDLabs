# GitOpsArgoCDLabs

## Release Notes

**Date** - **30 December 2026**

Production GitOps Manifests & Documentation Sync
- Added `argocd-app/project.yaml` defining a restricted `AppProject` (`sample-project`) with source repo, destination namespace, and resource whitelists.
- Added `argocd-app/application-automated.yaml` demonstrating automated sync (`prune: true`, `selfHeal: true`), `CreateNamespace=true`, and exponential retry backoff.
- Synced `README.md` repository structure with actual paths (`argocd-app/`, `sample-app/`, and `doc/argocd-commands.txt`).

---
**Date** - **28 December 2026**

ArgoCD Installation & Web UI Setup (Kubernetes v1.37.4)
- Verified active 4-node kubeadm cluster (`master-ec2-instance` control-plane + 3 worker nodes in `ap-southeast-2`) by setting the `kubernetes-admin@kubernetes` kubeconfig context.
- Created the `argocd` namespace and deployed ArgoCD (`stable` manifests) with all 7 core pods running (`1/1 Ready`).
- Note: Encountered client-side annotation size limit on `applicationsets.argoproj.io` CRD; documented `--server-side` apply as the fix.
- Retrieved the initial `admin` credentials securely from `argocd-initial-admin-secret`.
- Patched `argocd-server` Service to `NodePort` (`80:30322/TCP`, `443:31303/TCP`) and verified ArgoCD Web UI login in the browser.

---
**Date** - **24 December 2026**

- Create ArgoCD & GitOps commands (Basic to Advanced) reference document.

---
**Date** - **24 December 2026**

- Added `sample-app/deployment.yaml` with a 2-replica `nginx:1.27` Deployment (`nginx-gitops`).
- Added `sample-app/service.yaml` defining a `ClusterIP` Service (`nginx-gitops-svc`) on port `80`.
- Added `argocd-app/application.yaml` ArgoCD `Application` manifest configured with automated sync (`prune: true` and `selfHeal: true`) tracking the `master` branch.

---
**Date** - **24 December 2026**

- Initialized repository with standardized template files and documentation.
- Configured standard branches (`master`, `release`) and automated GitHub Pages deployment.
- Pre-configured centralized, reusable GitHub Actions workflows connected to `CentralGitHubWorkflow`.

---
For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
