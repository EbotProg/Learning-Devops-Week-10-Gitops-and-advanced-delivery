# Week 10: GitOps + Advanced Delivery (ArgoCD)

> **Milestone: a GitOps-driven EKS cluster.**
>
> - Install **ArgoCD** on EKS and connect it to the Git repo holding the Week 9 Helm chart.
> - Prove **self-healing**: change a Deployment's replica count with `kubectl` and watch ArgoCD revert it.
> - Practise a **rollback by `git revert`**.
>
> **Deliverables:** the ArgoCD Application manifest ([`argocd/crud-prod.yaml`](argocd/crud-prod.yaml)), plus recordings of self-healing and rollback-by-git-revert ([`recordings/`](recordings/)).
>
> **Result:** a manual scale to 5 replicas was reverted to Git's value (2) in **3 seconds**. A bad release was rolled back by **reverting the commit**: ArgoCD redeployed the previous version in **1 second**, with no user impact.

---

## 1. What changed compared with Week 9

|                         | Week 9 (push)                            | Week 10 (pull / GitOps)                                  |
| ----------------------- | ---------------------------------------- | -------------------------------------------------------- |
| Who deploys             | Me, running `helm upgrade`               | **ArgoCD**, running **inside** the cluster               |
| Source of truth         | Whatever was last applied                | **The Git repo** (`charts/crud` + `values-prod.yaml`)    |
| Manual `kubectl` change | Stays until someone notices              | **Reverted automatically** (self-heal)                   |
| Release                 | `helm upgrade --set image.tag=…`         | Change the tag in Git → commit → push                    |
| Rollback                | `helm rollback` / `kubectl rollout undo` | **`git revert`**, the same as any other change           |
| Audit trail             | Shell history                            | `git log` + ArgoCD's sync history (commit, author, time) |

```
 developer ──git push──► GitHub (Week 9 repo: charts/crud, values-prod.yaml)
                                   ▲
                                   │ polls / Refresh, then renders the Helm chart
                         ┌─────────┴──────────┐
                         │  ArgoCD (in EKS)   │──applies──► namespace crud
                         │  auto-sync         │            (Deployments, HPA, Ingress,
                         │  prune + selfHeal  │◄─watches──  ExternalSecret …)
                         └────────────────────┘
```

---

## 2. The Application manifest (deliverable)

[`argocd/crud-prod.yaml`](argocd/crud-prod.yaml):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: crud
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io # deleting the app also deletes its objects
spec:
  project: default
  source:
    repoURL: https://github.com/EbotProg/Learning-Devops-Week-9-Kubernetes-Fundamentals-and-Amazon-EKS.git
    targetRevision: main
    path: charts/crud
    helm:
      valueFiles: [values-prod.yaml]
  destination:
    server: https://kubernetes.default.svc # "this cluster"
    namespace: crud
  syncPolicy:
    automated:
      prune: true # remove what was removed from Git
      selfHeal: true # undo manual changes
    syncOptions: [CreateNamespace=true]
```

| Field         | Meaning                                                                                                             |
| ------------- | ------------------------------------------------------------------------------------------------------------------- |
| `source`      | **Where** the desired state lives: this repo, branch `main`, folder `charts/crud`, rendered with `values-prod.yaml` |
| `destination` | **Where** it runs: this cluster, namespace `crud`                                                                   |
| `automated`   | New commits are applied without clicking Sync                                                                       |
| `prune`       | Objects deleted from Git are deleted from the cluster                                                               |
| `selfHeal`    | Changes made directly in the cluster are reverted to Git's version                                                  |
| finalizer     | Deleting the Application cleans up everything it deployed (used at cleanup: it removed the Ingress, and so the ALB) |

---

## 3. Steps

```bash
# install (CloudShell)
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# UI from my PC (auto-restarting tunnel; the UI is never exposed publicly)
while ($true) { kubectl port-forward svc/argocd-server -n argocd 8080:443; Start-Sleep 1 }

