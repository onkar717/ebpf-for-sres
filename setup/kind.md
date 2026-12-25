# Lab setup: kind and Inspektor Gadget

## Cluster

```bash
kind create cluster --name ig-lab --image kindest/node:v1.37.0
kubectl get nodes -o wide
```

Check you are on cgroup v2, the labs assume it:

```bash
docker exec ig-lab-control-plane stat -fc %T /sys/fs/cgroup   # cgroup2fs
```

## Inspektor Gadget

Get `kubectl-gadget` from the [releases page](https://github.com/inspektor-gadget/inspektor-gadget/releases) and deploy it:

```bash
kubectl gadget deploy
kubectl gadget version
```

```
Client version: v0.59.0
Server version: v0.59.0
```

## If your network is slow

None of this is specific to eBPF, but it cost me most of an evening.

**Image pulls inside the kind node stall.** The gadget image stuck at 23MB for over 10 minutes inside the node, while the same image pulled on the host in 41 seconds. Pull on the host and import:

```bash
docker pull ghcr.io/inspektor-gadget/inspektor-gadget:v0.59.0
docker save --platform linux/amd64 ghcr.io/inspektor-gadget/inspektor-gadget:v0.59.0 \
  | docker exec -i ig-lab-control-plane ctr -n k8s.io images import --snapshotter=overlayfs -
```

**`kind load docker-image` fails** with:

```
ctr: content digest sha256:0293b8d4...: not found
```

It imports with `--all-platforms`, and Docker's containerd image store only has the layers for your platform. The `docker save --platform` pipe above avoids that.

**`kubectl gadget deploy` times out** with `Error: timed out waiting for the condition` while the image is still pulling. Not a real failure, wait for the pod:

```bash
kubectl -n gadget wait --for=condition=Ready pod -l k8s-app=gadget --timeout=1800s
```

**kubelet ignores the image you imported.** The DaemonSet uses `imagePullPolicy: Always`. For a local lab only:

```bash
kubectl -n gadget patch ds gadget --type=json \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/imagePullPolicy","value":"IfNotPresent"}]'
```

If kubelet is already stuck on a stalled pull, restarting the runtime in the node clears it:

```bash
docker exec ig-lab-control-plane sh -c 'systemctl restart containerd && systemctl restart kubelet'
```

## "too many open files" from a gadget

With more than one kind cluster on a machine, gadgets can fail with:

```
couldn't initialize inotify: too many open files
```

A new kind or minikube node can also exit right after it starts, with `Failed to create control group inotify object: Too many open files` in its log. Ubuntu's default `fs.inotify.max_user_instances` is 128. Raise it, and keep it across reboots:

```bash
sudo sysctl fs.inotify.max_user_instances=512 fs.inotify.max_user_watches=524288
printf 'fs.inotify.max_user_instances=512\nfs.inotify.max_user_watches=524288\n' | sudo tee /etc/sysctl.d/99-inotify.conf
```

## Ubuntu 7.0 kernels and `ig`

On Ubuntu kernels from 7.0.0-38, `ig` v0.59.0 misses most containers started after it (kernel regression, inspektor-gadget#6037). On my 8-CPU laptop it saw 3 of 10 new containers. `ig` built from main (with #6038) saw 10 of 10. If a gadget shows nothing for a container you just started, start the container first, or use a build that has the fix.

## Running OOM labs safely

Run OOM tests inside kind with a small memory limit, not with large `docker run -m` containers on your laptop. `docker run -m 512M` also allows 512M of swap by default, and in my kind setup the pod cgroup had no swap limit at all (see lab 01). On a 7GB laptop that's worth being careful about.
