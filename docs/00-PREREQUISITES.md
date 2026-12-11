# 00 — Prerequisites

What to learn to build **FaultTown**, in order, with the minimum depth that is enough.
This is a learning path, not a reference manual.

**Legend:** `NOW` = needed for the current locked v1 slice (Phase 4 foundation). `LATER` = needed for the target platform phases. `OPTIONAL` = useful, nothing depends on it.

For each topic: why it matters here, your bar, what to try, where to read.

---

## 0. Mental model

```
+-----------+     +-----------+     +-----------+
|  guest r1 |     |  guest r2 |     |  guest r3 |   <- microVMs (own kernel)
|  Alpine   |     |  Alpine   |     |  Alpine   |
|  + FRR    |     |  + FRR    |     |  + FRR    |
+-----+-----+     +-----+-----+     +-----+-----+
      | virtio-net      |                 |
   +--+--+          +---+---+          +--+--+
   | TAP |          |  TAP  |          | TAP |     <- host devices
   +--+--+          +---+---+          +--+--+
      |                 |                 |
   +--+-----------------+-----------------+--+
   |        Linux bridge(s) on the HOST      |     <- one bridge = one link
   +-----------------------------------------+
```

Guest = real kernel. Link = bridge + 2 TAPs. VMM = Firecracker. Control = vsock. Fault = `tc` / process kill on host or in guest. If you can place every component on host vs guest, you have 80% of the model.

---

## 1. Linux networking fundamentals (`NOW`, Phase 0)

**Why.** Every link is a bridge + 2 TAPs. Every fault touches an interface or qdisc.
**Bar.** Explain veth vs TAP and why a microVM guest cannot see a host-only veth; explain bridge L2 forwarding; trace a packet guest A -> TAP -> bridge -> TAP -> guest B; know where the routing table lives in a router guest vs the host.
**Try.**

```bash
ip -br link; ip -br addr; ip route; ip neigh
sudo ip link add br-test type bridge && sudo ip link set br-test up
sudo ip tuntap add tap-a mode tap; sudo ip tuntap add tap-b mode tap
sudo ip link set tap-a master br-test; sudo ip link set tap-b master br-test
sudo ip link set tap-a up; sudo ip link set tap-b up
ip -br link show master br-test
# compare with a veth+netns
sudo ip netns add n1; sudo ip link add v0 type veth peer name v1
sudo ip link set v1 netns n1; sudo ip netns exec n1 ip -br link
sudo ip netns del n1; sudo ip link del br-test
```
**Read.** `man ip-link`, `ip-route`, `ip-neighbour`, `bridge`.

## 2. `tc`, qdiscs, netem (`NOW`, Phase 0/3)

**Why.** Most network faults are `tc` operations. Direction is the #1 bug.
**Bar.** Root qdisc shapes egress. On a TAP, egress = host sends into guest = guest *receives* that direction. Symmetric delay = both TAPs. Ingress shaping needs `ifb`. Read `tc -s`.
**Try.**

```bash
sudo tc qdisc add dev tap-a root netem delay 100ms 10ms distribution normal loss 1%
sudo tc -s qdisc show dev tap-a
sudo tc qdisc change dev tap-a root netem delay 200ms
sudo tc qdisc del dev tap-a root
# rate limit
sudo tc qdisc add dev tap-a root tbf rate 10mbit burst 32kbit latency 400ms
```
Ingress (shape packets leaving guest): redirect ingress to `ifb0`, attach netem to `ifb0`.
**Read.** `man tc`, `tc-netem`, `tc-tbf`, `tc-htb`, LARTC.

## 3. Virtualization, KVM, virtio (`NOW`, Phase 0/4)

**Why.** You debug boot and device issues.
**Bar.** Guest vs host, vCPU/RAM, KVM. virtio-net/blk/vsock/balloon. Boot = kernel + cmdline + rootfs + PID 1. NIC order follows device-add order (the project depends on this). Know which kernel features FRR needs (netns, netlink).
**Try.** Boot a VM, `dmesg | grep -i virtio`, map each device to config. Confirm `eth0` is the mgmt NIC you added first.
**Read.** Firecracker design docs, kernel virtio/KVM docs.

## 4. Firecracker (`NOW`, Phase 4)

**Why.** VMM for every node.
**Bar.** Write a config from memory: `machine-config`, `boot-source` (kernel + boot_args), `drives` (root, rw), `network-interfaces` (host TAP, guest MAC), `vsock` (guest CID, UDS). API over Unix socket; devices declared before `InstanceStart`. Serial console = `ttyS0`. Snapshot create/load. Jailer purpose.
**Critical.** x86_64 Firecracker needs an uncompressed ELF `vmlinux`, not `bzImage`. We use the Firecracker CI `vmlinux`.
**Try.** Boot one microVM; get a shell on serial; create snapshot, kill, restore, confirm state; restore with TAPs still present.
**Read.** https://firecracker-microvm.github.io/ (getting started, API, snapshotting, jailer).

