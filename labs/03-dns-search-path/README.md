# Lab 03: one curl, eight DNS queries

Someone asks why the cluster DNS (CoreDNS) is so busy when the apps only call a handful of external hosts. Or a pod is slow on its first request, and the time is in the DNS lookup. In both cases the answer is often the pod's DNS search path, and `trace_dns` shows it query by query.

Tested with: kind `kindest/node:v1.37.0`, kernel 7.0.0-44-generic, Inspektor Gadget v0.59.0. See [setup](../../setup/kind.md).

## Run it

A pod with the default Kubernetes DNS settings:

```bash
kubectl create namespace dns-lab
kubectl run dnsclient -n dns-lab --image=wbitt/network-multitool
kubectl wait -n dns-lab --for=condition=Ready pod/dnsclient
kubectl exec -n dns-lab dnsclient -- cat /etc/resolv.conf
```

```
search dns-lab.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

Terminal 1. The default columns cut `NAME` at 30 characters and `RCODE` at 8, which hides exactly the part we care about, so pick the fields and widen two of them:

```bash
kubectl gadget run trace_dns:v0.59.0 -n dns-lab \
  --fields proc.comm,qr,qtype,name,rcode,latency_ns \
  --annotate dns.name:columns.width=40,dns.rcode:columns.width=13
```

Terminal 2, one request to an external host:

```bash
kubectl exec -n dns-lab dnsclient -- curl -s -o /dev/null -w '%{http_code} dns=%{time_namelookup}s\n' https://ebpf.io
```

```
200 dns=0.148736s
```

Terminal 1:

```
COMM             QR QTYPE            NAME                                     RCODE                   LATENCY_NS
curl             Q  AAAA             ebpf.io.dns-lab.svc.cluster.local.                                      0ns
curl             Q  A                ebpf.io.dns-lab.svc.cluster.local.                                      0ns
curl             R  AAAA             ebpf.io.dns-lab.svc.cluster.local.       NameError                  32.48ms
curl             Q  AAAA             ebpf.io.svc.cluster.local.                                              0ns
curl             Q  A                ebpf.io.svc.cluster.local.                                              0ns
curl             R  A                ebpf.io.dns-lab.svc.cluster.local.       NameError                  32.05ms
curl             R  AAAA             ebpf.io.svc.cluster.local.               NameError                   2.21ms
curl             Q  AAAA             ebpf.io.cluster.local.                                                  0ns
curl             R  AAAA             ebpf.io.cluster.local.                   NameError                 398.43µs
curl             Q  AAAA             ebpf.io.                                                                0ns
curl             R  A                ebpf.io.svc.cluster.local.               NameError                   3.24ms
curl             Q  A                ebpf.io.cluster.local.                                                  0ns
curl             R  A                ebpf.io.cluster.local.                   NameError                 580.83µs
curl             Q  A                ebpf.io.                                                                0ns
curl             R  A                ebpf.io.                                 Success                    46.08ms
curl             R  AAAA             ebpf.io.                                 Success                   110.28ms
```

Eight queries for one name. `ebpf.io` has one dot, and `ndots:5` says "a name with fewer than 5 dots is not absolute, try the search list first". So the resolver tries `ebpf.io.dns-lab.svc.cluster.local.`, then `ebpf.io.svc.cluster.local.`, then `ebpf.io.cluster.local.`, A and AAAA each time, and gets six NameError answers before it asks for the real name. Only the last two answers are useful.

`LATENCY_NS` is 0 on the `Q` rows. It's only filled on responses (response time minus query time), so read it on the `R` rows.

## Two ways out

Write the name as absolute, with a trailing dot. The resolver skips the search list:

```bash
kubectl exec -n dns-lab dnsclient -- curl -s -o /dev/null -w '%{http_code}\n' https://ebpf.io./
```

```
COMM             QR QTYPE            NAME                                     RCODE                   LATENCY_NS
curl             Q  AAAA             ebpf.io.                                                                0ns
curl             Q  A                ebpf.io.                                                                0ns
curl             R  A                ebpf.io.                                 Success                    11.83ms
curl             R  AAAA             ebpf.io.                                 Success                    12.95ms
```

Or lower `ndots` for the pod ([dnsclient-ndots1.yaml](dnsclient-ndots1.yaml)):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dnsclient-ndots1
  namespace: dns-lab
spec:
  containers:
  - name: dnsclient
    image: wbitt/network-multitool
  dnsConfig:
    options:
    - name: ndots
      value: "1"
```

