# Debugging Flows: `CrashLoopBackOff` vs `ImagePullBackOff`

Don't waste time running `kubectl logs` on a container that never started. Check the Pod status first (`kubectl get pods`), then follow the matching flow.

---

## 1. `CrashLoopBackOff` Flow *(Container starts, then crashes)*

The container started at least once, but the main process exited with an error.

| Step | Command | What You're Looking For |
| :---: | :--- | :--- |
| **1. Logs (previous)** | `kubectl logs <pod> --previous` | Application stack trace, missing env var, bad config |
| **2. Describe** | `kubectl describe pod <pod>` | Exit code (`137` = OOMKilled, `1` = app error), failed probe, `command`/`args` |
| **3. Events** | `kubectl get events --sort-by='.lastTimestamp' -n <ns>` | Timeline of restarts or node-level issues |
| **4. Exec / Shell** | `kubectl exec -it <pod> -- sh` | Missing files, file permissions, or internal DNS resolution *(works only while the container is running)* |
| **5. Debug (if `exec` fails)** | `kubectl debug <pod> -it --copy-to=<debug-pod> --container=<name> -- sh` *(or add `--image=busybox`)* | Inspect the filesystem/environment when the container crashes in under a second. Alternatively, temporarily override the container `command` with `["sleep", "3600"]` to keep it running while you investigate. |

### Common Exit Codes
- **`0`** — Completed cleanly (check `restartPolicy` or if the process exited too early)
- **`1`** — General application error (check container logs)
- **`137`** — Killed by `SIGKILL` (often **OOMKilled** → confirm `Reason: OOMKilled` in `describe`→ raise the `memory` limit)
- **`143`** — Graceful termination (`SIGTERM`)

---

## 2. `ImagePullBackOff` / `ErrImagePull` Flow *(Container never starts)*

> ⚠️ **Do NOT run `kubectl logs --previous` here** — it will return an error like `container "..." is waiting to start: image can't be pulled`. Go straight to **`describe`** and **`events`**.

| Step | Command | What You're Looking For |
| :---: | :--- | :--- |
| **1. Describe** | `kubectl describe pod <pod>` | `Events` section: image/tag typo, `401/403 Unauthorized`, or registry network/DNS error |
| **2. Events** | `kubectl get events --sort-by='.lastTimestamp' -n <ns>` | Confirm whether the pull failure is isolated or affecting the namespace |
| **3. Check image spec** | `kubectl get pod <pod> -o jsonpath='{.spec.containers[*].image}'` | Verify the exact image name and tag against the target registry |
| **4. Pull secrets** | `kubectl get pod <pod> -o jsonpath='{.spec.imagePullSecrets}'` | Confirm the `docker-registry` Secret exists and is valid in the namespace |

---

## `Express` Cheat Sheet
```bash
# Identify the exact Pod state first
kubectl get pods -n <ns>
# If CrashLoopBackOff  -> kubectl logs <pod> --previous
# If ImagePullBackOff  -> kubectl describe pod <pod>
