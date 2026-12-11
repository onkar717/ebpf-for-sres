# eBPF for SREs

Hands-on labs for people who run Kubernetes in production and want to use eBPF tools to debug it. Each lab starts from a problem you'd actually get paged for, reproduces it on a local kind cluster, and shows what the eBPF tool tells you, including the parts where the output is confusing or wrong.

Everything here was run on real hardware. The output in each lab is copied from those runs, with the kernel and tool versions next to it.

## Labs

| Lab | Problem | Tool |
|---|---|---|
| [01-oom-kills](labs/01-oom-kills/) | A container gets OOM killed. What does PAGES mean, and why is it 4GiB for a 128Mi pod? | Inspektor Gadget `trace_oomkill` |
| [02-tcp-retransmits](labs/02-tcp-retransmits/) | Requests are slow and you suspect packet loss. On Linux 6.17+ some "retransmits" never left the pod. | Inspektor Gadget `trace_tcpretrans` |

## Setup

[setup/kind.md](setup/kind.md) covers the kind cluster, Inspektor Gadget, and the problems I hit on a slow network.

What I used:

- Ubuntu, kernel 7.0.0-44-generic, 8 CPUs, 7GB RAM
- kind v0.33.0 with `kindest/node:v1.37.0`, cgroup v2
- Inspektor Gadget v0.59.0

## Upstream

Things found while writing these labs:

- inspektor-gadget#6054: trace_oomkill docs, explain PAGES and refresh output
- inspektor-gadget#6055: trace_tcpretrans, show STATE as a name
- inspektor-gadget#6056: trace_tcpretrans reports failed retransmits as RETRANS on 6.17+
- inspektor-gadget#6037: confirmation that new containers are missed on Ubuntu 7.0 kernels (kernel regression, fixed in main by #6038)
