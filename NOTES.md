# Week 10 Notes: GitOps + Advanced Delivery (ArgoCD)

> **Goal:** Git becomes the single source of truth for what's actually running in the cluster.
> **Milestone:**
>
> - Install **ArgoCD** on the EKS cluster and connect it to the Git repo holding your Week 9 Helm chart.
> - Prove **self-healing**: change a Deployment's replica count by hand with `kubectl`, and watch ArgoCD put it back within seconds.
> - Practise a **rollback by `git revert`**: push a "bad" commit, then revert it, and watch ArgoCD redeploy the previous version.
>
> **Deliverable:** the ArgoCD Application manifest, plus a screen recording of self-healing and the rollback.
>
> These notes replace the ArgoCD "Getting Started" docs. Every new word is explained where it first appears, and **all of them are in the glossary (Part 11)**. Words from Weeks 8–9 aren't re-explained in the text, but they're in the glossary too.

**What you need from Week 9:** a working Helm chart for the app (`charts/crud`) pushed to a **GitHub repo**, and a cluster: kind for practice, EKS for the milestone.

---

## Contents

0. [Words you need first](#part-0-words-you-need-first)
1. [Why GitOps exists](#part-1-why-gitops-exists)
2. [How ArgoCD works](#part-2-how-argocd-works)
3. [Install ArgoCD (kind first)](#part-3-install-argocd)
4. [Put your chart in Git](#part-4-put-your-chart-in-git)
5. [The Application manifest](#part-5-the-application-manifest)
6. [Demo 1: self-healing](#part-6-demo-1-self-healing)
7. [Demo 2: rollback by git revert](#part-7-demo-2-rollback-by-git-revert)
8. [Rolling update strategy tuning](#part-8-rolling-update-strategy-tuning)
9. [App-of-apps](#part-9-app-of-apps)
10. [The milestone on EKS, step by step](#part-10-the-milestone-on-eks)
11. [Cheat sheet, errors, glossary](#part-11-cheat-sheet-errors-glossary)

---

# PART 0: Words you need first

| Word                     | Plain meaning                                                                                                                      | Used for this week                |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| **GitOps**               | A way of running systems where **Git holds the desired state**, and a program inside the cluster keeps the cluster matching Git    | The whole week                    |
| **ArgoCD** (Argo CD)     | The most popular GitOps tool for Kubernetes: a set of programs you install **into** the cluster that watch a Git repo and apply it | Deploying our Helm chart from Git |
| **Source of truth**      | The one place you trust to say what _should_ be running. If anything else disagrees, it's wrong                                    | Git, from now on                  |
| **Sync**                 | ArgoCD making the cluster match Git (applying the YAML)                                                                            | Every deploy                      |
| **Drift**                | When the cluster no longer matches Git (someone ran `kubectl` by hand, for example)                                                | What self-heal fixes              |
| **Self-heal**            | ArgoCD automatically undoing drift                                                                                                 | Demo 1                            |
| **Application** (ArgoCD) | An ArgoCD object saying "take _this_ folder from _this_ Git repo and keep it deployed in _this_ cluster/namespace"                 | The deliverable manifest          |
| **`git revert`**         | A Git command that creates a **new commit that undoes** an earlier commit, without deleting history                                | Demo 2                            |
| **App-of-apps**          | One ArgoCD Application whose job is to create the other Applications                                                               | Managing many apps from one place |

---

# PART 1: Why GitOps exists

## 1.1 The problem with how you deployed until now

In Week 8, **GitHub Actions** deployed by _pushing_ changes into AWS: build → push the image → call `aws ecs update-service`. In Week 9 you ran `helm upgrade` from your laptop. Both are **push-based** deployment: something _outside_ the cluster pushes changes _in_.

The problems:

| Problem                                                  | Example                                                                                                                                                         |
| -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nobody notices drift**                                 | At 2 a.m. someone runs `kubectl scale --replicas=10` or edits an env var by hand. Git says 2 replicas; the cluster runs 10. Nobody knows until something breaks |
| **The cluster's state isn't recorded anywhere reliable** | "What exactly is running in production, and who changed it?" means digging through CI logs and shell history                                                    |
| **CI needs powerful cluster credentials**                | The pipeline must hold keys that can change production. If the CI system is hacked, the cluster is hacked (remember the scenario's build-chain attack)          |
| **Rollback is a special procedure**                      | Different for every tool: `rollout undo`, `helm rollback`, the ECS console…                                                                                     |

## 1.2 The GitOps answer

**GitOps** flips it to **pull-based**: an agent _inside_ the cluster **pulls** the desired state from Git and applies it, continuously.

```
PUSH (Weeks 8–9)                          PULL (GitOps, Week 10)

developer → CI pipeline ──kubectl/helm──►  developer → git push ─► Git repo
                        (CI holds                                    ▲
                         cluster keys)                               │ watches & pulls
                                  cluster                   ┌────────┴────────┐
                                                            │ ArgoCD (inside) │──applies──► cluster
                                                            └─────────────────┘
```

The four **GitOps principles** (from **OpenGitOps**, the official definition published by the CNCF, the foundation that also looks after Kubernetes):

1. **Declarative**: the system is described as _what you want_, not as steps (Kubernetes YAML and Helm already are).
2. **Versioned and immutable**: that description lives in Git, so every change is a commit: who, when, why, and the exact difference. **Immutable** = past versions can't be changed afterwards.
3. **Pulled automatically**: an agent fetches it; nobody pushes into the cluster.
4. **Continuously reconciled**: the agent keeps comparing and fixing, forever. That's the same **reconciliation loop** as Kubernetes controllers (Week 9, 1.3), applied to "Git vs cluster".

**Analogy.** Git is the **architect's official blueprint**. ArgoCD is the **site manager** who walks the building every few minutes with the blueprint. If a worker moved a wall without approval (drift), the manager puts it back (self-heal). To change the building, you change the blueprint (a commit), not the building.

## 1.3 What you gain

- **Audit trail for free:** `git log` = the full history of production.
- **Rollback = `git revert`**: the same method for everything.
- **Drift can't survive:** manual changes are undone or at least shown.
- **CI no longer needs cluster credentials.** CI's job ends at "build the image and update the tag in Git"; ArgoCD does the deploying.
- **Disaster recovery:** a new cluster + ArgoCD + the same Git repo rebuilds everything.

---

# PART 2: How ArgoCD works

## 2.1 The pieces ArgoCD installs (in the `argocd` namespace)

| Component (pod)                      | Job                                                                                                       | Analogy                            |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| **argocd-server**                    | The **API** and **web UI** (and what the `argocd` CLI talks to)                                           | The reception desk                 |
| **argocd-repo-server**               | Clones your Git repo and **renders** the manifests (runs `helm template` for Helm charts)                 | The clerk who reads the blueprints |
| **argocd-application-controller**    | The **reconciler**: compares the rendered manifests with the live cluster, reports differences, and syncs | The site manager                   |
| **argocd-redis**                     | A fast in-memory **cache** (temporary storage that speeds things up)                                      | Notepad                            |
| **argocd-dex-server**                | Optional **single sign-on** (logging in with GitHub/Google instead of a local password)                   |                                    |
| **argocd-applicationset-controller** | Generates many Applications from a template (ApplicationSet)                                              |                                    |
| **argocd-notifications-controller**  | Sends messages (Slack, etc.) on sync events                                                               |                                    |

About 7 pods. That matters on EKS's pod limit (Part 10).

**Important:** ArgoCD with a Helm chart does **not** run `helm install`. It runs `helm template` (fills in the blanks) and then applies the resulting YAML itself. So `helm list` **won't show** apps managed by ArgoCD; you look in ArgoCD instead.

## 2.2 The Application: ArgoCD's core object

An **Application** is a **CRD** (a custom object type, Week 9) that answers three questions:

| Question                       | Field         | Example                                                                          |
| ------------------------------ | ------------- | -------------------------------------------------------------------------------- |
| **Where's the desired state?** | `source`      | GitHub repo, branch `main`, folder `charts/crud`, values file `values-kind.yaml` |
| **Where should it run?**       | `destination` | this cluster, namespace `crud`                                                   |
| **How should syncing behave?** | `syncPolicy`  | automatic, with prune and self-heal                                              |

## 2.3 The two statuses on every Application

ArgoCD shows two separate things. Learn both; they appear in every screenshot.

**Sync status**: does the cluster match Git?

| Status        | Meaning                                               |
| ------------- | ----------------------------------------------------- |
| **Synced**    | Live cluster = what Git says                          |
| **OutOfSync** | They differ (new commit not applied yet, or drift)    |
| **Unknown**   | ArgoCD couldn't compare (e.g. it can't read the repo) |

**Health status**: is what's running actually working?

| Status          | Meaning                                              |
| --------------- | ---------------------------------------------------- |
| **Healthy**     | Everything is running and Ready                      |
| **Progressing** | Still rolling out (pods starting)                    |
| **Degraded**    | Something is failing (e.g. pods in ImagePullBackOff) |
| **Missing**     | In Git, but not in the cluster                       |
| **Suspended**   | Paused on purpose                                    |

They're independent. Example: **Synced + Degraded** = "the cluster matches Git perfectly, but what Git asks for is broken" (a bad image tag). That's exactly Demo 2.

## 2.4 Sync policy: manual vs automatic

```yaml
syncPolicy:
  automated:
    prune: true # delete things from the cluster that were deleted from Git
    selfHeal: true # undo manual changes made in the cluster
  syncOptions:
    - CreateNamespace=true # create the destination namespace if missing
```

| Setting         | Off (default)                                                  | On                                               |
| --------------- | -------------------------------------------------------------- | ------------------------------------------------ |
| **`automated`** | ArgoCD only _shows_ OutOfSync; you click **Sync**              | ArgoCD applies new commits by itself             |
| **`prune`**     | Removing a file from Git leaves the object running (an orphan) | Removing it from Git deletes it from the cluster |
| **`selfHeal`**  | A manual `kubectl` change stays until the next Git change      | A manual change is reverted within seconds       |

**How fast does ArgoCD notice?**

- **New commits:** it **polls** (checks) Git about every **3 minutes** by default. A **webhook** (GitHub calling ArgoCD instantly on every push) makes it immediate, but ArgoCD must then be reachable from the internet. For the demos, click **Refresh** in the UI to skip the wait.
- **Drift in the cluster:** near-instant. The controller _watches_ the cluster (Kubernetes tells it about changes as they happen), so self-heal kicks in within seconds.

## 2.5 How a deploy works with GitOps

```
1. You change values-prod.yaml (e.g. image tag abc123 → def456) and git push
2. ArgoCD notices the new commit (poll / refresh / webhook)       → OutOfSync
3. repo-server renders the chart with the new values
4. controller applies the changed Deployment                      → Synced + Progressing
5. Kubernetes does the rolling update (Week 9)                    → Synced + Healthy
```

In a full pipeline, **CI** does step 1 (commits the new tag to Git) instead of running `helm upgrade`. There's also an add-on, **Argo CD Image Updater**, that watches a registry and commits new tags automatically. Just know it exists.

---

# PART 3: Install ArgoCD

Practise on **kind** first (free), then repeat on EKS (Part 10).

## 3.1 Install

```powershell
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd -w        # wait until all are Running and 1/1 (2–3 min); Ctrl+C
```

What the flags mean:

- **`--server-side`**: the API server does the merging instead of kubectl. Needed because ArgoCD's CRDs are too big for the normal method (a size limit on a saved annotation).
- **`--force-conflicts`**: take ownership of fields even if another tool set them before.
- **`stable`** is a branch that points at the latest stable release. For production, ArgoCD's docs recommend a **pinned** version URL (e.g. `.../v3.2.0/manifests/install.yaml`); pinning is the same lesson as the Trivy incident in Week 11.

## 3.2 Log in to the web UI

```powershell
# the auto-generated admin password (stored base64-encoded in a Secret, so we decode it)
$pw = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($pw))

# open the UI (keep this window open)
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

- Browse to **https://localhost:8080**. Your browser will warn "not secure": ArgoCD uses a **self-signed certificate** (Week 9 glossary). Click **Advanced → Proceed**. That's fine for a local port-forward.
- Log in with user **`admin`** and the password above.

**The `argocd` CLI.** There's also a command-line tool, `argocd`. On your PC, **Smart App Control will probably block `argocd.exe`**, as it did Helm. **You don't need it:** everything in these notes uses the **UI** or **kubectl**, because Applications are just YAML objects.

## 3.3 UI tour (what you'll click)

- **Applications** page: one tile per Application, showing sync and health status.
- Click a tile: a **tree** of every object (Deployment → ReplicaSet → Pods, Services, ConfigMaps…), each with its own health icon.
- **Refresh**: check Git now instead of waiting about 3 minutes.
- **Sync**: apply now (needed when automatic sync is off).
- **App Diff**: shows exactly what differs between Git and the cluster.
- **History and Rollback**: past syncs, each linked to a Git commit.

---

# PART 4: Put your chart in Git

ArgoCD can only deploy what's in Git, so the chart from Week 9 must be **pushed**.

**Suggested repo layout** (your Week 9 repo works):

```
Learning-Devops-Week-9-.../
├── charts/crud/
│   ├── Chart.yaml
│   ├── values.yaml            # defaults
│   ├── values-kind.yaml       # local: dev images, 1–2 replicas, no autoscaling
│   ├── values-prod.yaml       # EKS: ECR images, autoscaling, ingress + TLS
│   └── templates/...
└── argocd/
    ├── crud-kind.yaml          # Application for kind
    └── crud-prod.yaml          # Application for EKS (the deliverable)
```

**Never put real secrets in this repo.** On kind, you create `backend-secrets` by hand with `kubectl create secret` (as in Week 9). ArgoCD leaves it alone because it isn't in Git. On EKS, the chart contains only the **ExternalSecret** (a pointer), and ESO fetches the value.

**Public or private repo?**

- **Public:** ArgoCD can read it with no setup. Easiest for learning (nothing secret is in it).
- **Private:** give ArgoCD read access. Make a GitHub **fine-grained personal access token** (a password-like token limited to one repo, with read-only _Contents_ permission), then in the UI go to **Settings → Repositories → Connect repo → via HTTPS**: username = your GitHub name, password = the token.

---

# PART 5: The Application manifest

This file **is the milestone deliverable**. `argocd/crud-kind.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1 # ArgoCD's API group (v1alpha1 = the name; it's stable in practice)
kind: Application
metadata:
  name: crud
  namespace: argocd # Applications always live in ArgoCD's namespace
  finalizers:
    - resources-finalizer.argocd.argoproj.io # deleting this Application also deletes the app's objects
spec:
  project: default # AppProject: a group with rules (allowed repos/namespaces). "default" allows all
  source:
    repoURL: https://github.com/EbotProg/Learning-Devops-Week-9-Kubernetes-Fundamentals-and-Amazon-EKS.git
    targetRevision: main # branch (or a tag, or a commit SHA) to follow
    path: charts/crud # folder inside the repo
    helm:
      valueFiles:
        - values-kind.yaml # relative to the chart folder
  destination:
    server: https://kubernetes.default.svc # = "this same cluster" (ArgoCD's own cluster)
    namespace: crud
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

Apply it **once**. This is the last time you use `kubectl apply` for the app; from now on, Git drives everything.

```powershell
kubectl apply -f argocd/crud-kind.yaml
```

Watch the tile in the UI go from **OutOfSync → Synced** and from **Progressing → Healthy**. Or with kubectl:

```powershell
kubectl get applications -n argocd
```

**If you already installed the app with `helm install` in Week 9,** first run `helm uninstall crud -n crud` so the two tools don't fight over the same objects. Keep `backend-secrets`: it was created with kubectl, not Helm, so uninstall doesn't touch it.

**The finalizer, explained.** A **finalizer** (Week 9 glossary) on the Application means "before deleting me, clean up what I deployed". Without it, deleting the Application leaves the app running, unmanaged.

---

# PART 6: Demo 1: self-healing

**The claim to prove:** "even if someone changes the cluster by hand, it goes back to what Git says."

### The HPA catch (read this first)

If the Deployment you pick is managed by an **HPA**, the chart doesn't set `replicas` (Week 9, 7.4), so the **HPA**, not ArgoCD, owns the replica count. Scale it by hand and the HPA, not ArgoCD, puts it back, which proves nothing about GitOps.

**So demo self-heal on a Deployment with a fixed replica count**, e.g. the **backend** with autoscaling off in that values file (`replicas: 2`), while the frontend keeps its HPA. Your `values-kind.yaml` already has autoscaling off, so on kind any Deployment works.

### The demo

**Window 1**, watch the pods:

```powershell
kubectl get pods -n crud -l app=backend -w
```

**Window 2**, make the drift:

```powershell
kubectl scale deployment backend -n crud --replicas=5
```

**What happens, step by step:**

1. The Deployment now says 5. The ReplicaSet starts 3 new pods (window 1 shows them appear).
2. The ArgoCD controller is watching the cluster. It sees the Deployment differ from Git (5 ≠ 2), so the app becomes **OutOfSync**.
3. Because `selfHeal: true`, it re-applies the Git version: `replicas: 2`.
4. The ReplicaSet scales back down, and the 3 extra pods go to **Terminating**. The app is **Synced** again, within seconds.

In the UI: **History and Rollback** and the app's **events** show the automatic sync.

**Record it:**

- Windows has a built-in recorder: **Snipping Tool → Record** (or **Win + Shift + R** on recent Windows 11), or the **Xbox Game Bar** (**Win + Alt + R**).
- Put the ArgoCD UI and the terminal side by side.

**Try this to understand `selfHeal`:** temporarily set `selfHeal: false` in the Application and repeat. The app stays **OutOfSync** with 5 replicas, and ArgoCD only _reports_ the drift. That's the difference in one experiment.

---

# PART 7: Demo 2: rollback by git revert

**The claim to prove:** "to undo a bad release, you undo the commit; ArgoCD does the rest."

### Step 1: make a "bad" commit

Change the backend image tag in the values file to something that doesn't exist:

```yaml
# charts/crud/values-kind.yaml
backend:
  image:
    tag: "does-not-exist"
```

```powershell
git add charts/crud/values-kind.yaml
git commit -m "release: backend does-not-exist (bad on purpose)"
git push
```

Click **Refresh** in the UI (or wait about 3 minutes). Then:

- The app becomes **OutOfSync → Synced**: the cluster now matches Git.
- Health becomes **Degraded**: new pods are in **ImagePullBackOff**, while the old pods keep serving (the rolling-update protection from Week 9).
- This is the **Synced + Degraded** combination from Part 2.3: "the cluster faithfully runs what Git asked for, and what Git asked for is broken."

### Step 2: revert the commit

```powershell
git log --oneline -3          # see the bad commit at the top
git revert HEAD --no-edit     # create a NEW commit that undoes the last one
git push
```

- **`git revert HEAD`** creates a **new commit** whose changes are the exact opposite of the last commit (`HEAD` = the latest commit). `--no-edit` accepts the default message ("Revert …").
- **History is kept:** `git log` now shows both the bad commit and the revert. That's the **audit trail**: anyone can see what broke, when, and that it was undone.

Refresh: ArgoCD syncs the previous tag, the broken pods disappear, and health goes back to **Healthy**.

### Why `git revert` and not the "Rollback" button or `git reset`?

| Method                          | What happens                                        | Problem                                                                                                                             |
| ------------------------------- | --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **`git revert` + push**         | New commit restores the old values; ArgoCD syncs it | None: Git still equals the cluster, with history                                                                                    |
| ArgoCD UI **Rollback**          | Deploys an older revision directly                  | **Not allowed while auto-sync is on**, and Git still says the bad version, so the cluster no longer matches Git. That breaks GitOps |
| `git reset --hard` + force-push | Deletes the bad commit from history                 | Rewrites shared history (dangerous for teammates) and loses the record of what happened                                             |

**Say in your presentation:** _"In GitOps, a rollback is just another commit. The cluster and Git never disagree, and the history shows exactly what went wrong and when it was undone."_

---

# PART 8: Rolling update strategy tuning

The Learn list includes "rolling update strategy tuning". These are the Deployment fields that control **how** a new version replaces the old one. You met two in Week 9, and they're now in your chart's templates.

| Field                         | What it controls                                                                                                                   | Typical value                               |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| **`maxSurge`**                | Extra pods allowed above `replicas` during a rollout                                                                               | `1` or `25%`                                |
| **`maxUnavailable`**          | Pods allowed to be missing below `replicas`                                                                                        | `0` for zero-downtime                       |
| **`minReadySeconds`**         | How long a new pod must stay Ready **before it counts** as available, which catches apps that start then crash after a few seconds | `10`                                        |
| **`progressDeadlineSeconds`** | How long a rollout may make no progress before it's marked **failed** (`ProgressDeadlineExceeded`); ArgoCD then shows **Degraded** | `120`–`600` (default 600)                   |
| **`revisionHistoryLimit`**    | How many old ReplicaSets to keep                                                                                                   | `5` (with GitOps, Git is your real history) |
| **readinessProbe**            | Decides when a pod is "Ready"                                                                                                      | Every rollout setting depends on it         |

**Common combinations:**

| Goal                          | maxSurge | maxUnavailable | Effect                                                                |
| ----------------------------- | -------- | -------------- | --------------------------------------------------------------------- |
| Zero downtime, safest         | 1        | 0              | Always start one new pod before stopping an old one. Slowest          |
| Faster                        | 25%      | 25%            | Kubernetes' default. Some capacity is briefly lost                    |
| Big apps, few spare resources | 0        | 1              | Stop one, then start one. No extra pods needed, but capacity dips     |
| Fastest (dev only)            | 100%     | 0              | Start a full new set, then remove the old. Needs double the resources |

You saw why this matters in Week 9's lab: with 5 replicas and the defaults, the broken rollout stopped at **4 old + 3 new**.

In the chart template:

```yaml
spec:
  minReadySeconds: 10
  progressDeadlineSeconds: 180
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

With `progressDeadlineSeconds: 180`, the Demo 2 bad release is marked failed after 3 minutes instead of 10, so ArgoCD shows **Degraded** sooner. That's useful for the recording.

**Beyond rolling updates:** **Argo Rollouts** (from the same project as ArgoCD) adds **blue/green** (like Week 8) and **canary** releases with automatic analysis. That's the next step after this week.

---

# PART 9: App-of-apps

## 9.1 The problem

By the end of Week 11 your cluster runs several things: your app, External Secrets, the AWS Load Balancer Controller, the monitoring stack. Applying one Application per component by hand recreates the "manual steps" problem.

## 9.2 The pattern

**App-of-apps:** one **parent** Application points at a Git folder that contains **other Application manifests**. ArgoCD syncs the parent, which creates the children, and each child deploys its component.

```
Git: argocd/apps/
├── crud.yaml              (Application → charts/crud)
├── external-secrets.yaml  (Application → external Helm chart)
└── monitoring.yaml        (Application → kube-prometheus-stack, Week 11)

Parent "root" Application ──► argocd/apps/ ──creates──► crud, external-secrets, monitoring
```

**Analogy.** A **table of contents**. You hand ArgoCD one page, the table of contents, and it finds and keeps every chapter in place. To add a component, add a file to the folder and push.

**Rebuilding a cluster becomes:** install ArgoCD, apply the root Application, done.

## 9.3 The parent Application

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/EbotProg/<your-repo>.git
    targetRevision: main
    path: argocd/apps # a folder of plain YAML (Application manifests)
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd # the children are Applications, which live in argocd
  syncPolicy:
    automated: { prune: true, selfHeal: true }
```

A child that installs someone else's **Helm chart from a Helm repository** (instead of from your Git repo) uses `chart` instead of `path`:

```yaml
source:
  repoURL: https://charts.external-secrets.io
  chart: external-secrets
  targetRevision: 0.x.y # chart version: pin an exact one from the chart's releases
  helm:
    values: |
      serviceAccount:
        create: false
        name: external-secrets
```

## 9.4 Ordering: sync waves

Some things must exist before others. For example, ESO's **CRDs** must be installed before your chart's `ExternalSecret`, or the sync fails with "no matches for kind ExternalSecret". **Sync waves** set the order:

```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "-1" # lower numbers sync first; default is 0
```

Give the platform pieces (ESO, the LB controller) wave `-1` and your app wave `0`.

**ApplicationSet** (just know it): a template that **generates** many Applications, e.g. "one per folder" or "one per cluster". It's the scaled-up version of app-of-apps.

**For the milestone, app-of-apps is optional.** The brief lists it under _Learn_, while the deliverable is one Application manifest. Do the single Application first; add the root app if you have time, as it makes a strong presentation point.

---

# PART 10: The milestone on EKS

Do this in the same EKS session as Weeks 9 and 11.

**Cluster size:** ArgoCD adds about 7 pods and Week 11's monitoring about 8. With t3.medium's limit of 17 pods per node (Week 9, 8.4), use **3 nodes**. In `cluster.yaml`, set `desiredCapacity: 3`, `minSize: 3`, `maxSize: 4`.

### Steps

1. Week 9 cluster is up, with External Secrets and the AWS Load Balancer Controller installed (Week 9, Parts 10–11).
2. If the app was installed with Helm: `helm uninstall crud -n crud`. Wait until the Ingress and its ALB are gone (`kubectl get ingress -A`), so ArgoCD can recreate them cleanly.
3. Install ArgoCD (Part 3.1) and log in (Part 3.2). Port-forward works the same against EKS, and the UI doesn't need to be public.
4. Commit `argocd/crud-prod.yaml`: the same as Part 5, but with `valueFiles: [values-prod.yaml]`. Then push and apply it:
   ```powershell
   kubectl apply -f argocd/crud-prod.yaml
   ```
5. Wait for **Synced + Healthy**. Check `https://w9.ebotprog.ink` (the new ALB takes 2–3 minutes; update the `w9` CNAME if its hostname changed).
6. **Demo 1** (Part 6) on the **backend** (autoscaling off) while recording.
7. **Demo 2** (Part 7) using `values-prod.yaml`, while recording.
8. Screenshots (below).

### Deliverables checklist

- [ ] `argocd/crud-prod.yaml` committed (the Application manifest)
- [ ] Recording 1: `kubectl scale` → extra pods appear → ArgoCD reverts → back to 2
- [ ] Recording 2: bad commit → Degraded → `git revert` → Healthy
- [ ] Optional: root app-of-apps

### Screenshots worth taking

- The ArgoCD **Applications** page (tile **Synced / Healthy**)
- The app **tree view** (Deployment → ReplicaSet → Pods, Ingress, Services)
- **App Diff** during drift (shows `replicas: 5` vs `2`)
- **Synced + Degraded** during the bad release
- `git log --oneline` showing the bad commit and the revert
- **History and Rollback** listing syncs with their commit SHAs

### Cleanup

Before destroying the cluster, delete the Application (`kubectl delete application crud -n argocd`). The finalizer removes the app's objects, including the Ingress, so the ALB is deleted. Then follow Week 9's cleanup.

---

# PART 11: Cheat sheet, errors, glossary

## 11.1 Commands

```powershell
# install + login
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl port-forward svc/argocd-server -n argocd 8080:443

# applications
kubectl apply -f argocd/crud-kind.yaml
kubectl get applications -n argocd
kubectl describe application crud -n argocd        # conditions + recent sync result
kubectl delete application crud -n argocd          # (finalizer removes the app's objects too)

# force a refresh without the UI
kubectl annotate application crud -n argocd argocd.argoproj.io/refresh=normal --overwrite

# demos
kubectl scale deployment backend -n crud --replicas=5
git revert HEAD --no-edit; git push
```

## 11.2 Common problems

| Symptom                                              | Cause                                                          | Fix                                                                                                           |
| ---------------------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Sync status **Unknown**, "repository not accessible" | Private repo without credentials, or a typo in `repoURL`       | Connect the repo (Part 4) / fix the URL                                                                       |
| **ComparisonError**: values file not found           | Path in `valueFiles` wrong (it's relative to the chart folder) | `valueFiles: [values-prod.yaml]`                                                                              |
| Sync failed: "namespaces 'crud' not found"           | Namespace missing                                              | `syncOptions: [CreateNamespace=true]`                                                                         |
| Sync failed: "no matches for kind ExternalSecret"    | ESO's CRDs aren't installed yet                                | Install ESO first, or use sync waves (9.4)                                                                    |
| App stays **OutOfSync** after a push                 | ArgoCD hasn't polled yet                                       | Click **Refresh** (or wait ~3 min)                                                                            |
| Manual change isn't reverted                         | `selfHeal` is off, or the field is managed by the HPA          | Turn on `selfHeal`; demo on a non-HPA Deployment                                                              |
| ArgoCD and the HPA fight over replicas               | `replicas` is set in Git _and_ an HPA exists                   | Don't render `replicas` when autoscaling is on (Week 9, 7.4), or add `ignoreDifferences` for `/spec/replicas` |
| **Degraded**                                         | Pods failing (bad image, CrashLoopBackOff)                     | Open the pod in the tree → Events/Logs; usually fix in Git                                                    |
| Rollback button greyed out / refused                 | Auto-sync is on                                                | Use `git revert` (that's the point)                                                                           |
| Pods **Pending** after installing ArgoCD on EKS      | Pod limit per node reached                                     | Use 3 nodes (Part 10)                                                                                         |

## 11.3 Glossary (A–Z)

_(Week 8/9)_ marks words you met earlier, included so nothing is missing.

- **App-of-apps**: one parent Application that creates other Applications from a Git folder. _Used for:_ managing every component from one place (Part 9).
- **App Diff**: ArgoCD's view of exactly what differs between Git and the live cluster.
- **Application (ArgoCD)**: ArgoCD's object: source (Git) + destination (cluster/namespace) + sync policy. _Used for:_ the milestone deliverable.
- **ApplicationSet**: an ArgoCD object that generates many Applications from a template.
- **AppProject (project)**: groups Applications and limits which repos, clusters and namespaces they may use. `default` allows everything.
- **argocd CLI**: ArgoCD's command-line tool. Not needed here (and likely blocked by Smart App Control).
- **argocd-application-controller / repo-server / server / redis / dex**: ArgoCD's components (Part 2.1).
- **Argo CD Image Updater**: an add-on that commits new image tags to Git automatically.
- **Argo Rollouts**: a separate Argo project adding blue/green and canary releases.
- **Audit trail**: a permanent record of who changed what and when (here: `git log`).
- **Automated sync**: ArgoCD applies new commits by itself, without clicking Sync.
- **Cache (redis)**: fast temporary storage that saves repeating slow work.
- **Canary release**: send a small share of traffic to the new version first.
- **CNCF (Cloud Native Computing Foundation)**: the non-profit that looks after Kubernetes, Prometheus, ArgoCD, OpenGitOps, etc.
- **CRD** _(Week 9)_: a custom Kubernetes object type; Application is one.
- **Declarative** _(Week 9)_: describing the end result rather than steps.
- **Degraded**: health status meaning something is failing.
- **Destination**: where an Application deploys (cluster + namespace).
- **Drift**: the cluster no longer matches Git.
- **Fine-grained personal access token (GitHub)**: a GitHub token limited to specific repos and permissions. _Used for:_ letting ArgoCD read a private repo.
- **Finalizer** _(Week 9)_: "clean up before deleting me". On an Application it deletes the deployed objects.
- **`git revert`**: creates a new commit undoing an earlier one, keeping history.
- **`git reset`**: moves a branch back to an older commit, **removing** later commits from it. Avoid on shared branches.
- **GitOps**: Git holds the desired state; an in-cluster agent continuously applies it.
- **HEAD (Git)**: the latest commit on your current branch.
- **Health status**: Healthy / Progressing / Degraded / Missing / Suspended.
- **Immutable**: can't be changed after creation.
- **`kubernetes.default.svc`**: the in-cluster address of the cluster's own API server. As an Application destination, it means "this cluster".
- **minReadySeconds**: how long a new pod must stay Ready before it counts as available.
- **OpenGitOps**: the CNCF project that defines the four GitOps principles.
- **OutOfSync / Synced**: sync status: different from Git / same as Git.
- **Poll / polling**: checking for changes on a timer (ArgoCD checks Git about every 3 minutes).
- **progressDeadlineSeconds**: how long a rollout may stall before it's marked failed.
- **Prune**: delete cluster objects that were removed from Git.
- **Pull-based deployment**: an agent inside the cluster fetches and applies changes (GitOps).
- **Push-based deployment**: something outside (CI, your laptop) pushes changes into the cluster (Weeks 8–9).
- **Reconciliation** _(Week 9)_: the observe → compare → act loop.
- **Refresh (ArgoCD)**: check Git now instead of waiting for the next poll.
- **Render**: turn templates + values into final YAML (`helm template`).
- **revisionHistoryLimit**: how many old ReplicaSets a Deployment keeps.
- **Self-heal**: automatically undoing manual changes to match Git.
- **Single sign-on (SSO)**: logging in with an existing account (GitHub, Google) instead of a separate password.
- **Source (ArgoCD)**: where the desired state comes from: repo URL, revision, path or chart, values.
- **Source of truth**: the one authoritative place for the desired state.
- **Sync**: apply Git's desired state to the cluster.
- **Sync options**: extra sync behaviours, e.g. `CreateNamespace=true`.
- **Sync policy**: manual or automated, plus prune and self-heal.
- **Sync wave**: an annotation controlling the order things are synced (lower first).
- **targetRevision**: the branch, tag or commit an Application follows.
- **Webhook** _(Week 9)_: here, GitHub calling ArgoCD immediately on every push.

## Sources

- [Argo CD Getting Started](https://argo-cd.readthedocs.io/en/latest/getting_started/) (install, initial password, port-forward)
- [Argo CD documentation](https://argo-cd.readthedocs.io/): automated sync, self-heal, prune, sync waves, app-of-apps (cluster bootstrapping)
- [OpenGitOps principles](https://opengitops.dev/)
- [Kubernetes: Deployments (rolling update fields)](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
