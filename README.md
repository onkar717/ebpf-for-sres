# eBPF for SREs

Hands-on labs for people who run Kubernetes in production and want to use eBPF tools to debug it. Each lab starts from a problem you'd actually get paged for, reproduces it on a local kind cluster, and shows what the eBPF tool tells you, including the parts where the output is confusing or wrong.

Everything here was run on real hardware. The output in each lab is copied from those runs, with the kernel and tool versions next to it.

## Labs

| Lab | Problem | Tool |
|---|---|---|
| [01-oom-kills](labs/01-oom-kills/) | A container gets OOM killed. What does PAGES mean, and why is it 4GiB for a 128Mi pod? | Inspektor Gadget `trace_oomkill` |
| [03-dns-search-path](labs/03-dns-search-path/) | One curl to an external host sends eight DNS queries. Why, and what ndots changes. | Inspektor Gadget `trace_dns` |
| [04-slow-disk-writes](labs/04-slow-disk-writes/) | A pod's writes are slow. Which pod, is the disk slow, and why top_blockio blames PID 0. | Inspektor Gadget `trace_fsslower`, `top_file`, `profile_blockio`, `top_blockio` |

## Setup

[setup/kind.md](setup/kind.md) covers the kind cluster, Inspektor Gadget, and the problems I hit on a slow network.

What I used:

- Ubuntu, kernel 7.0.0-44-generic, 8 CPUs, 7GB RAM
- kind v0.33.0 with `kindest/node:v1.37.0`, cgroup v2
- Inspektor Gadget v0.59.0

## Upstream

Things found while writing these labs:

- inspektor-gadget#6054 (merged): trace_oomkill docs, explain PAGES and refresh output
- inspektor-gadget#6115 (open): rename the trace_fsslower data source from `malloc` to `fsslower`, fill in the profile_blockio description
- cilium/tetragon#6254 (merged): enforcement guide fixes for multi-node clusters
- inspektor-gadget#6037: confirmation that new containers are missed on Ubuntu 7.0 kernels (kernel regression, fixed in main by #6038)

## License

Text and docs: [CC-BY-4.0](LICENSE). Scripts and code: [Apache-2.0](LICENSES/Apache-2.0.txt).