# hand the running app over to ArgoCD
kubectl apply -f argocd/crud-prod.yaml
kubectl delete secret -n crud -l owner=helm,name=crud   # remove Helm's release record only
```

ArgoCD **adopted** the objects Helm had created in Week 9 (same names). The ALB, DNS and running pods were untouched: the objects in the tree are "an hour" old.

---

## 4. Evidence

### 4.1 ArgoCD installed and the app adopted

![before](screenshots/W10-00-argocd-v3.6.3-empty-before-app.png)
_ArgoCD v3.6.3, before the Application existed._

![tile](screenshots/W10-01-app-tile-synced-healthy.png)
_`crud`: **Healthy + Synced**, repo `charts/crud`, revision `main`, destination in-cluster / `crud`._

![tree](screenshots/W10-02-app-tree-view.png)
_Synced to `main (813d362)`, auto-sync enabled. The tree shows every object the chart created: ConfigMaps, Services, Deployments → ReplicaSets → Pods, HPA, ExternalSecret → Secret, Ingress._

### 4.2 Demo 1: self-healing (🎥 `recordings/W10-self-heal.mp4`)

```bash
kubectl scale deployment backend -n crud --replicas=5
```

![selfheal](screenshots/W10-03-self-heal-sync-automated-policy.png)
_The extra pods were terminated and the backend went back to **2** (Git's value). The sync was **"Initiated by: automated sync policy"**, took **3 s**, at **the same revision `813d362`**: nothing changed in Git; ArgoCD only removed the drift._

The **backend** was used deliberately: its replica count is set in Git. The frontend's count belongs to the HPA, so ArgoCD intentionally leaves it alone.

### 4.3 Demo 2: rollback by `git revert` (🎥 `recordings/W10-git-revert.mp4`)

1. **Bad release:** `values-prod.yaml` → backend `tag: "does-not-exist"`, commit `4afc3a4`, pushed.

![degraded](screenshots/W10-04-synced-degraded-imagepullbackoff.png)
_ArgoCD auto-synced (2 s) → **Synced + Degraded**, "caused by Deployment crud/backend". The new pod is in **ImagePullBackOff**, while the **2 old backend pods keep running** (`maxUnavailable: 0`), so users were never affected._

2. **Rollback:** `git revert HEAD` → commit `9a585c6`, pushed.

![gitlog](screenshots/W10-05-git-log-bad-commit-and-revert.png)
_History is kept: the bad commit **and** its revert are both visible. (The cycle was done twice; the second run was recorded.)_

![history](screenshots/W10-06-history-syncs-with-commit-shas.png)
_ArgoCD's history: every sync tied to its commit, author and time, initiated by the automated sync policy. The revert was deployed in **1 s**._

**Why `git revert` instead of ArgoCD's Rollback button or `git reset`:**

| Method                          | Problem                                                                                  |
| ------------------------------- | ---------------------------------------------------------------------------------------- |
| ArgoCD **Rollback** button      | Not allowed while auto-sync is on. Git would still say "bad version", so cluster ≠ Git   |
| `git reset --hard` + force-push | Rewrites shared history and erases the record of what went wrong                         |
| **`git revert`** ✅             | A new commit that undoes the bad one: Git = cluster, and the history shows what happened |

### 4.4 GitOps used again in Week 11

The same flow later switched on monitoring (`metrics.enabled: true` → ServiceMonitor created) and the alert demo's fail route (`enableFailRoute: true`, then back to `false`), each with a commit and no `kubectl` change.

---

## 5. Rolling update tuning (in the chart)

```yaml
minReadySeconds: 10 # a new pod must stay Ready 10 s before it counts
progressDeadlineSeconds: 180 # a stuck rollout is marked failed after 3 min (→ ArgoCD "Degraded")
revisionHistoryLimit: 5
strategy:
  rollingUpdate: { maxSurge: 1, maxUnavailable: 0 } # never go below the desired count
```

Demo 2 shows why this matters. With `maxUnavailable: 0`, the broken release added **one** failing pod and removed **none** of the working ones.

---

## 6. Problems I hit

| Problem                                                                                  | Cause                                                                                          | Fix                                                                                     |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `CreateContainerConfigError` on argocd-server / application-controller for a few seconds | They need the Redis password Secret, which an init container creates moments later             | Nothing: the kubelet retried and they started (reconciliation sorts out start-up order) |
| Local `kubectl` → "the server has asked for the client to provide credentials"           | My PC's IAM identity wasn't the cluster creator, so it had no EKS access                       | **EKS access entry** + `AmazonEKSClusterAdminPolicy` for that identity                  |
| ArgoCD page kept dropping (`error: lost connection to pod`)                              | `kubectl port-forward` is a fragile tunnel, especially with ArgoCD's long-lived UI connections | Auto-restart loop: `while ($true) { kubectl port-forward …; Start-Sleep 1 }`            |
| ArgoCD didn't show a new commit                                                          | ArgoCD polls Git about every 3 minutes                                                         | **Refresh** button (a GitHub webhook would make it instant)                             |

---

## 7. Next steps

- **App-of-apps:** one root Application managing ESO, the Load Balancer Controller, monitoring and the app, with **sync waves** for order (CRDs first).
- **CI writes the image tag to Git** (or Argo CD Image Updater), so a release is fully automatic yet still a Git commit.
- **GitHub webhook** to ArgoCD instead of polling.
- **Argo Rollouts** for blue/green or canary releases (like Week 8's ECS blue/green, but Kubernetes-native).
- **SSO and RBAC** for the ArgoCD UI instead of the shared `admin` account.
