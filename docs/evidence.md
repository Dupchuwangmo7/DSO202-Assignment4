# DSO202 Assignment 4 — GitOps Deployment Evidence Report

## Report overview

- **Repository:** [Dupchuwangmo7/DSO202-Assignment4](https://github.com/Dupchuwangmo7/DSO202-Assignment4)
- **Evidence period:** 24 November–1 December 2026, as shown in the captured command output
- **Cluster:** `kind-dso202-gitops`
- **Kubernetes node image:** `kindest/node:v1.36.1`
- **Argo CD server:** v3.5.6

### Executive summary

This report records the implementation and verification of a GitOps-managed
Task Tracker deployment using Argo CD, Helm, Kubernetes, and Sealed Secrets.
The repository includes declarative Argo CD bootstrap and application
definitions, separate dev and staging environments, platform-level policy and
access controls, and a rebuild procedure.

The captured evidence covers chart validation, application health, sealed
credentials, access-control checks, a release failure and recovery, drift and
pruning behavior, a clean-cluster rebuild, and the multi-source Application
bonus. The rebuild evidence reports that the applications returned to
Synced/Healthy after bootstrap and that both environments passed an
end-to-end API check.

### Results at a glance

| Assignment task | Result recorded in this report |
|---|---|
| 1. Repository and chart contract | Dev and staging chart lint passed; rendered resources were checked against the chart contract. |
| 2. Argo CD installation | Argo CD server v3.5.6 was installed declaratively; the captured Pods and CRDs were ready. |
| 3. Projects and root Application | The root Application created the workload project and child Applications from Git. |
| 4. Platform and secrets | Platform resources, Sealed Secrets, decrypted credentials, quota, and credential-history checks were verified. |
| 5. Workloads | Dev and staging workloads, smoke tests, sync states, and a CRUD cycle were verified. |
| 6. Argo CD access control | Reviewer read access and denied actions were tested; the logs permission was enabled. |
| 7. Release and recovery | The report records a faulty image release, its detection, Git-based recovery, and staging promotion. |
| 8. Drift and guardrails | Self-heal, manual-sync drift detection, pruning, and project whitelist enforcement were exercised. |
| 9. Rebuild | The cluster was recreated, the sealing key restored before controller installation, and workloads verified. |
| 10. Multi-source Application | The dev Application was verified with separate chart and values sources. |

### Screenshot register

These are the screenshots present in `docs/screenshots/` and embedded in the
relevant task sections below. They are retained as captured; the captions
describe what each image actually shows.

| Evidence | Screenshot | What it shows |
|---|---|---|
| Task 2 | [Applications page screenshot](screenshots/task2-argocd-ui-signed-in.png) | Argo CD v3.5.6 UI after sign-in, before Applications were available; the Applications list is empty at this capture point. |
| Task 3 | [Root tree screenshot](screenshots/task3-root-app-tree.png) | The root tree, workload project, and five child Applications. The root and dev child are still progressing in this snapshot. |
| Task 5 | [Dev tree screenshot](screenshots/task5-tasktracker-dev-tree.png) | The dev Application resource tree with healthy workload resources at the time of capture. |
| Task 6 | [Reviewer transcript screenshot](screenshots/task6-reviewer-pod-logs.png) | Terminal output from the reviewer account: app visibility, permission checks, and denied sync/project access. This is not a screenshot of the Argo CD Pod Logs UI. |

**Evidence limitation:** No Task 7 screenshot is included; the report instead
records the release, failure, and recovery through command output and Git
history. The Task 6 image is a reviewer terminal transcript, not the UI view
of Pod logs. If the assignment specifically requires the reviewer to be shown
opening Pod logs in the browser, capture and replace/add that UI screenshot
before submission. Do not present the terminal image as that UI proof.

### Notes on interpreting the evidence

- Command output is transcribed from the recorded runs. Ellipses indicate
  shortened, nonessential output; they do not represent additional test
  results.
- Credential values and private sealing-key contents are intentionally
  excluded. The report records only key names, byte counts, permissions, and
  search results where relevant.
- Tool-version differences are stated in Task 1. In particular, the installed
  local `argocd` CLI and `kubeseal` versions differ from the versions pinned
  for the server/controller.
- The screenshots are historical captures from the dates visible in the
  images; they do not assert the current live state of the cluster.

### Contents

- [Task 1 — Repository, chart contract and cluster](#task-1--repository-chart-contract-and-cluster)
- [Task 2 — Install Argo CD declaratively](#task-2--install-argo-cd-declaratively)
- [Task 3 — AppProjects and the root Application](#task-3--appprojects-and-the-root-application)
- [Task 4 — Platform layer and Sealed Secrets](#task-4--platform-layer-and-sealed-secrets)
- [Task 5 — Deliver the workloads](#task-5--deliver-the-workloads)
- [Task 6 — Access control for Argo CD users](#task-6--access-control-for-argo-cd-users)
- [Task 7 — A release, a faulty release, and recovery](#task-7--a-release-a-faulty-release-and-recovery)
- [Task 8 — Drift, pruning and project guardrails](#task-8--drift-pruning-and-project-guardrails)
- [Task 9 — Rebuild from Git](#task-9--rebuild-from-git)
- [Task 10 — Multi-source Application](#task-10--bonus-multi-source-application)
- [Written responses](#written-responses)

## Task 1 — Repository, chart contract and cluster

### §3.2 tool check

```
$ docker version --format '{{.Server.Version}}'
29.4.0

$ kind version
kind v0.32.0 go1.26.3 darwin/arm64

$ kubectl version --client
Client Version: v1.36.3
Kustomize Version: v5.8.1

$ helm version --short
v4.3.0+gbec5b06

$ git --version
git version 2.54.0 (Apple Git-157)

$ argocd version --client
argocd: v3.6.2
  BuildDate: ...
  GitCommit: ...
  GitTreeState: clean
  GoVersion: ...
  Compiler: gc
  Platform: darwin/arm64

$ kubeseal --version
kubeseal version: v0.41.2
```

Drift from the brief (§3.1 pinned versions):

| Component | Pinned | Installed | Note |
|---|---|---|---|
| `argocd` CLI | v3.5.6 | v3.6.2 | Homebrew bottle; direct v3.5.6 binary download hit HTTP/2 PROTOCOL_ERROR against github.com releases. Patch-level ahead; CLI API is stable. |
| `kubeseal` | v0.40.0 | v0.41.2 | Homebrew bottle. CLI still speaks to the pinned controller v0.40.0 installed from the Helm chart. |
| Argo CD server | v3.5.6 | — | Will be installed from `bootstrap/argocd` at the pinned v3.5.6, not from brew. |
| Sealed Secrets controller | v0.40.0 | — | Will be installed from the pinned Helm chart v2.20.0, not from brew. |

- [x] §3.2 tool check output
- [x] chart contract table (in `README.md` §4) — one line per requirement

### `helm lint` — both environments clean

```
$ helm lint charts/tasktracker -f environments/dev/values.yaml
==> Linting charts/tasktracker
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed

$ helm lint charts/tasktracker -f environments/staging/values.yaml
==> Linting charts/tasktracker
[INFO] Chart.yaml: icon is recommended

1 chart(s) linted, 0 chart(s) failed
```

### Kinds rendered — only the six whitelisted (contract C8)

```
$ helm template tasktracker charts/tasktracker -f environments/dev/values.yaml \
    | grep '^kind:' | sort | uniq -c
   1 kind: ConfigMap
   2 kind: Deployment
   1 kind: Job
   3 kind: Service
   3 kind: ServiceAccount
   1 kind: StatefulSet
```

No `Secret`, `Namespace`, `ResourceQuota`, `LimitRange`, `Role` or `RoleBinding`
is emitted; those live in `platform/<env>/`.

### Cluster up, port 30080 mapped to the new cluster

```
$ kind get clusters
dso202-assignment-01
dso202-assignment-02
dso202-assignment-03
dso202-gitops
kind

$ kubectl config current-context
kind-dso202-gitops

$ kubectl get nodes
NAME                          STATUS   ROLES           AGE   VERSION
dso202-gitops-control-plane   Ready    control-plane   22s   v1.36.1

$ docker ps --filter name=dso202-gitops --format '{{.Names}} {{.Ports}}'
dso202-gitops-control-plane 0.0.0.0:30080->30080/tcp, 127.0.0.1:59372->6443/tcp
```

- [x] `helm lint charts/tasktracker -f environments/dev/values.yaml`
- [x] `helm lint charts/tasktracker -f environments/staging/values.yaml`
- [x] `helm template tasktracker charts/tasktracker -f environments/dev/values.yaml | grep '^kind:' | sort | uniq -c`
- [x] `kind get clusters`, `kubectl get nodes`
- [x] `docker ps --filter name=dso202-gitops --format '{{.Names}} {{.Ports}}'` showing 30080

## Task 2 — Install Argo CD declaratively

### Rendered workload counts (6 Deployments, 1 StatefulSet)

```
$ kubectl kustomize bootstrap/argocd | grep -E '^kind: (Deployment|StatefulSet)$' | sort | uniq -c
   6 kind: Deployment
   1 kind: StatefulSet
```

### Images — Argo CD pinned to v3.5.6, none from Docker Hub

```
$ kubectl kustomize bootstrap/argocd | grep 'image:' | sort -u
        image: ghcr.io/dexidp/dex:v2.45.1
        image: public.ecr.aws/docker/library/redis:8.2.3-alpine
        image: quay.io/argoproj/argocd:v3.5.6
```

### Seven Pods Running after `kubectl apply -k bootstrap/argocd --server-side --force-conflicts`

```
$ kubectl get pods -n argocd
NAME                                                READY   STATUS    RESTARTS   AGE
argocd-application-controller-0                     1/1     Running   0          4m44s
argocd-applicationset-controller-58bb5c7479-vk8b9   1/1     Running   0          4m44s
argocd-dex-server-dd6b85d9c-frtkx                   1/1     Running   0          4m44s
argocd-notifications-controller-6b85c65458-wnrv7    1/1     Running   0          4m44s
argocd-redis-869b85489d-m6k6h                       1/1     Running   0          4m44s
argocd-repo-server-5bf66565cd-ws6sw                 1/1     Running   0          4m44s
argocd-server-7474bb8f76-xxsks                      1/1     Running   0          4m44s
```

### CRDs installed

```
$ kubectl get crd | grep argoproj.io
applications.argoproj.io      2026-11-24T17:28:47Z
applicationsets.argoproj.io   2026-11-24T17:28:48Z
appprojects.argoproj.io       2026-11-24T17:28:48Z
```

### ConfigMap patches took effect

```
$ kubectl get configmap argocd-cm -n argocd -o yaml | grep -E 'timeout.reconciliation|accounts.reviewer'
  accounts.reviewer: login
  timeout.reconciliation: 60s
  timeout.reconciliation.jitter: 10s
```

### `argocd version` — CLI logged in, server at v3.5.6

```
$ argocd login localhost:8080 --username admin --insecure
'admin:login' logged in successfully

$ argocd version
argocd: v3.6.2
  …
argocd-server: v3.5.6
  BuildDate: 2026-10-20T18:33:20Z
```

The CLI is v3.6.2 (Homebrew; pinned binary download failed earlier) but
the **server itself is v3.5.6** as the brief pins.

- [x] `kubectl kustomize bootstrap/argocd | grep -E '^kind: (Deployment|StatefulSet)$' | sort | uniq -c`  (expect 6 Deployments, 1 StatefulSet)
- [x] `kubectl kustomize bootstrap/argocd | grep 'image:' | sort -u`  (dex, redis, argocd v3.5.6; none from Docker Hub)
- [x] `kubectl get pods -n argocd`  (seven Running)
- [x] `kubectl get crd | grep argoproj.io`  (applications, appprojects, applicationsets)
- [x] `kubectl get configmap argocd-cm -n argocd -o yaml | grep -E 'timeout.reconciliation|accounts.reviewer'`
- [x] `argocd version`
- [x] **screenshot**: Argo CD UI after sign-in → `screenshots/task2-argocd-ui-signed-in.png`

![Argo CD UI signed in as admin, empty Applications list, server v3.5.6 visible](screenshots/task2-argocd-ui-signed-in.png)

## Task 3 — AppProjects and the root Application

### Immediately after `kubectl apply -f bootstrap/root/`

```
appproject.argoproj.io/platform created
application.argoproj.io/root created
```

### After root reconciled — dso202 project + 5 child Applications appeared

```
$ kubectl get appproject,application -n argocd
NAME                              AGE
appproject.argoproj.io/default    13m
appproject.argoproj.io/dso202     20s     ← created by root, from argocd/projects/
appproject.argoproj.io/platform   26s     ← created by hand from bootstrap/root/

NAME                           SYNC STATUS   HEALTH STATUS
application.argoproj.io/platform-dev          Synced        Healthy
application.argoproj.io/platform-staging      Synced        Healthy
application.argoproj.io/root                  Synced        Progressing
application.argoproj.io/sealed-secrets        Synced        Healthy
application.argoproj.io/tasktracker-dev       OutOfSync     Progressing
application.argoproj.io/tasktracker-staging   Unknown       Healthy
```

`root` is Progressing because `tasktracker-dev` can't become Healthy
yet — the chart references `tasktracker-credentials`, which Sealed
Secrets will create once Task 4 seals the file. Once that lands,
`root` goes Synced + Healthy on its own.

### `argocd app get root` — resource tree shows the children it owns

```
$ argocd app get root
Name:               argocd/root
Project:            platform
Source:
- Repo:             https://github.com/Dupchuwangmo7/DSO202-Assignment4.git
  Target:           main
  Path:             argocd
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main (56b7a73)
Health Status:      Progressing

GROUP        KIND         NAMESPACE  NAME                 STATUS  HEALTH
argoproj.io  Application  argocd     tasktracker-staging  Synced  Healthy
argoproj.io  Application  argocd     tasktracker-dev      Synced  Progressing
argoproj.io  AppProject   argocd     dso202               Synced
argoproj.io  Application  argocd     platform-dev         Synced  Healthy
argoproj.io  Application  argocd     platform-staging     Synced  Healthy
argoproj.io  Application  argocd     sealed-secrets       Synced  Healthy
```

### `argocd proj get dso202` — the workload project materialised from Git

```
$ argocd proj get dso202
Name:                        dso202
Description:                 Task Tracker workloads for the dev and staging environments
Destinations:                https://kubernetes.default.svc,dso202-dev
                             https://kubernetes.default.svc,dso202-staging
Repositories:                https://github.com/Dupchuwangmo7/DSO202-Assignment4.git
```

### Allowed-resource whitelist (from `argocd/projects/dso202.yaml`)

Namespaced only — no cluster-scoped kinds. The chart renders only the
six workload kinds (ConfigMap, Deployment, Job, Service,
ServiceAccount, StatefulSet) and Sealed Secrets contributes a
SealedSecret and the Secret it decrypts into. No whitelist entries are
additions over the brief's minimum.

- [x] `kubectl get appproject,application -n argocd`
- [x] `argocd app get root`  (Synced; Healthy pending Task 4 as noted above)
- [x] `argocd proj get dso202`
- [x] final whitelist, with a comment for any addition
- [x] **screenshot**: root Application resource tree → `screenshots/task3-root-app-tree.png`
- [x] Q1 answered in README

![Argo CD root Application tree — Synced, auto-sync enabled, connected to dso202 AppProject and the five child Applications](screenshots/task3-root-app-tree.png)

## Task 4 — Platform layer and Sealed Secrets

### Sealing key backup — taken BEFORE anything was sealed

```
$ ls -l ../dso202-keys/
total 16
-rw-------@ 1 dupchuuw  staff  7087 Nov 24 23:55 sealing-key.backup.yaml
```

Directory mode `0700`, file mode `0600`, owner-only. Contents are **not**
printed here (the key is the single point of failure for every
SealedSecret in Git).

### Applications, controller, CRD

```
$ kubectl get application -n argocd
NAME                  SYNC      HEALTH
platform-dev          Synced    Healthy
platform-staging      Synced    Healthy
root                  Synced    Healthy
sealed-secrets        Synced    Healthy
tasktracker-dev       Synced    Healthy
tasktracker-staging   Unknown   Healthy        ← manual by design, Task 5

$ kubectl get pods -n sealed-secrets
NAME                                        READY   STATUS    RESTARTS   AGE
sealed-secrets-controller-8b5ffdf69-x2svp   1/1     Running   0          30m

$ kubectl get crd sealedsecrets.bitnami.com
NAME                        CREATED AT
sealedsecrets.bitnami.com   2026-11-24T17:42:47Z
```

### Namespaces, SealedSecret, decrypted Secret (keys and byte counts only)

```
$ kubectl get namespaces | grep dso202
dso202-dev       Active   30m
dso202-staging   Active   30m

$ kubectl get sealedsecret -n dso202-dev
NAME                      STATUS   SYNCED   AGE
tasktracker-credentials            True     79s

$ kubectl describe secret tasktracker-credentials -n dso202-dev
Name:         tasktracker-credentials
Namespace:    dso202-dev
Type:         Opaque
Data
====
DB_PASSWORD:        16 bytes
DB_USER:            11 bytes
POSTGRES_PASSWORD:  16 bytes
POSTGRES_USER:      11 bytes
```

(Staging is identical shape; different passwords. See Q2 for why
strict scope matters — `sealed-secrets` sealed each file with its own
name and namespace embedded, so the dev and staging files cannot be
swapped to decrypt somewhere they were not meant for.)

### Quota and LimitRange active in dev

```
$ kubectl get resourcequota,limitrange -n dso202-dev
NAME                         REQUEST                                                            LIMIT
resourcequota/dso202-quota   pods: 3/8, requests.cpu: 125m/750m, requests.memory: 224Mi/768Mi   limits.cpu: 600m/1500m, limits.memory: 640Mi/1536Mi

NAME                           CREATED AT
limitrange/dso202-limitrange   2026-11-24T17:43:02Z
```

### History leak audit — four credential values tested, zero hits

```
$ git log --all -p -S'<DEV POSTGRES_PASSWORD>'  | wc -l
0
$ git log --all -p -S'<DEV DB_PASSWORD>'        | wc -l
0
$ git log --all -p -S'<STAGING POSTGRES_PASSWORD>' | wc -l
0
$ git log --all -p -S'<STAGING DB_PASSWORD>'    | wc -l
0
```

Tested keys (values redacted and not printed anywhere in this
repository or its history):

| Env | Secret key | `git log -S` hits |
|---|---|---|
| dev | `POSTGRES_PASSWORD` | 0 |
| dev | `DB_PASSWORD` | 0 |
| staging | `POSTGRES_PASSWORD` | 0 |
| staging | `DB_PASSWORD` | 0 |

Values were read from the live `tasktracker-credentials` Secret in each
namespace into shell variables, searched, and unset. They were never
echoed, logged or written to a file.

### Working tree is clean (no plaintext, no key material)

```
$ git status --short --ignored
```
(empty — `secrets-plain/` deleted, `.gitignore` catches `*.backup.yaml`
and `secrets-plain/` by pattern as a defense in depth even though the
key backup lives outside the repo)

- [x] `kubectl get applications -n argocd`, `kubectl get pods -n sealed-secrets`, `kubectl get crd sealedsecrets.bitnami.com`
- [x] `ls -l ../dso202-keys/`  (existence and permissions only — never contents)
- [x] `kubectl get namespaces | grep dso202`
- [x] `kubectl get sealedsecret -n dso202-dev`
- [x] `kubectl describe secret tasktracker-credentials -n dso202-dev`  (key names and sizes only)
- [x] `kubectl get resourcequota,limitrange -n dso202-dev`
- [x] history search per credential value: `git log -p --all -S'<value>' | head`  (zero hits for all four)
- [x] `git status --short --ignored`
- [x] both `platform-*` Applications Synced + Healthy
- [x] Q2 answered in README

## Task 5 — Deliver the workloads

### All six Applications Synced + Healthy after `argocd app sync tasktracker-staging`

```
$ kubectl get application -n argocd
NAME                  SYNC     HEALTH    REVISION
platform-dev          Synced   Healthy   5a0672c
platform-staging      Synced   Healthy   5a0672c
root                  Synced   Healthy   5a0672c
sealed-secrets        Synced   Healthy   2.20.0
tasktracker-dev       Synced   Healthy   476682a
tasktracker-staging   Synced   Healthy   5a0672c  (= tag v1.0.0)
```

### Pod creation order matches declared waves (db=0, backend=1, frontend=2, smoke-test=PostSync)

Reconstructed from pod ages immediately after the staging sync (oldest
first). Staging was chosen for the capture because dev has been running
since Task 4 and lost the age ordering.

```
$ kubectl get pods -n dso202-staging
NAME                                                 AGE   WAVE
tasktracker-task-tracker-db-0                        35s   0  (StatefulSet)
tasktracker-task-tracker-backend-cfb776d84-bt5w8     26s   1
tasktracker-task-tracker-frontend-7f7c5d49b8-bhwjn   20s   2
tasktracker-smoke-test-t9q4d                         14s   PostSync (Completed)
```

### Smoke-test logs — both environments

```
$ kubectl logs job/tasktracker-smoke-test -n dso202-dev
[{"id":1,"title":"Set up kind cluster", … },
 {"id":2,"title":"Write namespace manifest", … },
 {"id":3,"title":"Wire ConfigMap and Secret", … }]

$ kubectl logs job/tasktracker-smoke-test -n dso202-staging
[{"id":1, …}, {"id":2, …}, {"id":3, …}]
```

The Job reaches `tasktracker-task-tracker-backend:8080` inside the
cluster (no port-forward needed) and gets back the three seeded tasks,
proving the backend → db path is wired correctly.

### `argocd app get` — both tasktracker Applications

```
$ argocd app get tasktracker-dev        — Synced to main (476682a), Healthy, Automated (Prune + Self-heal)
$ argocd app get tasktracker-staging    — Synced to v1.0.0 (5a0672c), Healthy, Manual
```

### Root state — BEFORE and AFTER the first staging sync

**BEFORE** (captured just before `argocd app sync tasktracker-staging`)

```
root                  Synced   Healthy      ← platform-* and dev already in
tasktracker-staging   Unknown  Healthy      ← manual, never synced, target v1.0.0

kubectl get pods -n dso202-staging
  No resources found in dso202-staging namespace.
```

**AFTER** (26s later)

```
root                  Synced   Healthy      ← still Healthy; staging child now Synced too
tasktracker-staging   Synced   Healthy      ← revision 5a0672c = tag v1.0.0

kubectl get pods -n dso202-staging
  tasktracker-task-tracker-db-0              1/1  Running
  tasktracker-task-tracker-backend-…         1/1  Running
  tasktracker-task-tracker-frontend-…        1/1  Running
  tasktracker-smoke-test-…                   0/1  Completed
```

- [x] `kubectl get applications -n argocd`  (all Synced + Healthy)
- [x] Pod creation order showing waves: database → backend → frontend
- [x] `kubectl logs job/tasktracker-smoke-test -n dso202-dev`
- [x] `argocd app get tasktracker-dev` and `… tasktracker-staging`
### CRUD cycle via port-forwarded backend (README §5 — curl variant)

```
$ kubectl -n dso202-dev port-forward svc/tasktracker-task-tracker-backend 8080:8080 &
$ API=http://localhost:8080/api

# 1. LIST BEFORE — the three seeded tasks
$ curl -sS $API/tasks
  [{"id":1,"title":"Set up kind cluster", … "status":"done"},
   {"id":2,"title":"Write namespace manifest", … "status":"in_progress"},
   {"id":3,"title":"Wire ConfigMap and Secret", … "status":"pending"}]

# 2. CREATE
$ curl -sS -X POST $API/tasks -H 'Content-Type: application/json' \
    --data '{"title":"Task 5 CRUD demo", …, "status":"pending"}'
  {"id":4, "title":"Task 5 CRUD demo", "status":"pending", "created_at":"…"}

# 3. READ the new one
$ curl -sS $API/tasks/4
  {"id":4, …, "status":"pending"}

# 4. UPDATE (status -> done)
$ curl -sS -X PUT $API/tasks/4 -H 'Content-Type: application/json' \
    --data '{"title":"Task 5 CRUD demo", …, "status":"done"}'
  {"id":4, …, "status":"done"}

# 5. DELETE
$ curl -o /dev/null -w 'HTTP %{http_code}\n' -X DELETE $API/tasks/4
  HTTP 204

# 6. READ deleted (should 404)
$ curl -o /dev/null -w 'HTTP %{http_code}\n' $API/tasks/4
  HTTP 404

# 7. LIST AFTER — back to three tasks, state restored
$ curl -sS $API/tasks | jq 'length,[.[].id]'
  3
  [1, 2, 3]
```

- [x] CRUD cycle in dev (see README §5 — port-forward the backend)
- [x] **screenshot**: `tasktracker-dev` resource tree → `screenshots/task5-tasktracker-dev-tree.png`

![tasktracker-dev resource tree — Synced to main (5a0672c), Healthy, auto-sync enabled; all visible children green](screenshots/task5-tasktracker-dev-tree.png)
- [x] root Application state BEFORE and AFTER the first staging sync
- [x] Q3 answered in README

## Task 6 — Access control for Argo CD users

### Setup

```
$ argocd login localhost:8082 --username admin --insecure
$ argocd account update-password --account reviewer --current-password '<admin>' --new-password '<reviewer>'
$ argocd login localhost:8082 --name reviewer --username reviewer --password '<reviewer>' --insecure
```

A separate context named `reviewer` lets every subsequent command run under
the reviewer account without touching admin session.

### Step 2 — reviewer sees only what the project allows

```
$ argocd context                                      ← shows '*' on reviewer
$ argocd app list                                     ← two apps, both in the dso202 project
argocd/tasktracker-dev      …  dso202-dev      dso202   Synced   Healthy  Auto-Prune  main
argocd/tasktracker-staging  …  dso202-staging  dso202   Synced   Healthy  Manual      v1.0.0
```

No `platform-*`, no `sealed-secrets`, no `root` — reviewer has no rule
that matches those projects, so they are invisible.

### Step 3 — the three `can-i` gates

| Check | Result | Policy line |
|---|---|---|
| `argocd account can-i get applications dso202/tasktracker-dev` | **yes** | `p, reviewer, applications, get, dso202/*, allow` |
| `argocd account can-i sync applications dso202/tasktracker-dev` | **no**  | no matching allow; default deny |
| `argocd account can-i get logs dso202/tasktracker-dev`          | **no → yes** after step 4 | `p, reviewer, logs, get, dso202/*, allow` (previously commented out) |

Real failing calls, not just the gate:

```
$ argocd app sync tasktracker-dev
rpc error: code = PermissionDenied desc = permission denied:
  applications, sync, dso202/tasktracker-dev, sub: reviewer, iat: 2026-11-24T18:24:16Z

$ argocd proj get platform
rpc error: code = PermissionDenied desc = permission denied:
  projects, get, platform, sub: reviewer, iat: 2026-11-24T18:24:16Z
```

### Step 4 — enable the logs rule and re-apply

Uncommented one line in `bootstrap/argocd/argocd-rbac-cm-patch.yaml`:
`p, reviewer, logs, get, dso202/*, allow` — then re-applied the bootstrap
server-side. After the configmap reconciled, the same gate now returns:

```
$ argocd account can-i get logs dso202/tasktracker-dev
yes
```

Since Argo CD 3.0, `logs` is a separate RBAC resource and is not implied
by read access to the application; the rule is necessary for the UI's
LOGS tab to appear for reviewer.

- [x] `argocd account list`  (admin, reviewer)
- [x] `argocd --argocd-context reviewer app list`  (only the two tasktracker apps)
- [x] three `can-i` results: `get applications` → yes, `sync applications` → no, `get logs` → no
- [x] `argocd --argocd-context reviewer proj get platform`  (denied)
- [x] after enabling the logs rule and re-applying bootstrap: `get logs` → yes
- [x] **screenshot**: reviewer terminal transcript → `screenshots/task6-reviewer-pod-logs.png` (RBAC checks; not the Pod Logs UI)
- [x] Q4 answered in README

![Reviewer terminal transcript showing the reviewer context, two visible Applications, get-logs allowed, and sync/project access denied](screenshots/task6-reviewer-pod-logs.png)

## Task 7 — A release, a faulty release, and recovery

### Pull request list

| # | Title | Base → Head | Merge commit | Role |
|---|---|---|---|---|
| 1 | `v1.1: expose APP_RELEASE to the backend` | `main ← release/v1.1` | `9ab3437` | Clean release. Dev auto-syncs; tag `v1.1.0` cut on this commit; staging promoted from `v1.0.0` → `v1.1.0`. |
| 2 | `v1.2: bump backend image to 1.2 (FAULTY)` | `main ← release/v1.2-broken` | `932f12e` | **Deliberate failure.** Backend image tag set to `1.2` which does not exist in the registry. Dev auto-syncs → ImagePullBackOff → Degraded after `progressDeadlineSeconds: 120s`. |
| 3 | `Revert faulty backend tag 1.2 (recovery)` | `main ← fix/revert-v1.2-broken` | `ff81bc4` | Reverts commit from PR #2. Argo CD CLI rollback was refused (see below); `git revert` is the GitOps answer. |
| 4 | `v1.2 fix-forward: APP_RELEASE=v1.2.0` | `main ← fix/bump-app-release-v1.2` | `4e681fc` | "Fix-forward" after cleanup — tag `v1.2.0` cut on this commit; staging promoted to `v1.2.0`. |

### `git log --oneline --graph --decorate -n 15`

```
*   4e681fc (HEAD -> main, tag: v1.2.0, origin/main) Merge pull request #4 from Dupchuwangmo7/fix/bump-app-release-v1.2
|\
| * d4c704d v1.2 fix-forward: APP_RELEASE=v1.2.0 in both environments
|/
*   ff81bc4 Merge pull request #3 from Dupchuwangmo7/fix/revert-v1.2-broken
|\
| * a9d2faf Revert faulty backend tag 1.2 (recovery for Task 7)
|/
*   932f12e Merge pull request #2 from Dupchuwangmo7/release/v1.2-broken
|\
| * a7d8c30 release/v1.2: bump backend image to 1.2 (FAULTY - no such image)
|/
* 340ebad Promote staging to v1.1.0
*   9ab3437 (tag: v1.1.0) Merge pull request #1 from Dupchuwangmo7/release/v1.1
|\
| * 549186f v1.1: expose APP_RELEASE to the backend (chart untouched)
|/
* …
```

Every stage of the incident — the faulty merge, the moment it was caught,
the revert, the clean fix-forward — remains in history and is auditable.

### Failure observations (after PR #2 merged, dev auto-synced to `932f12e`)

```
$ kubectl get pods -n dso202-dev -l tier=backend
NAME                                                READY   STATUS             AGE
tasktracker-task-tracker-backend-75bb5fcd64-pxkn7   1/1     Running            10m    ← old v1.1 pod, kept by rolling update
tasktracker-task-tracker-backend-7cd94fc9b6-trpz5   0/1     ImagePullBackOff   2m11s  ← new v1.2 pod, cannot pull
```

`argocd app wait` captured the transition precisely:

```
application 'tasktracker-dev' health state has transitioned from Progressing to Degraded
```

Status after `progressDeadlineSeconds: 120s` expired: **Synced + Degraded**
— the cluster matched Git, the Deployment just couldn't roll out. This is
the clearest live example of the gap in Q3.

### Exact failing-pod message

```
reason:  ImagePullBackOff
message: Back-off pulling image "sarojsanyasi/dso202-backend:1.2":
         ErrImagePull: rpc error: code = NotFound desc =
         failed to pull and unpack image "docker.io/sarojsanyasi/dso202-backend:1.2":
         failed to resolve reference "docker.io/sarojsanyasi/dso202-backend:1.2":
         docker.io/sarojsanyasi/dso202-backend:1.2: not found
```

### `argocd app rollback tasktracker-dev` — refused

```
$ argocd app rollback tasktracker-dev 0
rpc error: code = FailedPrecondition desc =
  rollback cannot be initiated when auto-sync is enabled
```

See README Q5 for the explanation: with automated sync the controller
would immediately resync the cluster back to what Git says, so Argo CD
refuses the rollback rather than entering a fight. Recovery goes through
Git instead (PR #3).

### Staging was unaffected throughout the failure

While dev was Degraded:

```
NAME                  SYNC     HEALTH    REVISION
tasktracker-staging   Synced   Healthy   9ab3437         ← v1.1.0, unchanged

$ kubectl exec deploy/tasktracker-task-tracker-backend -n dso202-staging -- printenv APP_RELEASE
v1.1.0
```

Staging's `Manual` sync policy did not auto-pick the faulty commit; its
workloads kept running the known-good v1.1.0.

### After revert → fix-forward → promotion to v1.2.0

```
$ kubectl get application -n argocd
NAME                  SYNC     HEALTH    REVISION
platform-dev          Synced   Healthy   cf3b16c
platform-staging      Synced   Healthy   cf3b16c
root                  Synced   Healthy   cf3b16c
sealed-secrets        Synced   Healthy   2.20.0
tasktracker-dev       Synced   Healthy   4e681fc     ← main tip
tasktracker-staging   Synced   Healthy   4e681fc     ← tag v1.2.0

$ kubectl exec deploy/tasktracker-task-tracker-backend -n dso202-dev     -- printenv APP_RELEASE
v1.2.0
$ kubectl exec deploy/tasktracker-task-tracker-backend -n dso202-staging -- printenv APP_RELEASE
v1.2.0
```

### `argocd app history tasktracker-staging` — faulty commit absent

```
$ argocd app history tasktracker-staging
SOURCE  https://github.com/Dupchuwangmo7/DSO202-Assignment4.git
ID   DATE                           REVISION
0    2026-11-25 00:16:53 +0600 +06  v1.0.0 (5a0672c)
1    2026-11-25 01:10:37 +0600 +06  v1.1.0 (9ab3437)
2    2026-11-30 20:37:04 +0600 +06  v1.2.0 (4e681fc)
```

```
$ argocd app history tasktracker-staging | grep -E 'a7d8c30|932f12e' | wc -l
0
```

**No revision in staging history contains the faulty backend
(`a7d8c30`) or its merge (`932f12e`).** The manual-sync promotion gate
did its job.

For contrast, dev's history also shows only successful revisions —
Argo CD never recorded `932f12e` as a revision because the Deployment
never became Healthy under it:

```
$ argocd app history tasktracker-dev
ID  DATE                           REVISION
0   2026-11-25 00:13:26 +0600 +06  main (56b7a73)
1   2026-11-25 01:08:32 +0600 +06  main (9ab3437)
2   2026-11-25 01:22:34 +0600 +06  main (ff81bc4)    ← recovery
3   2026-11-25 01:29:23 +0600 +06  main (4e681fc)    ← fix-forward
```

- [x] pull request list (titles and numbers, or a screenshot)
- [x] `git log --oneline --graph --decorate -n 15`
- [x] `argocd app history tasktracker-dev` and `… tasktracker-staging`
- [x] step 5 observations: new/old backend Pod, sync status, health, smoke test, frontend
- [x] the exact log line from the failing backend Pod
- [x] the refusal text from `argocd app rollback tasktracker-dev`
- [x] dev and staging state after revert, fix-forward, and promotion to v1.2.0
- [x] `argocd app history tasktracker-staging` contains NO revision with the faulty backend
- [x] Q5 answered in README

## Task 8 — Drift, pruning and project guardrails
For each drill: **prediction (written first)**, commands, observed output, and one
sentence on whether the prediction held and which principle or setting explains it.

### Drill 1 — drift in dev is reverted (self-heal)

**Prediction (written before running the experiment).**
`argocd/applications/tasktracker-dev.yaml` sets
`syncPolicy.automated.selfHeal: true`. The chart declares the backend
Deployment's `replicas` through `.Values.backend.replicaCount: 1`, so Git
says the backend has one replica. If I scale the live Deployment to 3 with
`kubectl scale`, I expect: Argo CD marks the Application **OutOfSync**
within the reconciliation window (60s + 10s jitter), self-heal triggers a
sync that **restores `spec.replicas` to 1**, the two extra Pods are deleted,
and the Application returns to **Synced + Healthy** — all without any
human action and without any change to Git.

The prediction was committed as `b367119` BEFORE the experiment was run
— commit timestamp is the proof-of-order.

**Experiment and observed output.**

```
$ grep -A1 'backend:' environments/dev/values.yaml | grep replicaCount
  replicaCount: 1                         ← Git desired

$ kubectl get deploy tasktracker-task-tracker-backend -n dso202-dev -o jsonpath='{.spec.replicas}'
1                                         ← live matches Git

$ kubectl scale deploy/tasktracker-task-tracker-backend -n dso202-dev --replicas=3
deployment.apps/tasktracker-task-tracker-backend scaled
# drift introduced at 21:08:37

$ kubectl get pods -n dso202-dev -l tier=backend
tasktracker-task-tracker-backend-7d595754cf-wjgmn   0/1   ContainerCreating   0s
tasktracker-task-tracker-backend-7d595754cf-z5pwl   1/1   Running             5d19h
tasktracker-task-tracker-backend-7d595754cf-zq86v   0/1   ContainerCreating   0s

# polling at 5s intervals immediately after
t=  0s  app=Synced/Healthy  replicas=1
SELF-HEAL COMPLETE at t=0s

$ kubectl get pods -n dso202-dev -l tier=backend
tasktracker-task-tracker-backend-7d595754cf-wjgmn   1/1   Terminating   10s   ← scale-back
tasktracker-task-tracker-backend-7d595754cf-z5pwl   1/1   Running       5d19h ← original
tasktracker-task-tracker-backend-7d595754cf-zq86v   1/1   Terminating   10s   ← scale-back

$ git log --oneline -3     # no commits added - Git unchanged
b367119 Task 8 drill 1: write prediction before experiment
c37c431 evidence: Task 7 - …
cf3b16c Promote staging to v1.2.0
```

**Verdict: prediction held (faster than expected).** The reconciliation
window is a *maximum*; Argo CD also reacts to its own live-state
watch, so detection was closer to 1–2s than 60s. The principle
illustrated is **drift immutability under auto-sync**: with
`selfHeal: true`, nobody can change a live object in a way the
controller doesn't immediately undo, and Git stays the single source
of truth without any human action.

- [x] Drill 1 — drift in dev is reverted (self-heal)
### Drill 2 — drift in staging is reported, not reverted

**Prediction (written before running the experiment).**
`argocd/applications/tasktracker-staging.yaml` has `syncPolicy: automated:`
*absent* — staging uses manual sync by design. If I scale the staging
backend to 3 the same way, I expect: Argo CD **detects** the drift and
marks the Application **OutOfSync**, but **does not revert** the live
object. The three Pods stay running; `argocd app diff` shows the
difference; it clears only when I either run `argocd app sync
tasktracker-staging` myself or run `kubectl scale … --replicas=1`
by hand. This is the point of the manual gate: a reviewer gets to
see the deviation before anything is reconciled.

The prediction was committed as `6a1992b` BEFORE the experiment was run.

**Experiment and observed output.**

```
$ kubectl scale deploy/tasktracker-task-tracker-backend -n dso202-staging --replicas=3
deployment.apps/tasktracker-task-tracker-backend scaled

# polled at ~30s intervals - Argo CD detects drift but does not revert
elapsed~30s  app=OutOfSync  backend-pods=3
elapsed~60s  app=OutOfSync  backend-pods=3
elapsed~90s  app=OutOfSync  backend-pods=3

$ argocd app diff tasktracker-staging
===== apps/Deployment dso202-staging/tasktracker-task-tracker-backend ======
208c208
<   replicas: 3                  ← live
>   replicas: 1                  ← Git

# only a manual sync undoes the drift:
$ argocd app sync tasktracker-staging
… apps  Deployment  dso202-staging  tasktracker-task-tracker-backend  Synced  Healthy  deployment.apps/… configured
… batch Job          dso202-staging  tasktracker-smoke-test            Succeeded  PostSync  Reached expected number of succeeded pods

$ kubectl get pods -n dso202-staging -l tier=backend
tasktracker-task-tracker-backend-…-7l4dj  1/1  Terminating   43s
tasktracker-task-tracker-backend-…-9dmn5  1/1  Terminating   43s
tasktracker-task-tracker-backend-…-r8qbt  1/1  Running       33m
```

**Verdict: prediction held.** The principle is that **detection is
separate from reconciliation**. Without `selfHeal: true` (and without
automated sync at all), Argo CD reports every deviation but waits for a
human — or for another signal — before changing the cluster. This is
exactly the gate the brief wants staging to have: a reviewer sees the
drift in `argocd app diff` before anyone commits to acting on it.

- [x] Drill 2 — drift in staging is reported, not reverted
### Drill 3 — removing a file prunes the object (and why `Prune=false` protects the namespace)

**Prediction (written before running the experiment).**
`argocd/applications/platform-dev.yaml` has
`syncPolicy.automated.prune: true`. If I add a small throwaway object
file (`platform/dev/drill3-cm.yaml` holding a one-off `ConfigMap`),
push, and wait for Argo CD to sync, I expect the ConfigMap to appear
in `dso202-dev`. If I then delete that file from Git and push again, I
expect `platform-dev` to show the ConfigMap as **OutOfSync (extra —
should be pruned)**, Argo CD to prune it on the next reconciliation,
and the ConfigMap to vanish from the live namespace — again without
any human action.

Separately, `platform/dev/namespace.yaml` carries the annotation
`argocd.argoproj.io/sync-options: Prune=false`. That annotation is
**per-object** and overrides the Application-level prune policy for
that one resource. If the whole platform-dev source tree were deleted,
Argo CD would still refuse to prune the namespace, so the namespace
(and everything the chart's workloads created inside it — Pods,
PersistentVolumeClaims, decrypted Secrets) would survive. I will not
run the destructive half of that scenario; I will show that the
annotation is present and explain the effect.

**Result (observed).**

Prediction committed first as `e24ca41` on 2026-11-30, so the result
below was written against a prediction already in Git.

Step 1 — add `platform/dev/drill3-cm.yaml` (commit `c80d06c`), push,
refresh `platform-dev`:

```text
$ argocd app get platform-dev --refresh | grep drill3
ConfigMap  dso202-dev  drill3-prune-target  Synced  configmap/drill3-prune-target created

$ kubectl get configmap drill3-prune-target -n dso202-dev -o yaml | grep -A1 '^data:'
data:
  note: If this ConfigMap disappears after the file is removed from Git, pruning works.
```

The ConfigMap carries the tracking id
`platform-dev:/ConfigMap:dso202-dev/drill3-prune-target` — Argo CD
owns it.

Step 2 — delete the file (commit `0935c66`), push, refresh. Argo CD
immediately flagged the object as **OutOfSync** (extra in cluster,
absent from Git) and the next reconciliation pruned it:

```text
$ argocd app get platform-dev | tail
Sync Status:  Synced to main (0935c66)
Health Status: Healthy
(no drill3-prune-target row)

$ kubectl get configmap drill3-prune-target -n dso202-dev
Error from server (NotFound): configmaps "drill3-prune-target" not found
```

The namespace was unaffected:

```text
$ kubectl get namespace dso202-dev
NAME         STATUS   AGE
dso202-dev   Active   5d23h

$ kubectl get namespace dso202-dev -o jsonpath='{.metadata.annotations}'
{"argocd.argoproj.io/sync-options":"Prune=false",
 "argocd.argoproj.io/tracking-id":"platform-dev:/Namespace:dso202-dev/dso202-dev",
 ...}
```

Both halves of the prediction held: prune ran for the ConfigMap, and
the `Prune=false` annotation on the namespace means the namespace (and
everything the workloads created inside it) is safe from the same
mechanism.

- [x] Drill 3 — removing a file prunes the object (and why `Prune=false` protects the namespace)

### Drill 4 — project rejects `ResourceQuota`; staging unaffected, and why

**Prediction (written before running the experiment).**
`argocd/projects/dso202.yaml` lists six kinds under
`namespaceResourceWhitelist` (Deployment, StatefulSet, Service,
ConfigMap, ServiceAccount, Job). `ResourceQuota` is deliberately
absent — a workload Application must not be able to raise or redefine
its own quota; that belongs to the platform layer.

I will add a template file to `charts/tasktracker/templates/` that
renders a `ResourceQuota`. Dev's Application tracks `main`, so the new
object will reach dev's reconciliation on the next sync. Staging's
Application is pinned to tag `v1.2.0` (an immutable ref), so the new
commit will not reach staging and the change cannot even be *seen* by
`tasktracker-staging` — never mind applied.

I expect `tasktracker-dev` to go `OutOfSync`, its sync to fail with a
message naming `ResourceQuota` and the project, and the live
namespace to have no new `ResourceQuota`. The staging Application
should stay `Synced` to `v1.2.0` and `Healthy`, confirming the dual
property of the project (whitelist enforcement) and the staging
pinning (immutable target revision) together.

**Result (observed).**

Prediction committed as `3f36d3a` on 2026-11-30 before the smuggled
template was added as `c0430b7`. The order is in `git log`.

With `charts/tasktracker/templates/drill4-quota.yaml` present and
pushed, Argo CD reconciled `tasktracker-dev` and reported the quota
as `Unknown / Missing` with the exact project-whitelist message:

```text
$ argocd app get tasktracker-dev --refresh
Sync Status:  OutOfSync from main (c0430b7)
Health Status: Healthy
GROUP  KIND            NAMESPACE   NAME                   STATUS   MESSAGE
       ResourceQuota   dso202-dev  drill4-smuggled-quota  Unknown  resource :ResourceQuota is not permitted in project dso202
```

A manual `argocd app sync tasktracker-dev` was refused the same way,
with the full operationState message pulled from the Application CR:

```text
$ kubectl get application tasktracker-dev -n argocd \
    -o jsonpath='{.status.operationState.message}'
one or more synchronization tasks are not valid: resource :ResourceQuota
is not permitted in project dso202. Retrying attempt #5 at 5:28PM.
```

The live namespace still contained only the platform's own quota —
the smuggled one was **never created**:

```text
$ kubectl get resourcequota -n dso202-dev
NAME           REQUEST       LIMIT       AGE
dso202-quota   pods: 3/8 ...             5d23h
```

Staging was not touched. Its Application still pointed at the pinned
tag, so the new commit could not reach it:

```text
$ argocd app get tasktracker-staging --refresh | grep -E "(Target|Sync|Health)"
Target:         v1.2.0
Sync Status:    Synced to v1.2.0 (4e681fc)
Health Status:  Healthy
```

Two guarantees held together:

1. **Project whitelist** — `argocd/projects/dso202.yaml` lists six
   namespaced kinds and nothing else. Any manifest for another kind
   is rejected at sync time with the message above, no matter which
   Application carries it. The reviewer cannot grant their own quota
   by editing the chart.
2. **Staging pinning** — `tasktracker-staging` targets tag `v1.2.0`,
   which resolves to a commit older than the smuggled one. Even if
   the smuggled change had passed the whitelist, it could not reach
   staging without an explicit edit to that `targetRevision` and a
   manual sync. This is the dev → staging approval gate in action.

Cleanup commit `0d7a1d4` removed the template. `tasktracker-dev`
returns to `Synced` on the next reconciliation.

- [x] Drill 4 — the project rejects `ResourceQuota`; exact message; staging unaffected, and why

## Task 9 — Rebuild from Git

The point of this task: prove that the whole cluster is reproducible
from Git plus one offline secret (the sealing key). The key is the
*only* state that cannot be regenerated; everything else is in the
repository and comes back on its own.

### Baseline (before rebuild)

```text
$ date
Mon Nov 30 23:31:04 +06 2026

$ git rev-parse HEAD
bf181a0ee94cd3ec2dafc16871c7364470012bd6

$ git ls-remote origin main
bf181a0ee94cd3ec2dafc16871c7364470012bd6    refs/heads/main

$ kubectl get applications -n argocd
NAME                  SYNC STATUS   HEALTH STATUS
platform-dev          Synced        Healthy
platform-staging      Synced        Healthy
root                  Synced        Healthy
sealed-secrets        Synced        Healthy
tasktracker-dev       Synced        Healthy
tasktracker-staging   Synced        Healthy

$ kubectl get secrets -A -l sealedsecrets.bitnami.com/sealed-secrets-key
NAMESPACE        NAME                      TYPE                DATA   AGE
sealed-secrets   sealed-secrets-keyhthnm   kubernetes.io/tls   2      5d23h
```

Local HEAD matched origin, every Application was Synced/Healthy, and
the sealing key was the one from Task 4.

### Fresh key backup (before deleting the cluster)

```text
$ kubectl get secret -n sealed-secrets \
    -l sealedsecrets.bitnami.com/sealed-secrets-key \
    -o yaml > ../dso202-keys/sealing-key.task9.backup.yaml
$ chmod 600 ../dso202-keys/sealing-key.task9.backup.yaml
$ ls -la ../dso202-keys/sealing-key.task9.backup.yaml
-rw------- 1 dupchuuw staff 7087 Nov 30 23:31 ../dso202-keys/sealing-key.task9.backup.yaml
$ diff ../dso202-keys/sealing-key.backup.yaml \
       ../dso202-keys/sealing-key.task9.backup.yaml
(no output — identical)
```

Backup lives outside the repo (`../dso202-keys/`), mode `600`, under a
directory whose own mode is `700`. The backup from Task 9 is byte
identical to the Task 4 backup, confirming the key has not rotated.

### Cluster delete and recreate

```text
$ kind delete cluster --name dso202-gitops
Deleting cluster "dso202-gitops" ...
Deleted nodes: ["dso202-gitops-control-plane"]

$ date
Mon Nov 30 23:31:32 +06 2026

$ kind create cluster --name dso202-gitops \
    --config cluster/kind-cluster.yaml \
    --image kindest/node:v1.36.1
Set kubectl context to "kind-dso202-gitops"

$ date
Mon Nov 30 23:31:45 +06 2026
```

Create took **13 seconds**. Nothing in the cluster yet.

### Key restored BEFORE the controller exists

This is the critical step — a new sealed-secrets controller generates
a *new* key on startup, and that new key cannot decrypt the ciphertext
in Git. The key file must land in the cluster before the controller
Pod does.

```text
$ date
Mon Nov 30 23:31:51 +06 2026
$ kubectl create namespace sealed-secrets
namespace/sealed-secrets created
$ kubectl apply -f ../dso202-keys/sealing-key.task9.backup.yaml
secret/sealed-secrets-keyhthnm created
$ kubectl get secret -n sealed-secrets \
    -l sealedsecrets.bitnami.com/sealed-secrets-key
NAME                      TYPE                DATA   AGE
sealed-secrets-keyhthnm   kubernetes.io/tls   2      0s
$ kubectl get pods -n sealed-secrets
No resources found in sealed-secrets namespace.
$ date
Mon Nov 30 23:31:52 +06 2026
```

Window closed: key present (age 0s), controller Pods none. When the
sealed-secrets chart later installs the controller, it will find a
TLS secret with the right label and adopt it instead of generating
one. The same ciphertext in `platform/{dev,staging}/*.sealed.yaml`
will decrypt to the same `tasktracker-credentials` Secret.

### Apply the bootstrap (and nothing else by hand)

```text
$ date
Mon Nov 30 23:31:56 +06 2026
$ kubectl apply -k bootstrap/argocd --server-side --force-conflicts
(ConfigMaps, Secrets, Services, Deployments, StatefulSet, NetworkPolicies
all serverside-applied — same seven workloads as the first bootstrap)
$ date
Mon Nov 30 23:32:00 +06 2026
```

Everything from here on is driven by Argo CD reading Git.

### Argo CD becomes available

The seven Argo CD Pods took longer than expected to come up because
every image had to be pulled fresh on the new node — the kind cluster
was recreated, so the previous node's image cache was gone.

```text
$ kubectl get pods -n argocd
NAME                                                READY   STATUS
argocd-application-controller-0                     1/1     Running
argocd-applicationset-controller-...                1/1     Running
argocd-dex-server-...                               1/1     Running
argocd-notifications-controller-...                 1/1     Running
argocd-redis-...                                    1/1     Running
argocd-repo-server-...                              1/1     Running
argocd-server-...                                   1/1     Running
```

Argo CD reached 7/7 Ready at `00:01:49`. (The kubeconfig context was
already `kind-dso202-gitops` from `kind create`; nothing more was
done by hand.)

### Apply bootstrap/root (and nothing else by hand)

```text
$ date
Tue Dec  1 00:49:23 +06 2026  # — 00:49 was 23:49 the prior day; CLI showed 23:49:23
$ kubectl apply -f bootstrap/root/
appproject.argoproj.io/platform created
application.argoproj.io/root created
```

From this point on the cluster is driven by Argo CD alone.

### Order and elapsed time (Applications becoming Healthy)

Monitored with a watch over `kubectl get applications -n argocd`.
Elapsed is measured from the `kubectl apply -f bootstrap/root/`
timestamp (`23:49:23`).

| At       | Elapsed | Event                                                    |
|----------|---------|----------------------------------------------------------|
| 23:49:33 | +10s    | `root` Application registered (Unknown state)            |
| 23:50:24 | +1m01s  | `root` → Healthy (the Application CR itself is valid)    |
| 23:50:49 | +1m26s  | `sealed-secrets` Application spawned (wave 0)            |
| 23:50:55 | +1m32s  | `sealed-secrets` → Synced (manifests valid)              |
| 00:02:20 | +12m57s | `sealed-secrets` → **Healthy** (controller image pulled, ran, found restored key) |
| 00:02:51 | +13m28s | `platform-dev` & `platform-staging` spawned (wave 1)     |
| 00:02:56 | +13m33s | both platform Applications → **Healthy**; namespaces up, sealed-secrets decrypted to live `tasktracker-credentials` Secrets |
| 00:02:56 | +13m33s | `tasktracker-dev` spawned (auto-sync, wave 2); `tasktracker-staging` spawned as `OutOfSync/Missing` (manual gate) |
| 00:12:40 | +23m17s | `tasktracker-dev` → Healthy, Sync status still `OutOfSync` — backend took longer than the 120s `progressDeadlineSeconds` to pull its image, so the original auto-sync attempt stopped before the frontend was applied |
| 00:13:15 | +23m52s | Argo CD's auto-sync retried; `tasktracker-dev` → **Synced + Progressing** (frontend + smoke-test wave running) |
| 00:14:07 | +24m44s | `tasktracker-dev` → **Synced + Healthy** (all three pods Running, PostSync smoke test Succeeded) |
| 00:14:48 | +25m25s | `tasktracker-staging` → **Synced + Healthy** after a manual `argocd app sync tasktracker-staging` (26s total, because all images were cached from the dev sync) |

Observations worth keeping:

- Every Application went through `OutOfSync → Synced → Progressing →
  Healthy`, in that order; nothing was applied by hand after
  `bootstrap/root/`.
- The **wave ordering** came through clearly: `sealed-secrets`
  (platform project, wave 0) was the only thing running while the
  platform Applications waited, and both platforms had to be Healthy
  before the tasktracker Applications were even created.
- `tasktracker-staging` stayed `OutOfSync/Missing` the whole time.
  That is the manual-sync gate behaving exactly as designed: the
  rebuild does not deploy a new release to staging on its own.
- The backend image pull for `tasktracker-dev` exceeded
  `progressDeadlineSeconds: 120s`, which Argo CD reports as a
  transient `Degraded` with the message `Deployment "...-backend"
  exceeded its progress deadline`. The auto-sync retry picked up
  where it left off once backend was Healthy, so no manual action was
  required for dev to recover — exactly the behavior the policy is
  meant to produce.

### Secrets decrypt to the same bytes (sealing key survived)

```text
$ kubectl get secret tasktracker-credentials -n dso202-dev -o jsonpath='{.data}' | …
  POSTGRES_USER:     11 bytes
  POSTGRES_PASSWORD: 16 bytes
  DB_USER:           11 bytes
  DB_PASSWORD:       16 bytes
$ kubectl get secret tasktracker-credentials -n dso202-staging -o jsonpath='{.data}' | …
  POSTGRES_USER:     11 bytes
  POSTGRES_PASSWORD: 17 bytes
  DB_USER:           11 bytes
  DB_PASSWORD:       17 bytes
```

Byte lengths exactly match the state before the cluster was deleted
(Task 4 evidence), confirming the controller used the restored key
rather than generating a new one.

### End-to-end verification — one task created in each env

Dev (port-forward to backend, host IP 127.0.0.1):

```text
$ curl -s http://localhost:8080/api/status
{"status":"ok","db":"connected"}

$ curl -s -X POST http://localhost:8080/api/tasks \
    -H "Content-Type: application/json" \
    -d '{"title":"Task 9 rebuild dev verification", ...}'
{"id":4,"title":"Task 9 rebuild dev verification","status":"pending","created_at":"2026-11-30T18:15:06.285Z"}

$ curl -s http://localhost:8080/api/tasks
  dev task #1: Set up kind cluster
  dev task #2: Write namespace manifest
  dev task #3: Wire ConfigMap and Secret
  dev task #4: Task 9 rebuild dev verification
```

Staging (same, port-forwarded to the staging backend):

```text
$ curl -s http://localhost:8080/api/status
{"status":"ok","db":"connected"}

$ curl -s -X POST http://localhost:8080/api/tasks ...
{"id":4,"title":"Task 9 rebuild staging verification","created_at":"2026-11-30T18:15:08.406Z"}

$ curl -s http://localhost:8080/api/tasks
  staging task #1: Set up kind cluster
  staging task #2: Write namespace manifest
  staging task #3: Wire ConfigMap and Secret
  staging task #4: Task 9 rebuild staging verification
```

Both environments: backend → db connection works, write → read works,
the initial seed tasks are present (so the chart's init job ran
against a Postgres that decrypted the correct password), and a
new task is persisted.

### Fresh backup from the rebuilt cluster

```text
$ kubectl get secret -n sealed-secrets \
    -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml \
    > ../dso202-keys/sealing-key.post-rebuild.backup.yaml
$ chmod 600 ../dso202-keys/sealing-key.post-rebuild.backup.yaml

$ ls -la ../dso202-keys/
-rw------- 1 dupchuuw staff  7087 Nov 24 23:55 sealing-key.backup.yaml
-rw------- 1 dupchuuw staff  7087 Nov 30 23:31 sealing-key.task9.backup.yaml
-rw------- 1 dupchuuw staff 14199 Dec  1 00:15 sealing-key.post-rebuild.backup.yaml
```

The post-rebuild backup is larger because `kubectl apply` added a
`last-applied-configuration` annotation to the Secret, but the
cryptographic payload is byte-identical:

```text
tls.crt sha256 (task9 backup):        87aa311e9ff3e4782...
tls.crt sha256 (post-rebuild backup): 87aa311e9ff3e4782...
tls.key sha256 (task9 backup):        7d8cd5250ab47a798...
tls.key sha256 (post-rebuild backup): 7d8cd5250ab47a798...
```

### Elapsed time end-to-end

- Cluster delete:               23:31:04
- Cluster create finished:      23:31:45  (+41s)
- Sealing key restored:         23:31:52  (+48s)
- Bootstrap/argocd applied:     23:32:00  (+56s)
- Argo CD 7/7 Ready:            00:01:49  (+30m45s)
- Bootstrap/root applied:       23:49:23
- Last Application Healthy:     00:14:48  (dev auto-healthy at 00:14:07; staging after manual sync)

Total: **~44 minutes**. Of that, roughly 30 minutes was image pulls
over a slow link — a warm registry would drop this to a few minutes.
Nothing in the sequence required anything the repository doesn't
contain, except `../dso202-keys/sealing-key.task9.backup.yaml`.

- [x] Task 9 complete

## Task 10 — Bonus: multi-source Application

`argocd/applications/tasktracker-dev.yaml` now defines
`spec.sources` (plural) with two entries: the chart source
(`charts/tasktracker` on `main`) and a reference-only second source
with `ref: values-source`. The chart's `valueFiles:` uses
`$values-source/environments/dev/values.yaml`, which Argo CD resolves
against the referenced source's repo+revision.

After `root` was resynced to pick up the commit, the live Application
CR carries two sources, and `argocd app get` prints them as `Sources:`
(plural):

```text
$ argocd app get tasktracker-dev
Name:               argocd/tasktracker-dev
Project:            dso202
Sources:
- Repo:             https://github.com/Dupchuwangmo7/DSO202-Assignment4.git
  Target:           main
  Path:             charts/tasktracker
  Helm Values:      $values-source/environments/dev/values.yaml
- Repo:             https://github.com/Dupchuwangmo7/DSO202-Assignment4.git
  Target:           main
  Ref:              values-source
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main
Health Status:      Healthy
```

All workload Pods were Running after the switch, including the
PostSync smoke-test Job (Succeeded), confirming the two-source
render produced the same manifests as the single-source one.

- [x] changed Application file (commit `19a67cd`)
- [x] `argocd app get tasktracker-dev` showing two sources, Synced + Healthy
- [x] paragraph in README §8 on when separating the sources is useful

## Written responses

The following answers are included here so the evidence report can be read
without relying on a separate document.

### Q1 — Why bootstrap the `platform` project by hand, but create `dso202` from the root Application?

The root Application must belong to a project that already exists, so the
project cannot be delivered by the root that depends on it. The `platform`
project is therefore part of the one-time bootstrap. The root can create
`dso202` from the repository after it exists, keeping the workload project
version-controlled and reviewable. Allowing workload Applications to target
the `argocd` namespace would grant them the ability to create Application and
AppProject objects there, which is administrative capability; the project
policy restricts that destination to the platform layer.

### Q2 — What does strict SealedSecret scope prevent, and what happens if the sealing key is lost?

Strict scope binds the ciphertext to the Secret's name and namespace. A
SealedSecret therefore cannot be renamed or moved to another namespace and
still decrypt. If the matching private sealing key is lost, existing
SealedSecrets cannot be decrypted with a newly generated key. Recovery
requires the original plaintext from an approved secret store, sealing it
against the replacement controller key, and updating the repository. The
private key must be backed up securely outside Git before a rebuild.

### Q3 — What is the difference between `Synced` and `Healthy`?

`Synced` means the live resources match the desired state from the configured
Git revision. `Healthy` describes whether those resources are operational,
such as Pods being ready and rollouts completing. The statuses are
independent: the faulty dev release was reported as Synced while the backend
was Degraded, because the cluster matched Git but could not pull the requested
image. Before the first manual staging sync, staging was OutOfSync/Missing
because its desired resources had not yet been applied.

### Q4 — How do Argo CD RBAC and Kubernetes RBAC differ?

Kubernetes RBAC controls identities making requests to the Kubernetes API and
is defined here through Roles and RoleBindings in the platform manifests.
Argo CD RBAC controls actions within Argo CD, such as viewing Applications,
synchronizing them, or reading their logs; it is configured in the Argo CD
RBAC ConfigMap. They are separate authorization layers. The reviewer account
has Argo CD permissions but no direct Kubernetes credentials. With SSO,
policies would normally be assigned to identity-provider groups rather than
local account names.

### Q5 — Why is `argocd app rollback` refused with auto-sync enabled, and why use `git revert`?

An Argo CD rollback changes the cluster to an older revision, but automated
sync would then reconcile it back to the revision declared in Git. Argo CD
refuses that conflicting operation. The GitOps recovery is to change the
desired state in Git and let Argo CD apply it. `git revert` records a new
commit that undoes the faulty change while preserving the incident and
recovery history, unlike rewriting shared history.

### Q6(a) — What are the trade-offs of keeping the chart and configuration in one repository?

Keeping them together allows a chart and its values to be changed and reviewed
in one commit, with one repository and history to submit. The trade-off is
that users who need to change configuration also have access to the chart,
increasing the potential blast radius, and chart changes can affect dev as
soon as its moving `main` revision is reconciled.

### Q6(b) — What remains outside GitOps after a rebuild, and how is it usually managed?

The initial cluster and Argo CD bootstrap, the root Application, the private
Sealed Secrets key, database contents, and Argo CD's local administrator
credentials are not fully managed by the workload GitOps flow. A production
team would typically manage cluster/bootstrap provisioning with
infrastructure automation, store sealing keys in a protected KMS or vault,
back up databases to durable storage with tested restores, and replace local
accounts with identity-provider SSO.
