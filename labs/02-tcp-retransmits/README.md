# Lab 02: TCP retransmits, and the ones that never left

Requests between two pods are sometimes slow, a few seconds instead of milliseconds. Retransmits are the usual suspect. `trace_tcpretrans` shows them per pod and per connection. On Linux 6.17+ it also counts retransmits that failed locally and never reached the network, and it can't tell you which ones those are.

Tested with: kind `kindest/node:v1.37.0`, kernel 7.0.0-44-generic, Inspektor Gadget v0.59.0. See [setup](../../setup/kind.md).

## Setup

```bash
kubectl create service nodeport nginx --tcp=80:80
kubectl create deployment nginx --image=nginx
kubectl run shell --privileged --image ubuntu -- sleep infinity
kubectl exec shell -- bash -c 'apt-get update && apt-get install -y iproute2 curl iptables'
```

## Packet loss

Terminal 1:

```bash
kubectl gadget run trace_tcpretrans:v0.59.0
```

Terminal 2, drop 25% of what leaves the shell pod and make a few requests:

```bash
kubectl exec shell -- tc qdisc add dev eth0 root netem drop 25%
kubectl exec shell -- curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" nginx
```

Five runs took 5.03s, 2.04s, 15.02s, 0.21s and 5.22s, all 200. The 15.02s one is four lost SYNs in a row: the kernel waits 1s, 2s, 4s, then 8s before retrying.

```
K8S.PODNAME  COMM   SRC                     DST                    STATE  TCPFLAGS  REASON  TYPE
shell        curl   p/default/shell:46232   s/default/nginx:80     2      SYN       0       RETRANS
shell        curl   p/default/shell:46232   s/default/nginx:80     4      FIN|ACK   0       RETRANS
nginx-...    nginx  p/default/nginx-...:80  p/default/shell:46226  9                0       LOSS
```

(Node, container, PID and TID columns trimmed.)

Reading it:

- You see both sides. The nginx row is nginx retransmitting to the shell pod.
- STATE is the kernel's raw TCP state: 1 ESTABLISHED, 2 SYN_SENT, 4 FIN_WAIT1, 9 LAST_ACK. A SYN retransmit (state 2) means the connection never got set up. That's a different problem from a retransmit in the middle of a transfer (state 1).
- TYPE LOSS comes from the tail loss probe: the kernel resends the last segment early because it suspects it was lost.
- REASON is always 0. Nothing in the gadget sets it (inspektor-gadget#6056).
- Without `-n`, the node's own traffic shows up too, with empty pod fields and PID 0. `-n default` doesn't fully hide it either: events whose socket the gadget can't map to a pod are not filtered.

## Retransmits that never left the pod

Since Linux 6.17 (commit ad892e912b84), the `tcp_retransmit_skb` tracepoint also fires when a retransmit fails before it reaches the wire, and has a new `err` field to say so. Check your kernel:

```bash
sudo cat /sys/kernel/tracing/events/tcp/tcp_retransmit_skb/format | grep err
```

```
	field:int err;	offset:76;	size:4;	signed:1;
```

netem won't show this, it drops after the send succeeded. With 25% loss I got 120 tracepoint hits, all `err=0`. To make the retransmit itself fail, get the data in flight first, then block the pod's own output:

```bash
kubectl exec shell -- bash -c '
exec 3<>/dev/tcp/nginx/80
tc qdisc add dev eth0 root netem loss 100%     # request goes out and is lost
printf "GET / HTTP/1.0\r\n\r\n" >&3
sleep 1
iptables -A OUTPUT -p tcp --dport 80 -j DROP   # now retransmits fail locally
sleep 20
iptables -D OUTPUT -p tcp --dport 80 -j DROP
tc qdisc del dev eth0 root
timeout 15 head -1 <&3'
```

```
HTTP/1.1 200 OK
```

If you add the iptables rule before sending, there are no retransmits at all. A send that fails the first time stays in the write queue and never becomes a retransmit.

The tracepoint, read straight from tracefs for that connection:

```
12875.285127: sport=56952 dport=80 state=TCP_ESTABLISHED err=0
12875.692138: sport=56952 dport=80 state=TCP_ESTABLISHED err=0
12876.557130: sport=56952 dport=80 state=TCP_ESTABLISHED err=-1
12878.220139: sport=56952 dport=80 state=TCP_ESTABLISHED err=-1
12881.484222: sport=56952 dport=80 state=TCP_ESTABLISHED err=-1
12888.141076: sport=56952 dport=80 state=TCP_ESTABLISHED err=-1
12901.452071: sport=56952 dport=80 state=TCP_ESTABLISHED err=0
```

Four failed with -1 (EPERM from the netfilter drop). The gadget shows all seven as `RETRANS`, `REASON 0`.

Why it matters: an iptables rule, a NetworkPolicy, or a full device queue can now look like network loss in a retransmit dashboard built on this tracepoint. Until the gadget reads `err`, check it yourself:

```bash
echo 1 | sudo tee /sys/kernel/tracing/events/tcp/tcp_retransmit_skb/enable
sudo grep tcp_retransmit_skb /sys/kernel/tracing/trace | grep -v 'err=0'
echo 0 | sudo tee /sys/kernel/tracing/events/tcp/tcp_retransmit_skb/enable
```

## Upstream

- inspektor-gadget#6055: show STATE as a name
- inspektor-gadget#6056: failed retransmits reported as RETRANS on 6.17+, with this repro
