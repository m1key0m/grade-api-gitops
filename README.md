# grade-api-gitops

GitOps manifests for deploying three apps to Kubernetes. Each app has a Deployment and a Service; images are pinned by commit SHA and updated by automation.

## Apps

| App | Image | Container port | Service |
| --- | --- | --- | --- |
| grade-submission-api | `ghcr.io/m1key0m/kubernetes-cicd-tutorial` | 3000 | ClusterIP :80 |
| flask-app | `ghcr.io/m1key0m/kubernetes-cicd-tutorial/flask-app` | 5070 | NodePort 30081 |
| todo-app | `ghcr.io/m1key0m/kubernetes-cicd-tutorial/todo-app` | 5000 | NodePort 30080 |

All three run a single replica — the flask-app products and todo-app tasks are stored in memory. Images are pulled from GHCR using the `ghcr-secret` image pull secret. The grade-submission-api requests 128Mi / 250m and is limited to 256Mi / 500m.

## Deploy

```bash
kubectl apply -f deployment.yaml
kubectl apply -f flask-app/
kubectl apply -f todo-app/
```

## How updates work

Image tags are pinned to commit SHAs. When a new image is built, automation updates the tag in the manifest, and applying the manifests (or your GitOps controller syncing this repo) rolls out the new version.
