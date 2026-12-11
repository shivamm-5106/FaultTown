# 03 — Roadmap

Bottom-up. Each layer stands on the one below it. Nothing is built before you understand what it stands on.
**Status:** directional, not final — changes with needs. Effort: S/M/L (rough).

> Current locked slice = **Phase 4 foundation** (pure Firecracker microVM, Go, no K8s runtime). Phases 0-3 are learning/prep; 5-10 are the target platform.

---

## Part 1 — Understand how a topology works

### Phase 0: Linux networking basics (S)  [`NOW`]
- **Learn:** namespaces, veth pairs, bridges, TAP devices, IP/subnets, `ip route`, ARP, `tc netem`, iptables.
- **Build:** two namespaces connected by a veth pair that can ping each other.
- **Done when:** you can explain what happens to a packet from `ping` to the wire.

### Phase 1: Routing and protocols (M)  [`NOW`]
- **Learn:** static routes, OSPF, BGP (AS, sessions, advertisement, withdrawal), FRR.
- **Build (by hand, no emulator):** 3 routers as namespaces with forwarding on, FRR running BGP between them.
- **Done when:** you can cut a link and watch routes reconverge, and explain why.

## Part 2 — Build a topology the easy way, then break it

### Phase 2: Emulated pure topology (M)  [`OPTIONAL / LEARNING-ONLY`]
- **Learn:** containerlab or Kathará, topology files.
- **Build:** 3 routers + 3 hosts from one file, with `iperf3` traffic.
- **Done when:** whole lab rebuilds from one command.
- **Note:** optional. Nothing depends on it. Kept only as a learning step; v1 does not use Docker/containerlab.

### Phase 3: Faults and telemetry by hand (M)  [`NOW`]
- **Learn:** netem delay/loss, interface down, BGP reset, Prometheus metrics model, ground-truth log format.
- **Build:** script that injects one fault, records metrics, reverts.
- **Done when:** you can predict a fault's effect on a path before running it, and explain any surprise. First real propagation insight.

## Part 3 — Replace easy tools with your own

### Phase 4: MicroVM fundamentals (M)  [`NOW` — v1 locked slice]
- **Learn:** Firecracker (kernel/rootfs/config/tap), KVM, vsock, snapshot/restore.
- **Build (Go):** 2 microVMs linked by TAP+bridge running FRR and peering over BGP; then grow to 3 routers + 3 hosts from YAML. Orchestrator + agent in Go.
- **Done when:** pure-3r3h lab works on microVMs; measured boot time and memory vs containers; snapshot/restore gives identical reconvergence.

### Phase 5: Kubernetes, CNI and runtimes (L)  [`LATER` — gate]
- **Learn:** how kubelet calls CNI (ADD/DEL), containerd, RuntimeClass, how Kata and firecracker-containerd bridge CNI to a TAP.
- **Study:** meshnet-cni and tc-redirect-tap source.
- **Build:** one pod running as a microVM on a single-node cluster.
- **Done when:** you can explain every step from `kubectl apply` to a VM getting an interface.
- **Gate (decide here):** microVM runtime (Kata vs firecracker-containerd vs other); K8s integration scope. Do not assume.
- **Fallback:** to be decided when we create our own CNI for Kubernetes (not pre-committed).

## Part 4 — Build your own platform

### Phase 6: Topology controller and CNI plugin in Go (L)  [`LATER`]
- **Build:** topology CRD, controller that reconciles it, and **our own CNI plugin** (Go) creating one TAP per link for microVM nodes. meshnet-cni/KNE/Kata/fc-containerd/tc-redirect-tap are reference/validation only, not dependencies.
- **Grow:** 2 nodes/1 link -> 3 routers -> full lab.
- **Done when:** Phase 2/4 topology deploys from your own spec and passes the same tests.
- **Risk:** riskiest part; borrow proven mechanisms where they fit and validate against reference implementations, but the final CNI is ours.

### Phase 7: Fault engine and experiment runner (M)  [`LATER`]
- **Build:** fault catalog, experiment runner (boot, warm up, inject, hold, revert, reset), automatic ground-truth labels.
- **Done when:** hundreds of randomized experiments run unattended.

## Part 5 — Everything that depends on the platform

### Phase 8: Telemetry, dependency graph and applications (L)  [`LATER`]
- **Build:** metrics from every node/link; layered graph generated from spec; propagation measures (blast radius, delay, recovery). Add a small microservice app for hybrid version.
- **Done when:** a fault produces a measured propagation record tied to graph nodes.

### Phase 9: React dashboard (M)  [`LATER`]
- **Build:** live topology, fault controls, failure spreading visually, experiment replay.
- **Done when:** an operator can trigger a fault and watch/rewind its effect.

### Phase 10: Dataset and models (L)  [`LATER`]
- **Build:** labeled dataset; baselines from RCAEval toolkit; graph model for root cause and blast radius.
- **Evaluate:** hold out whole topologies; compare emulated propagation against real behavior where possible.

---

## Gates / decisions (open)

| Gate | When | Question | Default now |
|---|---|---|---|
| Runtime | Phase 5 | Kata vs firecracker-containerd vs other | decide at gate |
| CNI | Phase 6 | — | **decided: our own Go CNI** (others reference/validation only) |
| Fallback if microVM-on-K8s stalls | Phase 5 | alternative path | decide when building our CNI |
| Phase 2 | any time | do containerlab/Kathará learning lab? | optional, nothing depends |

## Dependency view

`P0 -> P1 -> (P2 optional) -> P3 -> P4(v1) -> P5(gate) -> P6 -> P7 -> P8 -> P9 -> P10`

P8/P9/P10 depend on a working platform (P6+P7) but P9 (dashboard) can prototype on v1 telemetry earlier.
