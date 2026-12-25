# Lab 04: slow writes, and which tool to trust

An app's p99 goes up and the only clue is "the node disk looks busy". You want two answers fast: which pod is waiting on the disk, and is the disk itself slow or is something else adding the wait. This lab runs four Inspektor Gadget tools against one write-heavy pod and shows where each one helps and where it misleads.

Tested with: kind `kindest/node:v1.37.0`, kernel 7.0.0-44-generic, Inspektor Gadget v0.59.0. The host disk is NVMe with dm-crypt (LUKS) and LVM under ext4, which matters in the last section. See [setup](../../setup/kind.md).

## The workload

A pod that writes 4 KiB blocks with `O_DSYNC`, so every write waits until the data is on disk. That's roughly what a database does on commit.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: slow-writer
  namespace: disk-lab
spec:
  containers:
  - name: writer
    image: ubuntu
    command: ["sh", "-c", "while true; do dd if=/dev/zero of=/tmp/data bs=4k count=500 oflag=dsync 2>/dev/null; done"]
```

```bash
kubectl create namespace disk-lab
```

Before you apply it, take a baseline of the node's disk latency (see the `profile_blockio` section). Then:

```bash
kubectl apply -f slow-writer.yaml
kubectl wait -n disk-lab --for=condition=Ready pod/slow-writer
```

## 1. trace_fsslower: who is waiting

Show file operations slower than 5ms in the namespace:

```bash
kubectl gadget run trace_fsslower:v0.59.0 -n disk-lab --min 5000 \
  --fields k8s.podName,proc.comm,delta,offset,size,op,file
```

```
K8S.PODNAME                    COMM                DELTA   OFFSET     SIZE OP         FILE
slow-writer                    dd                 6.46ms   753664   4.1 kB F_FSYNC    data
slow-writer                    dd                 6.53ms   753664   4.1 kB F_WRITE    data
slow-writer                    dd                 6.02ms   880640   4.1 kB F_FSYNC    data
slow-writer                    dd                 6.10ms   880640   4.1 kB F_WRITE    data
slow-writer                    dd                 5.90ms   884736   4.1 kB F_FSYNC    data
slow-writer                    dd                 6.00ms   884736   4.1 kB F_WRITE    data
```

This is the one to start with. Pod, process, file and how long each write took, in a few seconds. Each 4 KiB write takes about 6ms.

Notice the pairs: an `F_FSYNC` and an `F_WRITE` at the same offset, a few microseconds apart. `dd` never calls `fsync()`. With `O_DSYNC` the kernel runs the file's fsync inside the write (`generic_write_sync`), and the gadget tracks the two calls separately, so you see both. It's one wait counted twice: the WRITE row already includes the FSYNC time. Don't add them up.

## 2. top_file: how much

```bash
kubectl gadget run top_file:v0.59.0 -n disk-lab --sort -wbytes \
  --fields k8s.podName,proc.comm,proc.pid,reads,rbytes,writes,wbytes,file
```

```
K8S.PODNAME                    COMM                          PID    READS     RBYTES   WRITES     WBYTES FILE
slow-writer                    dd                          42048        0        0 B      141     578 kB /tmp/data
slow-writer                    dd                          41996        0        0 B      500     2.0 MB /tmp/data
slow-writer                    dd                          41867        0        0 B      500     2.0 MB /tmp/data
```

Good for volume, not for latency. One thing to watch: every loop starts a new `dd`, so the same workload shows up as one row per PID (9 PIDs in 10 seconds here). Add them up per pod before you compare pods.

## 3. profile_blockio: is the disk slow

`profile_blockio` builds a histogram of block request latency, measured from when the request is sent to the device until it completes. It covers every disk on the node, not one pod, so take a baseline first. Run each for about 20 seconds and stop it with Ctrl-C:

```bash
kubectl gadget run profile_blockio:v0.59.0 --node ig-lab-control-plane
```

(`ig-lab-control-plane` is the node from the [setup](../../setup/kind.md). Use `kubectl get nodes` for yours.)

Baseline (my desktop is busy, so it's noisy):

```
     µs               : count
     8 -> 16          : 5759
    16 -> 32          : 17407
    32 -> 64          : 12907
    64 -> 128         : 55028
   128 -> 256         : 12969
   256 -> 512         : 1680
   512 -> 1024        : 532
  1024 -> 2048        : 51
  2048 -> 4096        : 5
  4096 -> 8192        : 1
```

With slow-writer running:

```
     µs               : count
     8 -> 16          : 597
    16 -> 32          : 11554
    32 -> 64          : 6147
    64 -> 128         : 4634
   128 -> 256         : 1455
   256 -> 512         : 660
   512 -> 1024        : 1886
  1024 -> 2048        : 14339
  2048 -> 4096        : 1263
  4096 -> 8192        : 109
  8192 -> 16384       : 1
```

The new peak is at 1 to 2ms, and almost nothing takes longer than 4ms. But `dd` waits about 6ms per write. The gap is the point: one `O_DSYNC` write on ext4 is several block requests in a row (the data, the journal commit, a cache flush), each waiting for the one before. Every one of them is short. Together, plus the time between them, they add up to 6ms.

So "the disk is slow" and "each sync write costs several trips to the disk" are different problems. The first needs a faster disk. The second needs fewer syncs (batching, group commit) or a disk with a fast flush.

## 4. top_blockio: which pod is using the disk (and why it may not tell you)

The obvious tool for "which pod is hammering the disk" is `top_blockio`. Filtered to our namespace:

```bash
kubectl gadget run top_blockio:v0.59.0 -n disk-lab \
  --fields k8s.podName,proc.comm,proc.pid,rw,major,minor,bytes,us,io
```

```
K8S.PODNAME                    COMM                          PID RW    MAJOR            MINOR            BYTES            US               IO
                                                               0 write 259              0                63041536         3847513          9596
                                                               0 read  259              0                57409536         813434           3243
```

No `slow-writer` row at all, and the rows that are there have no pod and PID 0. Two things cause this:

1. On this host the disk is encrypted with dm-crypt. The pod's writes reach the NVMe device from the kernel thread `dmcrypt_write`, not from `dd`. Run `ig` on the host without a filter and the writes show up under `dmcrypt_write/2`, never under the pod. Any tool that names the process that sent the block request will blame that thread.
2. The namespace filter only stops the gadget from recording who sent a request. The request itself is still counted, under an empty process. So the `-n disk-lab` output also holds host and other-pod I/O, lumped into PID 0. I'm raising this upstream.

On a plain disk without dm-crypt, `top_blockio` should name the pod for direct writes. If you see PID 0 and no pod, check `lsblk` for a `crypt` layer first.

## What to take from it

- Start with `trace_fsslower`. It names the pod and the file, and it's measured where the app feels it.
- Use `profile_blockio` with a baseline to decide whether the device is slow or each sync is several round trips.
- Treat `top_blockio` attribution with care on encrypted or layered disks.

## Clean up

```bash
kubectl delete namespace disk-lab
```

## Upstream

- inspektor-gadget#6115 (open): the trace_fsslower data source was named `malloc`. With the fix, the explicit filter flag is `--filter.fsslower`.
- The top_blockio filter counting dropped I/O as PID 0: not filed yet.