## 5. Routing and FRR (`NOW`, Phase 1/4)

**Why.** Real routing stack inside router guests.
**Bar.** `zebra` + `bgpd` (+ `mgmtd` in FRR 9/10). `vtysh -c` for non-interactive. Integrated config (`frr.conf`, `service integrated-vtysh-config`). zebra can set interface addresses. JSON output: `show bgp summary json`, `show bgp neighbors json`, `show ip route json`. FRR 8+: `no bgp ebgp-requires-policy` unless policies attached.
**Try.** 2 VMs, /30, AS 65001/65002, `network` statements, ping far loopback; `clear bgp *` and watch FSM.
**Read.** https://docs.frrouting.org/ (Basic Setup, BGP).

## 6. BGP fundamentals (`NOW`, Phase 1/4)

**Why.** The pure-lab control plane is eBGP; faults are meaningless without the FSM.
**Bar.** AS, eBGP/iBGP. FSM: Idle -> Connect -> Active -> OpenSent -> OpenConfirm -> Established. Hold/keepalive/connect-retry. `network` vs redistribution. Next-hop on eBGP. Best-path basics. Loopback peering concept.
**Try.** Draw 3-router topology; for each session write local AS/IP, remote AS/IP; predict route loss when r1-r2 link dies, then test.
**Read.** FRR BGP docs, RFC 4271 (FSM), RIPE/APNIC BGP tutorial.

## 7. Alpine Linux and rootfs (no Docker) (`NOW`, Phase 4)

**Why.** Every guest runs Alpine; we build images with `apk` + `mkfs.ext4`.
**Bar.** `apk --root --initdb --arch`, repos `main`+`community`. openrc (`rc-update`, `rc-service`, `/etc/init.d`). `/etc/local.d/` or a custom init script for first boot. `mkfs.ext4 -d <dir> -F <img> <size>`. FRR package in `community` (`frr`, `frr-openrc`).
**Try.**

```bash
sudo apk --root /tmp/alpine-root --initdb --arch x86_64 \
  -X https://dl-cdn.alpinelinux.org/alpine/v3.23/main \
  -X https://dl-cdn.alpinelinux.org/alpine/v3.23/community \
  add alpine-base frr frr-openrc iproute2 bash iputils iperf3 stress-ng
sudo mkfs.ext4 -d /tmp/alpine-root -F rootfs.ext4 256M
```
**Read.** https://wiki.alpinelinux.org/, `man apk`, `man mkfs.ext4`, Alpine OpenRC page.

## 8. Go (`NOW`, day 1)

**Why.** Orchestrator, agent, tooling, and later the K8s controller/CNI are Go.
**Bar.** Modules (`go mod`), packages, error handling, context. `os/exec` for `ip/tc/mkfs` (no shell interpolation). Unix sockets (`net.UnixConn`), line-delimited JSON. Concurrency (`goroutines`, channels, `errgroup`) for supervising VMs/sockets. `encoding/json`, `os`, `path/filepath`, `log/slog`, `flag`/`cobra`. Writing a small HTTP/Unix-socket client. Testing (`go test`).
**Try.** Write a 40-line program that connects to a Unix socket, sends a JSON line, reads a JSON line. That is the control plane.
**Read.** Go tour, Effective Go, `net`, `os/exec`, `context` stdlib docs.

## 9. Telemetry and time series (`NOW`, Phase 3/8)

**Why.** Output is labeled data; bad telemetry makes it a demo.
**Bar.** Counter/gauge/histogram. Pull vs push, cadence. Clock discipline (host timestamps). Record before/during/after + ground-truth window.
**Try.** 60 s baseline: `/proc/net/dev`, `tc -s qdisc`, ping RTT, BGP state — no gaps.
**Read.** Prometheus data model, `man proc`.

## 10. Failure concepts (`NOW`, informs design)

**Why.** Explains why the lab matters and what the hybrid phase adds.
**Bar.** Explain with a network and a service example: retry, timeout, backoff+jitter, cascading failure/retry amplification, blast radius, dependency graph, graceful degradation, MTTR/SLO.
**Key.** Network layer = direct observation (drops, resets). Service layer = indirect (latency, retries, queues). Pure lab gives first; hybrid gives second.
**Read.** Google SRE book (overload/cascading failures).

## 11. Fault catalogs and datasets (`NOW`, design)

