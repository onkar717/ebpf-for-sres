# Lab 01: OOM kills, and what PAGES really means

You get an alert that a pod restarted with exit code 137. You want to know which process was killed and how close to the limit it was. `trace_oomkill` tells you the first part. The second part is where it gets confusing.

Tested with: kind `kindest/node:v1.37.0`, kernel 7.0.0-44-generic, cgroup v2, Inspektor Gadget v0.59.0. See [setup](../../setup/kind.md).

## Run it

A pod with a 128Mi limit:

```bash
kubectl create namespace oomkill-demo
kubectl create deployment oomkill-demo --image=busybox -n oomkill-demo -- sleep inf
kubectl set resources deployment oomkill-demo -n oomkill-demo --limits=memory=128Mi
kubectl wait --for=condition=Ready pod -l app=oomkill-demo -n oomkill-demo
```

Terminal 1:

```bash
kubectl gadget run trace_oomkill:v0.59.0 -n oomkill-demo
```

Terminal 2, eat memory until the kernel steps in:

```bash
kubectl exec -n oomkill-demo deploy/oomkill-demo -- tail /dev/zero
```

```
command terminated with exit code 137
```

Terminal 1:

```
K8S.NODE              K8S.NAMESPACE  K8S.PODNAME                    K8S.CONTAINERNAME  COMM  PID     TID     TPID    TCOMM  PAGES
ig-lab-control-plane  oomkill-demo   oomkill-demo-5b8545d578-9rkl2  busybox            tail  167544  167544  167544  tail   1081343
```

`COMM` is the process that asked for memory, `TCOMM` the one the kernel killed. Here they're the same `tail`. They don't have to be: a process can trigger the OOM and a bigger one next to it gets killed.

Kubernetes sees it too on this version: the container restarted and `lastState.terminated.reason` is `OOMKilled`. With cgroup v2 and Kubernetes 1.28+, the kubelet sets `memory.oom.group`, so the whole container is killed, not only the process ([kubernetes#117793](https://github.com/kubernetes/kubernetes/pull/117793)). Since 1.32 a cluster can turn this off with the kubelet setting `singleProcessOOMKill: true` ([kubernetes#126096](https://github.com/kubernetes/kubernetes/pull/126096)). On older setups only PID 1 dying was reported, and a killed child process was invisible to Kubernetes. That's where this gadget earns its keep.

## PAGES is not what you think

1081343 pages is about 4GiB. The pod has a 128Mi limit. So what is it?

PAGES comes from `oc->totalpages` in the kernel's `oom_kill_process()`. For a cgroup OOM that is the cgroup's memory limit plus the swap the cgroup is allowed to use. Not the memory the process used.

The interesting part is which cgroup. Look at both levels:

```bash
# inside the kind node
cat /sys/fs/cgroup/kubelet.slice/.../kubelet-kubepods-burstable-pod<UID>.slice/memory.max        # 134217728
cat /sys/fs/cgroup/kubelet.slice/.../kubelet-kubepods-burstable-pod<UID>.slice/memory.swap.max   # max
cat /sys/fs/cgroup/kubelet.slice/.../pod<UID>.slice/cri-containerd-<ID>.scope/memory.swap.max    # 0
```

The container cgroup has swap disabled. The pod cgroup has the same 128Mi limit and no swap limit. The pod cgroup also holds the pause container, which is my guess for why it hits 128Mi first. Either way, you can check which level ran out:

```bash
grep oom /sys/fs/cgroup/kubelet.slice/.../pod<UID>.slice/memory.events.local
```

```
oom 1
oom_kill 0
oom_group_kill 0
```

So the math is the pod limit plus the node's swap:

```
128Mi / 4KiB          =   32768 pages
swap 4194300 KiB / 4  = 1048575 pages
                        -------
                        1081343
```

With `docker run -m 512M` (and `ig` instead of kubectl), PAGES is 262144: Docker allows as much swap as memory by default, so 131072 + 131072.

What to take from it: PAGES tells you the size of the box the process was in, not how full it was. If PAGES is far above the limit you set, swap is in play somewhere in the cgroup tree.

## Upstream

The gadget docs didn't explain PAGES and showed old columns. Fixed in inspektor-gadget#6054 (merged 17 Dec 2026).
