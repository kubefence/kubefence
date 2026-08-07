# Troubleshooting

## Plugin not starting

**Symptom:** The `kubefence` DaemonSet pods are not running, or the plugin
container is crash-looping.

**Step 1 — Check kernel version**

```bash
uname -r
```

The kernel must be 5.13 or later. If the kernel is older, kubefence refuses to
start with:

```
nono-nri: kernel X.Y is too old: nono-nri requires Linux 5.13+ for Landlock LSM support
```

Upgrade the node kernel or use a node image with a compatible kernel.

**Step 2 — Plugin stuck in `Init:0/2`**

The plugin gates on node setup finishing before it connects to NRI, so this is
the expected state during a fresh install (see
[Startup ordering](architecture.md#startup-ordering)). Check what it is waiting
for:

```bash
kubectl logs -n kube-system -l app.kubernetes.io/component=plugin \
  -c wait-for-node-setup --tail=20
```

It waits for `/run/kubefence/node-setup.done`, `/run/kubefence/kata-setup.done`
(only when `kata.enabled=true`), and the NRI socket. If it never clears, the
corresponding setup DaemonSet has not completed — its init container is failing,
or it has no node to run on. The wait gives up after 300s and starts anyway with:

```
WARNING: node setup markers not present after 300s — starting anyway.
```

Verify the markers directly on the node with `ls /run/kubefence`.

**Step 3 — Check NRI socket**

```bash
# On the node (or via kubectl exec into a privileged pod)
ls -la /var/run/nri/nri.sock
```

The NRI socket must exist. If it is missing, NRI is not enabled in containerd.
The `kubefence-node-setup` DaemonSet should enable it automatically; check
whether node-setup has completed successfully:

```bash
kubectl rollout status daemonset/kubefence-node-setup -n kube-system
kubectl logs -n kube-system -l app.kubernetes.io/component=node-setup --tail=50
```

**Step 4 — Check plugin logs**

```bash
kubectl logs -n kube-system -l app.kubernetes.io/component=plugin --tail=100
```

Look for startup errors. Common messages:

- `"reading config: ..."` — config file not found or not mounted
- `"runtime_classes must not be empty"` — `config.runtimeClasses` is empty in Helm values
- `"nono_bin_path must not be empty"` — `config.nonoBinPath` not set
- `"stat /opt/nono-nri/nono: no such file or directory"` — nono binary not copied by node-setup

!!! tip
    Check node-setup logs first. If node-setup has not completed, the nono
    binary will not be present at the expected host path.

---

## Containers not sandboxed

**Symptom:** Pods are running but nono is not injecting — `/proc/1/cmdline`
shows the original command without the nono prefix.

**Step 1 — Verify RuntimeClass is set**

```bash
kubectl get pod <pod-name> -o jsonpath='{.spec.runtimeClassName}'
```

If this is empty, the pod is using the default runtime and will not be
intercepted by kubefence. Add `runtimeClassName: kata-nono-sandbox` (Kata) or
`runtimeClassName: nono-runc` (runc) to the pod spec.

**Step 2 — Check plugin logs for the pod**

```bash
kubectl logs -n kube-system -l app.kubernetes.io/component=plugin | grep <pod-name>
```

If you see a log entry with `"decision":"skip"`, the plugin received the event
but chose not to inject. The `"reason"` field explains why:

- `"runtime_class_not_matched"` — the pod's RuntimeClass handler is not in `config.runtimeClasses`
- `"no_runtime_handler"` — the pod has no RuntimeClass at all

Verify that the RuntimeClass handler exactly matches one of the entries in
`config.runtimeClasses`. The match is case-sensitive.

If the ConfigMap already lists the handler but the plugin still skips (or still
injects for one you removed), the running plugin is on a stale config: it parses
`10-nono-nri.toml` once at startup. Charts after 0.8.0 carry a `checksum/config`
annotation that rolls the DaemonSet whenever the config changes; on 0.8.0 and
earlier, run `kubectl rollout restart ds/kubefence -n kube-system` after any
`helm upgrade` that touched `config.*`.

**Step 3 — Verify nono binary on host**

```bash
# On the node (or via kubectl exec into a privileged pod)
ls -la /opt/nono-nri/nono
```

If the binary is absent, node-setup has not completed. Check node-setup status
and logs as described in the previous section.

**Step 4 — Was containerd restarted while the pod was created?**

A containerd restart drops the plugin's NRI connection. The plugin reconnects on
its own, but pods created in that window start with no `/nono` mount and no
seccomp profile while still reporting `Running` — `grep ^Seccomp: /proc/self/status`
returns `0` instead of `2`. Recreate the pod:

```bash
kubectl delete pod <pod-name> && kubectl apply -f <manifest>
```

The setup DaemonSets' own restarts are covered by the startup gate; a manual
`systemctl restart containerd` is not.

---

## Container exits 1 with `Permission denied (os error 13)`

**Symptom:** the container starts, `kubectl logs` shows the nono banner and
`Applying sandbox...`, then:

```
nono: Command execution failed: Permission denied (os error 13)
```

and the pod goes to `Error` with exit code 1.

**Cause:** the container's `command` is a bare interpreter name. kubefence
prepends `/nono` to `PATH`, so `bash` resolves to nono's own `/nono/bash`
wrapper, and re-entering nono from inside an already-applied sandbox is denied.

**Fix:** use an absolute path — `["/bin/bash", "-c", ...]`, not
`["bash", "-c", ...]`. The same applies to anything the workload spawns by bare
name; inside the sandbox a bare `sh` reports `bash: /nono/sh: Permission
denied`. See
[The container command must be an absolute path](usage.md#the-container-command-must-be-an-absolute-path).

---

## `kubectl attach` hangs with no prompt

**Symptom:** `kubectl attach -it pod/<name>` prints

```
If you don't see a command prompt, try pressing enter.
```

and nothing else, however many times you press enter.

**Step 1 — Check what PID 1 actually is**

```bash
kubectl get pod <name> -o go-template='{{range .spec.containers}}{{.command}} stdin={{.stdin}} tty={{.tty}}{{"\n"}}{{end}}'
```

`sleep infinity` is the usual answer. `stdin` and `tty` are honoured, so attach
connects — but sleep never reads stdin and never writes stdout, so there is
nothing on the other end. Attach streams to the existing PID 1; it cannot start
a shell the way `exec` does. Recreate the pod with `command: ["/bin/bash", "-i"]`
(`command` is immutable, so it must be delete-and-recreate), or use
`deploy/shell-pod.yaml`.

**Step 2 — If PID 1 is a shell, press enter once**

bash prints its first prompt when it starts, which is before you attached, and
attach only replays new output. One newline produces a fresh prompt.

**Step 3 — Getting out**

Detach with ctrl-P ctrl-Q. It is a two-key sequence — a lone ctrl-P is forwarded
into the container (it shows up as `^P` in `kubectl logs`). ctrl-C and ctrl-D
end the shell, and since the shell is PID 1, `restartPolicy: Never` means the
pod is finished.

---

## Workload aborts with exit 137/134 and no output

**Symptom:** a sandboxed container exits 134 (SIGABRT). `kubectl logs` shows the
nono banner, then nothing — no error text from the workload at all.

**Cause:** the `default` profile grants `/proc/self` resolved to the wrap
target's PID at sandbox setup, so only the process nono `exec`s into can read
its own `/proc/self`. Bun-based CLIs (Claude Code 2.x among them) read
`/proc/self/maps` at startup and call `abort()` without printing anything when
denied. This bites whenever the workload runs as a *forked child* — typically a
multi-command `bash -c` startup script. Confusingly, a single-command
`bash -c "claude"` works (bash execs without forking) while
`bash -c "claude; echo done"` dies.

**Fix:** end the container command with `exec <program>` so it inherits the
wrap target's PID:

```yaml
command: ["/bin/bash", "-c"]
args: ["setup-steps && exec claude -p 'prompt'"]
```

**Diagnosis when in doubt:** run the workload under `strace -f` in a scratch
pod; the abort follows an `EACCES` on `openat("/proc/self/maps")`. The blunt
fallback is `NONO_ALLOW=/proc` in the pod env (grants all of the container's
`/proc`), which also covers forked children if a workload genuinely needs that.

---

## Kata VM issues

**Symptom:** Kata pods fail to start, or nono fails inside the VM with
`"Landlock is not supported by the current kernel"`.

**Step 1 — Check KVM availability**

```bash
# On the node
ls -la /dev/kvm
```

If `/dev/kvm` does not exist, the node does not have KVM hardware acceleration
or it is not enabled. Kata requires KVM.

**Step 2 — Check /dev/shm size**

Kata uses `/dev/shm` as a memory backend for NUMA configuration. The default
64 MB is too small for typical Kata VM sizes.

```bash
df -h /dev/shm
```

If `/dev/shm` is smaller than the VM memory size, Kata pods will fail to
start. On Kind nodes, remount with a larger size:

```bash
mount -o remount,size=16g /dev/shm
```

!!! warning
    This change is not persistent across node restarts on Kind clusters.

**Step 3 — Check kata-deploy rollout**

```bash
kubectl rollout status daemonset/kata-deploy -n kube-system --timeout=5m
```

The kubefence kata-setup DaemonSet waits for kata-deploy to write its QEMU
config before proceeding. If kata-deploy is not rolled out, the `kata-nono-qemu`
handler will not be configured.

**Step 4 — Check kata-setup logs**

```bash
kubectl logs -n kube-system -l app.kubernetes.io/component=kata-setup --tail=100
```

Look for errors installing the guest extension image or patching the kata config.

**Step 5 — Nested KVM (Kind clusters)**

If running Kata inside a Kind cluster (nested KVM), also set:

```yaml
kata:
  qemu:
    machineAccelerators: "kernel_irqchip=split"
```

This is required for nested-KVM stability. Without it, Kata VMs may crash or
hang intermittently.

**Step 6 — inotify limits (`too many open files`)**

If pods stay in `ContainerCreating` with:

```
failed to create shim task: Creating watcher returned error too many open files
```

the host has run out of inotify instances — each Kata shim allocates watchers,
and distro defaults (often `max_user_instances = 128`) are far too low. Raise
them on the **host**, not in the cluster:

```bash
sudo sysctl -w fs.inotify.max_user_instances=8192
sudo sysctl -w fs.inotify.max_user_watches=1048576
```

Persist in `/etc/sysctl.d/` — `sysctl -w` is lost on reboot. This is a host
limit, so it presents as a Kata failure even though nothing is wrong with the
Kata configuration.

---

## Log interpretation

The kubefence plugin emits structured JSON logs for every container event.

**Key fields:**

| Field | Description |
|-------|-------------|
| `msg` | Event type: `"injected"`, `"skip"`, `"container-stopping"`, `"container-removed"` |
| `decision` | Either `"inject"` or `"skip"` |
| `container_id` | The container ID (truncated) |
| `pod` | Pod name |
| `namespace` | Pod namespace |
| `profile` | nono profile applied (or would have been applied) |
| `runtime_handler` | RuntimeClass handler name from the pod spec |
| `reason` | For `"skip"` decisions, the reason the container was not sandboxed |
| `level` | `INFO` for normal decisions; `WARN` for non-critical errors |

**Example — injection:**

```json
{
  "time": "2025-01-15T10:23:45Z",
  "level": "INFO",
  "msg": "injected",
  "decision": "inject",
  "container_id": "abc123def456",
  "pod": "my-agent",
  "namespace": "default",
  "profile": "claude-code",
  "runtime_handler": "kata-nono-qemu"
}
```

**Example — skip:**

```json
{
  "time": "2025-01-15T10:23:46Z",
  "level": "INFO",
  "msg": "skip",
  "decision": "skip",
  "container_id": "xyz789",
  "pod": "nginx-pod",
  "namespace": "default",
  "profile": "",
  "runtime_handler": "runc",
  "reason": "runtime_class_not_matched"
}
```

**Example — non-critical warning:**

```json
{
  "time": "2025-01-15T10:24:00Z",
  "level": "WARN",
  "msg": "failed to write state metadata",
  "container_id": "abc123",
  "error": "mkdir /var/run/nono-nri/...: permission denied"
}
```

!!! note
    `WARN` level entries indicate non-critical errors. The container is still
    sandboxed when a state write fails — the failure only affects audit metadata
    and cleanup, not the nono injection itself.

    NRI SDK internals emit their own logs in logrus format
    (`time="..." level=info msg="..."`). These are from the SDK, not the
    kubefence plugin.
