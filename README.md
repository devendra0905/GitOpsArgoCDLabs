# GitOpsArgoCDLabs

GitOps and ArgoCD practice repository covering cluster installation, AppProject RBAC isolation, automated sync policies, and sample Kubernetes workloads under `devendra0905`.

## Repository Structure

* `.github/` — Centralized configuration and reusable GitHub Actions workflows connected to `CentralGitHubWorkflow`.
* `argocd-app/` — ArgoCD Application and Project manifests
  * `application.yaml` — Standard ArgoCD Application manifest
  * `project.yaml` — Custom `AppProject` restricting source repos, destination namespaces, and allowed resources
  * `application-automated.yaml` — Automated sync policy with `prune`, `selfHeal`, `CreateNamespace=true`, and retry backoff
* `sample-app/` — Target Kubernetes workload manifests
  * `deployment.yaml` — Sample application Deployment
  * `service.yaml` — Sample application Service
* `doc/` — Supporting documentation and command references
  * `argocd-commands.txt` — ArgoCD CLI and troubleshooting commands
* `README.md` — Project overview and documentation
* `releasenotes.md` — Release notes and update history

## Branch Strategy

* `master` — protected production/main branch
* `release` — working branch for changes and Pull Requests
* `gh-pages` — auto-generated release notes site

## Quick Start

    kubectl apply --server-side -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
    kubectl apply -f argocd-app/project.yaml
    kubectl apply -f argocd-app/application-automated.yaml

For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
