# Guestbook GitOps

This repository defines how Argo CD deploys a FastAPI guestbook and its MySQL database to a local Kubernetes cluster. It is the deployment source for my [MLOps MENA Kubernetes lab](https://github.com/lamabarhoom/Kubernetes-Course-Tasks/tree/main/Kubernetes-Course-Tasks/Task-5). The application code, image build instructions, and test screenshots live in the lab repository.

**[Development values](environments/dev/values.yaml)** · **[Helm chart](charts/webapp-stack/)** · **[Argo CD Application](argocd/application.yaml)**

## A release, a rollback, and a recovery

I used three commits to test whether Git could drive both deployment and recovery. The image tag and readiness path moved together so that Kubernetes would probe an endpoint supported by the deployed image.

| Change | Desired API image | Readiness check |
| --- | --- | --- |
| [Release](https://github.com/lamabarhoom/webapp-gitops/commit/b8df579c48e0accae804d5f3880fd718565f84ed) | `webapp-api:task5` | `/ready` |
| [Revert the release](https://github.com/lamabarhoom/webapp-gitops/commit/ccc5a5802f9a7a1b8e15cdafe764a133fc097ec0) | `webapp-api:task3` | `/health` |
| [Reapply the release](https://github.com/lamabarhoom/webapp-gitops/commit/fafb77c92f94581d232c87733259f1df2aea1df7) | `webapp-api:task5` | `/ready` |

The lab recorded **zero failed HTTP requests** during the [rolling update](https://github.com/lamabarhoom/Kubernetes-Course-Tasks/blob/main/Kubernetes-Course-Tasks/Task-5/screenshots/09-zero-downtime-rolling-release.png) and the [node drain](https://github.com/lamabarhoom/Kubernetes-Course-Tasks/blob/main/Kubernetes-Course-Tasks/Task-5/screenshots/12-node-drain-with-pdb.png). These observations cover those two test runs.

## How a change reaches the cluster

```mermaid
flowchart TD
    A[main branch] --> B[charts/webapp-stack]
    A --> C[environments/dev/values.yaml]
    B --> D[Argo CD renders the Helm chart]
    C --> D
    D --> E[webapp-stack namespace]
    E --> F[FastAPI service and two API Pods]
    F -->|Writes| G[MySQL primary]
    F -->|Reads| H[Two MySQL replicas]
```

The `webapp` Application in the `argocd` namespace watches `main`. Argo CD renders the chart with the development overrides and reconciles the result with the local cluster. Automated pruning removes managed resources that disappear from the desired state. [Self-healing](https://github.com/lamabarhoom/Kubernetes-Course-Tasks/blob/main/Kubernetes-Course-Tasks/Task-5/screenshots/10-argocd-self-healing.png) corrects manual changes to managed resources.

For a lasting rollback, revert the release change in Git. A manual edit to the live Deployment can be overwritten at the next reconciliation.

### What keeps the API available?

- **Traffic routing.** The [Deployment](charts/webapp-stack/templates/webapp.yaml) uses `/health` for startup and liveness. In the current development configuration, `/ready` also checks database connectivity before a Pod receives traffic.
- **Rolling updates.** With two desired API replicas, `maxSurge: 1` allows one extra Pod while `maxUnavailable: 0` keeps the rollout waiting for a ready replacement.
- **Voluntary disruptions.** The [PodDisruptionBudget](charts/webapp-stack/templates/pdb.yaml) requires at least one available API Pod during voluntary evictions. It does not protect the MySQL volume from node failure.

## Inspect the chart without a cluster

With Git and Helm installed, run the following commands from a terminal. They render the API resources locally without applying them.

```bash
git clone https://github.com/lamabarhoom/webapp-gitops.git
cd webapp-gitops
helm lint ./charts/webapp-stack -f environments/dev/values.yaml
helm template webapp ./charts/webapp-stack \
  --namespace webapp-stack \
  -f environments/dev/values.yaml \
  --show-only templates/webapp.yaml
```

Look for the `webapp-api:task5` image, two replicas, and the readiness path `/ready`.

## Reproduce the lab

> [!WARNING]
> The chart contains hard-coded lab credentials. Treat them as public. Replace them with privately managed credentials before deploying your own copy. Never commit real passwords.

1. **Prepare the cluster.** Follow [the database lab](https://github.com/lamabarhoom/Kubernetes-Course-Tasks/tree/main/Kubernetes-Course-Tasks/Task-3) and [the GitOps lab](https://github.com/lamabarhoom/Kubernetes-Course-Tasks/tree/main/Kubernetes-Course-Tasks/Task-5) for the Minikube setup, image builds, and Argo CD installation. Make sure the target namespace `webapp-stack` exists and the nodes can access `webapp-api:task5` and `webapp-mysql:task3`.
2. **Check storage placement.** Run `kubectl get nodes`. The development override selects `task-3-m02` for the [node-local volume](charts/webapp-stack/templates/storage.yaml). Set `storage.nodeName` in your copy to the node holding your data. Changing the name does not move the data.
3. **Point Argo CD to your fork.** Update `spec.source.repoURL` in your copy of the Application manifest. Push your changes to the branch it tracks. Review pruning and self-healing before applying the manifest in a disposable lab cluster.

```bash
kubectl apply -f argocd/application.yaml
kubectl -n argocd get application webapp
kubectl -n webapp-stack get pods
kubectl -n webapp-stack rollout status deployment/webapp-api
```

Once the Application reports `Synced` and `Healthy`, forward the API service in one terminal:

```bash
kubectl -n webapp-stack port-forward service/webapp-api 8080:80
```

In another terminal, check both endpoints:

```bash
curl -fsS http://localhost:8080/health
curl -fsS http://localhost:8080/ready
```

If the process responds but readiness fails, inspect the database Pods and the `mysql-read` and `mysql-write` Services. If a Pod is pending, check the volume’s node affinity against your cluster’s actual node names.
