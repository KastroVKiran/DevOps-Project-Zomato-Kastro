# Zomato Clone: End-to-End DevOps Pipeline

A React based Zomato clone deployed through a complete CI/CD and GitOps workflow:
**GitHub → Jenkins → SonarQube → Trivy → Docker Hub → ArgoCD → Kubernetes → Prometheus + Grafana**

> Based on the original project by [KastroVKiran](https://github.com/KastroVKiran/DevOps-Project-Zomato-Kastro).
> I rebuilt the whole setup on my own AWS EC2 instance, adapted the pipeline (own Docker Hub, own Jenkinsfile, GitOps deploy with ArgoCD) and fixed the issues I hit along the way (see *Challenges and Fixes*).

---

## Architecture

```
Developer ──push──▶ GitHub ──▶ Jenkins (CI)
                                 │
                                 ├─ SonarQube      (code quality)
                                 ├─ Trivy          (file + image scan)
                                 ├─ Docker build
                                 └─ Push image ──▶ Docker Hub
                                                      │
GitHub (Kubernetes manifests) ──▶ ArgoCD (GitOps CD) ─┴─▶ Kubernetes (k3s)
                                                            │
                                         Prometheus + Grafana (monitoring)
```

## Tech Stack

| Area | Tool |
|---|---|
| Source control | GitHub |
| CI | Jenkins (Pipeline from SCM) |
| Code quality | SonarQube |
| Security scanning | Trivy (filesystem and image) |
| Containers | Docker, Docker Hub |
| Orchestration | Kubernetes (k3s) |
| GitOps CD | ArgoCD |
| Monitoring | Prometheus, Grafana (kube-prometheus-stack via Helm) |
| Cloud | AWS EC2 (Ubuntu 24.04) |

## Project Stages

### Stage 1: CI and Docker deployment
1. Jenkins pulls the code from GitHub (`jenkinsfile` in this repo).
2. SonarQube analyses the code and checks the quality gate.
3. `npm install` installs dependencies.
4. Trivy scans the filesystem and the built image. Reports are archived in Jenkins.
5. Docker image is built and pushed to Docker Hub (`dps9760/zomato`).

### Stage 2: Kubernetes, GitOps and monitoring
1. k3s cluster runs the app using the manifests in `Kubernetes/` (Deployment and NodePort Service).
2. ArgoCD watches the `Kubernetes/` folder in this repo and keeps the cluster in sync with Git (auto sync, prune and self heal enabled).
3. Prometheus and Grafana (installed with Helm) show cluster, node and pod metrics.

## Repository Structure

```
.
├── Dockerfile          # Node 16 image, builds the React app
├── jenkinsfile         # CI pipeline
├── Kubernetes/
│   ├── deployment.yaml # Zomato deployment
│   └── service.yaml    # NodePort service (30001)
├── public/
├── src/
└── package.json
```

## Ports Used

| Service | Port |
|---|---|
| Jenkins | 8080 |
| SonarQube | 9000 |
| Zomato app (NodePort) | 30001 |
| Grafana | 32000 |
| Prometheus | 32001 |
| ArgoCD | 32002 |

Restrict these in the AWS Security Group to your own IP where possible.

## How to Run (summary)

1. **Server:** EC2 Ubuntu 24.04, add swap, install Docker.
2. **Jenkins:** install Java and Jenkins (use the current 2026 repository signing key), add plugins: SonarQube Scanner, NodeJS, Docker Pipeline.
3. **SonarQube:** run `sonarqube:lts-community` in Docker (set `vm.max_map_count=262144`), create a token.
4. **Trivy:** install from the Aqua Security apt repository.
5. **Jenkins config:**
   - Credentials: `Sonar-token` (secret text), `docker` (Docker Hub user + access token with Read and Write).
   - Tools: NodeJS `node18`, SonarQube Scanner `sonar-scanner`.
   - System: SonarQube server `sonar-server`.
   - Job: Pipeline script from SCM, Script Path `jenkinsfile`.
6. **Kubernetes:** install k3s and Helm, then `kubectl apply -f Kubernetes/`.
7. **Monitoring:** `helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace`
8. **ArgoCD:** install in the `argocd` namespace, create an application with path `Kubernetes`, destination namespace `default`, and auto sync enabled.

## Screenshots

<!-- Add your screenshots here -->
| | |
|---|---|
| Jenkins pipeline (all stages green) | `docs/jenkins.png` |
| SonarQube report | `docs/sonarqube.png` |
| ArgoCD (Synced and Healthy) | `docs/argocd.png` |
| Grafana dashboard | `docs/grafana.png` |
| Running application | `docs/app.png` |

## Challenges and Fixes

| Problem | Cause | Fix |
|---|---|---|
| Jenkins apt install failed with `NO_PUBKEY` | Jenkins rotated its repository signing key | Used the new `jenkins.io-2026.key` |
| Jenkins service kept failing to start | Java version mismatch and systemd start limit | Installed the required Java version, ran `systemctl reset-failed` |
| Docker push failed: insufficient scopes | Docker Hub token was read-only | Created a Read and Write token |
| `InvalidImageName` pods | Placeholder left in `deployment.yaml` | Fixed the image name |
| ArgoCD pods stuck, Redis `i/o timeout` | 4 GB RAM was not enough for everything, and network policies blocked traffic | Upgraded the instance, removed the ArgoCD network policies |
| ArgoCD: `app path does not exist` | Path typo, and Linux paths are case sensitive | Used `Kubernetes` exactly |
| Jenkins: `Unable to find Jenkinsfile` | File is named `jenkinsfile` (lowercase) | Set Script Path to `jenkinsfile` |

## What I Learned

- How CI and CD are separated: Jenkins builds and tests, ArgoCD deploys from Git.
- Why GitOps helps: Git is the single source of truth, drift is corrected automatically, rollback is a git revert.
- Debugging real infrastructure problems (memory pressure, DNS, permissions, case sensitivity).

## Future Improvements

- Tag images with the build number instead of `latest`, and let Jenkins update the manifest so the whole flow is automatic.
- GitHub webhook to trigger builds on every push.
- Provision the infrastructure with Terraform and move to Amazon EKS.
- Add OWASP Dependency-Check and Docker Scout stages on a larger machine.

## Credits

Original project and tutorial by [KastroVKiran](https://github.com/KastroVKiran/DevOps-Project-Zomato-Kastro).
