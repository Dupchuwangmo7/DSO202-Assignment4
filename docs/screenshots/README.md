# Evidence screenshots

The PNGs in this directory are embedded in [`../evidence.md`](../evidence.md).
The table below describes the supplied captures as they exist; it does not
claim that a screenshot proves more than it shows.

| File | Task | Captures |
|---|---|---|
| `task2-argocd-ui-signed-in.png` | Task 2 | Argo CD v3.5.6 Applications page after admin sign-in. The list is empty because this capture was taken before the Applications were created. |
| `task3-root-app-tree.png` | Task 3 | Root Application resource tree with the workload AppProject and five child Applications. The root and dev child are progressing in this snapshot. |
| `task5-tasktracker-dev-tree.png` | Task 5 | `tasktracker-dev` resource tree with healthy workload resources at the time of capture. |
| `task6-reviewer-pod-logs.png` | Task 6 | Reviewer terminal transcript showing visible Applications, RBAC checks, and denied operations. This is not a screenshot of the Argo CD Pod Logs UI. |

No Task 7 screenshot is included. The report records that task's release and
recovery evidence using command output and Git history. If the assignment
requires a browser screenshot of the reviewer opening Pod logs, capture that
view separately before submission.
