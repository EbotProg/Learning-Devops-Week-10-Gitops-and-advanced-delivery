# Week 10 presentation sheet: GitOps with ArgoCD

## Opening (say this)

> "Until now, **I** deployed: I pushed changes into the cluster with Helm or a pipeline. This week the cluster **pulls** its own state from Git. **ArgoCD** runs inside the cluster, watches my repo, and makes the cluster match it, all the time. So Git is the single source of truth: if someone changes the cluster by hand, it's undone in seconds, and a rollback is just undoing a commit."

## Push vs pull (draw or show this)

```
Before: me / CI ──helm upgrade──► cluster          (cluster = whatever was last pushed)
After:  me ──git push──► GitHub ◄──watches── ArgoCD (in cluster) ──applies──► cluster
```

## The story in 3 demos

| #   | Say                                                                                                                                                                                                                                                                                               | Show                                      |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| 1   | "One manifest, the **Application**, tells ArgoCD: take `charts/crud` from this repo with `values-prod.yaml`, keep it in namespace `crud`, apply new commits automatically, and undo manual changes. ArgoCD **adopted** the running app; nothing was recreated."                                   | `argocd/crud-prod.yaml`, W10-01, W10-02   |
| 2   | "**Self-heal:** I scaled the backend to 5 by hand. ArgoCD saw the cluster no longer matched Git and put it back to 2 in **3 seconds**, initiated by the automated sync policy, at the same commit."                                                                                               | 🎥 W10-self-heal, W10-03                  |
| 3   | "**Rollback by git revert:** I released a broken image tag. ArgoCD deployed it, so the app was Synced but **Degraded**: the new pod couldn't pull its image, while the old pods kept serving. `git revert` made a new commit undoing it, and ArgoCD redeployed the good version in **1 second**." | 🎥 W10-git-revert, W10-04, W10-05, W10-06 |

## Words you'll use, in one line each

- **GitOps:** Git holds the desired state; an agent in the cluster keeps applying it.
- **ArgoCD Application:** "this folder of this repo → this cluster/namespace, with these sync rules".
- **Synced / OutOfSync:** the cluster matches Git / it doesn't.
- **Healthy / Degraded:** what's running works / something is failing. (_Synced + Degraded_ = the cluster faithfully runs a broken version.)
- **Drift:** the cluster changed without Git changing. **Self-heal** undoes it.
- **Prune:** delete from the cluster what was deleted from Git.
- **Finalizer:** "clean up my objects before deleting me" (used at cleanup: it removed the ALB too).

## Numbers to remember

- Self-heal: **5 → 2 replicas in 3 s**
- Bad release synced in **2 s**; revert deployed in **1 s**
- **0 user impact** during the bad release (`maxUnavailable: 0`: the old pods kept running)
- ArgoCD **v3.6.3**, 7 pods; the UI is only reachable through a port-forward (not public)

## Why `git revert` (they will ask)

| Option                   | Problem                                                                        |
| ------------------------ | ------------------------------------------------------------------------------ |
| ArgoCD "Rollback" button | Blocked while auto-sync is on; Git would still say "bad version"               |
| `git reset` + force-push | Rewrites history and hides what went wrong                                     |
| **`git revert`**         | A new commit: Git = cluster, and the history shows the mistake **and** the fix |

## Problems I solved

1. **"Provide credentials" from my PC:** a different IAM identity from the cluster creator. Added an **EKS access entry**.
2. **The ArgoCD UI kept disconnecting:** the port-forward tunnel is fragile. Fixed with an auto-restart loop.
3. **Self-heal must be shown on the backend:** the frontend's replica count belongs to the HPA, and ArgoCD correctly leaves it alone.

## Likely questions

| Q                                             | A                                                                                                                                                                         |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| How does ArgoCD notice a new commit?          | It polls Git about every 3 minutes; I used Refresh. A GitHub webhook makes it instant                                                                                     |
| What if someone deletes a Deployment by hand? | Self-heal recreates it from Git                                                                                                                                           |
| Where do new image tags come from?            | CI builds, scans and pushes the image tagged with the commit SHA; the tag is then committed to `values-prod.yaml`. Next step: CI or Image Updater writes it automatically |
| Does CI still need cluster credentials?       | No. CI only pushes to ECR; ArgoCD deploys from inside. Fewer secrets in CI                                                                                                |
| Why did ArgoCD not fight the HPA?             | The chart doesn't render `replicas` for the frontend when autoscaling is on, so Git doesn't own that field                                                                |

## Honest gaps

- **App-of-apps** (one root app managing ESO, LBC, monitoring and the app) not built; single Application only.
- No **webhook**: polling plus manual Refresh.
- ArgoCD uses the shared **admin** login; next: SSO + RBAC.
- Blue/green or canary (**Argo Rollouts**) is the next step after rolling updates.