**Why.** "Why not just use RCAEval?" needs a precise answer.
**Bar.** Distinguish: fault catalog (portable) vs injector (environment-specific action) vs dataset (recordings — **not injectable**). Reuse taxonomy/labels/eval; generate your own telemetry.
**Takeaways.**
- **NIKA**: fault registry with stable ids + `verify`, ground-truth tuple `(device, component, root_cause)`, failure domains. (Paper: 54 issues/640 incidents; NIKA 0.2: 75 types/1098 tasks — cite version used.) Container-based; reuse schema, not runtime.
- **RCAEval**: 735 cases (RE1/RE2/RE3) over Online Boutique/Sock Shop/Train Ticket. Faults: `cpu,mem,disk,delay,loss,socket,f1-f5`. Only `delay`/`loss` map cleanly to a network-only lab; rest are service-layer (hybrid).
**Read.** NIKA paper + failures reference; RCAEval WWW'25 §3.2.

## 12. Kubernetes and the CNI/CRI model (`LATER`, Phase 5-6)

**Why.** Target platform runs topologies on Kubernetes; the core contribution is a topology-aware CNI.
**Bar.** Pod lifecycle; kubelet -> CRI -> containerd; CNI ADD/DEL/CHECK and what `CNI_RESULT` contains; RuntimeClass; how a pod gets interfaces; what "flat pod network" means and why it blocks topology modeling.
**Try.** Read a minimal CNI plugin; trace `kubectl apply` to an interface appearing.
**Read.** CNI spec, Kubernetes networking docs, containerd docs.

## 13. MicroVM runtimes in Kubernetes (`LATER`, Phase 5 gate)

**Why.** Phase 5 decides the runtime.
**Bar.** Understand the two paths: Kata Containers (RuntimeClass, shimv2, QEMU/CLH/FC backends; mature K8s path) vs firecracker-containerd (tc-redirect-tap, K8s support roadmap). Know how Kata connects veth/tap with TC redirection. Know KVM/nested-virt requirements.
**Read.** Kata architecture docs; firecracker-containerd docs; `tc-redirect-tap` CNI; meshnet-cni source.

## 14. Custom CNI / topology controller in Go (`LATER`, Phase 6)

**Why.** The riskiest and most differentiating part.
**Bar.** Write a CNI plugin that creates a veth/tap pair and returns an IP. Understand meshnet-cni's model (point-to-point link per edge, topology spec). Controller-runtime / reconciler pattern; CRD design. Idempotent ADD/DEL.
**Try.** A toy CNI that wires two pods by a dedicated bridge.
**Read.** CNI spec + plugins source, meshnet-cni, KNE, controller-runtime book.

## 15. Graphs, propagation, RCA (`LATER`, Phase 8/10)

**Why.** Turns telemetry into claims.
**Bar.** Dependency graph (service + network + host layers). Blast radius, propagation delay, recovery time. Basic anomaly detection (z-score, threshold) and RCA baselines. Evaluation: hold out whole topologies.
**Read.** RCAEval code/baselines, NetAI RCA heuristics, graph basics.

## 16. React / dashboard (`LATER`, Phase 9)

**Why.** Live topology and replay.
**Bar.** React state model, WebSocket/SSE for live updates, graph rendering (e.g. Cytoscape/D3/React Flow — pick later), experiment timeline.
**Read.** React docs; one graph-viz library.

---

## Two-week "NOW" schedule (v1 foundation)

| Day | Focus | Deliverable |
|---|---|---|
| 1 | Linux net (§1) + tc/netem (§2) | bridge+2 TAPs, netem applied |
| 2 | virtio/KVM (§3) + Firecracker (§4) | one microVM booted, serial shell |
| 3 | Firecracker API + snapshot (§4) | snapshot create/restore works |
| 4 | Alpine rootfs (§7) | Alpine+FRR image boots (no Docker) |
| 5 | FRR (§5) + BGP (§6) | 2-router eBGP Established |
| 6 | Go control plane (§8) | Unix-socket JSON line client |
| 7 | buffer / review | open-questions list |
| 8 | topology model in Go | YAML -> plan -> rendered configs |
| 9 | 3 routers full topology | h1<->h3 reachable, 4 sessions up |
| 10 | telemetry (§9) | 60 s gap-free baseline |
| 11 | fault concepts/catalog (§10,11) | fault table + verify rules |
| 12 | one fault end-to-end | labeled experiment |
| 13 | snapshot reset | same result twice |
| 14 | harden | preflight checks, docs of sharp edges |

## Readiness checklist (v1)

- [ ] Explain TAP+bridge vs veth and why guests can't see host-only veths.
- [ ] Add/change/remove netem and state the shaped direction.
- [ ] Write a Firecracker config (2 NICs + vsock) and boot it.
- [ ] Create/restore snapshot; list host resources that must persist.
- [ ] Build Alpine rootfs with `apk --root` and `mkfs.ext4 -d` (no Docker).
- [ ] Bring up 2-router eBGP and read state as JSON.
- [ ] Name BGP FSM states in order.
- [ ] Write a Go Unix-socket JSON RPC client/server.
- [ ] Describe a fault record and a metric record for this project.
- [ ] State difference: fault catalog vs injector vs dataset.