```bash
kubectl apply -f dnsclient-ndots1.yaml
kubectl exec -n dns-lab dnsclient-ndots1 -- curl -s -o /dev/null https://ebpf.io
```

Now `ebpf.io` goes out as-is, two queries. But look at what happens to an in-cluster name written as `service.namespace`, which also has one dot. Create a service to call:

```bash
kubectl create deployment nginx -n default --image=nginx
kubectl expose deployment nginx -n default --port 80
kubectl exec -n dns-lab dnsclient-ndots1 -- curl -s -o /dev/null http://nginx.default
```

```
K8S.PODNAME                    COMM             QR QTYPE            NAME                                     RCODE                   LATENCY_NS
dnsclient-ndots1               curl             Q  AAAA             nginx.default.                                                          0ns
dnsclient-ndots1               curl             Q  A                nginx.default.                                                          0ns
dnsclient-ndots1               curl             R  AAAA             nginx.default.                           NameError                  12.06ms
dnsclient-ndots1               curl             Q  AAAA             nginx.default.dns-lab.svc.cluster.local.                                0ns
dnsclient-ndots1               curl             R  AAAA             nginx.default.dns-lab.svc.cluster.local. NameError                 416.19µs
dnsclient-ndots1               curl             Q  AAAA             nginx.default.svc.cluster.local.                                        0ns
dnsclient-ndots1               curl             R  AAAA             nginx.default.svc.cluster.local.         Success                   932.62µs
dnsclient-ndots1               curl             Q  AAAA             nginx.default.cluster.local.                                            0ns
dnsclient-ndots1               curl             R  AAAA             nginx.default.cluster.local.             NameError                 430.71µs
dnsclient-ndots1               curl             R  A                nginx.default.                           NameError                  33.68ms
dnsclient-ndots1               curl             Q  A                nginx.default.dns-lab.svc.cluster.local.                                0ns
dnsclient-ndots1               curl             R  A                nginx.default.dns-lab.svc.cluster.local. NameError                 405.62µs
dnsclient-ndots1               curl             Q  A                nginx.default.svc.cluster.local.                                        0ns
dnsclient-ndots1               curl             R  A                nginx.default.svc.cluster.local.         Success                   468.78µs
```

`nginx.default.` is now tried first as an absolute name, goes to the upstream resolver and comes back NameError after 12 to 34ms, and only then does the search list find the service. So `ndots:1` moves the waste from external names to short internal ones. Pick based on what your app calls most, or use full names (`nginx.default.svc.cluster.local.`) for internal services.

## What it doesn't show you

A nameserver that never answers. Point `dig` at an address with nothing behind it:

```bash
kubectl exec -n dns-lab dnsclient -- dig +time=2 +tries=1 @10.96.0.99 ebpf.io
```

```
COMM             NAMESERVER       QR QTYPE            NAME                 RCODE                   LATENCY_NS
dig              10.96.0.99       Q  A                ebpf.io.                                            0ns
```

One `Q` row and nothing else. No timeout row, nothing marks it as failed, so you have to notice the missing `R` yourself. That's requested upstream in inspektor-gadget#4579.

## Clean up

```bash
kubectl delete namespace dns-lab
kubectl delete -n default deployment/nginx service/nginx
```

## Upstream

- inspektor-gadget#4579 (open): report queries that never get an answer.
- Not reported yet: the default `RCODE` column is 8 characters wide, so `NameError`, `ServerFailure` and `NotImplemented` always show cut off (`NameErr…`). The `--annotate` above works around it.
