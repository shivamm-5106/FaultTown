# 02 — Architecture

How FaultTown is built. This document has two layers:

- **Target architecture** — the full platform (K8s + topology-aware CNI + fault engine + telemetry/graph + dashboard + dataset). Directional; details change at gates.
- **v1 slice (locked)** — the Phase 4 foundation we build now: a pure Firecracker microVM topology, Go, no Kubernetes runtime.

The core invariant across both: **every link is its own interface and its own fault handle.**

---

## A. Target architecture

### A.1 Components

```
Topology spec (YAML / CRD)  -- declares nodes, links, dependencies
        |
        v
Controller / Orchestrator (Go)
  - reconciles desired topology -> actual runtime objects
  - owns experiment lifecycle (boot, warmup, inject, hold, revert, reset)
        |
        +--> Node runtime (microVM per node; runtime decided at Phase 5 gate)
        |      router/switch/host roles, FRR for routers
        |
        +--> Topology CNI / link fabric (Go)
        |      one virtual link per edge, attached as TAP/tap-backed iface
        |      every link independently controllable
        |
        +--> Fault-injection engine (Go)
        |      link / router / host / service faults
        |      apply + verify + revert + ground-truth log
        |
        +--> Telemetry & analysis
        |      per-node/link metrics, event stream
        |      layered dependency graph
        |      propagation: blast radius, propagation delay, recovery time
        |
        +--> Dataset generator
        |      automated randomized experiments -> labeled cases
        |
        +--> Dashboard (React)
               live topology, fault controls, failure spread, replay
```

### A.2 Node/runtime model (target)

- Each router/switch/host is a microVM (strong isolation, fast boot/reset).
- Candidate runtimes (Phase 5 gate): **Kata Containers** (mature K8s path, RuntimeClass+shimv2) vs **firecracker-containerd** (tc-redirect-tap, K8s support limited). Both are microVM paths (no shared kernel). Decision deferred to Phase 5 gate.
- Fallback path for platform bring-up is also deferred (to be decided when building our own CNI).

### A.3 Network model (target, the key design)

Standard Kubernetes CNI gives a flat pod network. FaultTown cannot use that.

**Decision:** FaultTown writes its **own CNI plugin in Go** for tap-based microVM topologies. Others are reference/validation only.

CNI behavior (our own):
- read topology spec (links/edges);
- for each edge create a dedicated point-to-point link;
- attach one endpoint interface per side (TAP/tap-backed path into microVM);
- return/record deterministic identities so faults can target `link -> exact host object`.

Result: `link l2` maps to a concrete bridge/TAP pair (or equivalent), so `delay/loss/cut/flap` hits only that link. This is the same invariant the v1 slice enforces locally.

**Reference/validation only (not dependencies, not final decisions):** meshnet-cni, KNE, Kata veth/tap + TC redirection, firecracker-containerd `tc-redirect-tap`. Study them to validate behavior and borrow proven mechanisms where they fit.

### A.4 Fault model (target)

| Layer | Examples | Ground truth |
|---|---|---|
| link | delay, loss, jitter, corrupt, reorder, rate, cut, flap | device, component(tap/link), type, params, window |
| router/control-plane | BGP reset, prefix withdraw, ASN mismatch, daemon crash | node, daemon/session, type |
| node/host | crash, reboot, CPU/mem/disk stress, freeze | node, resource, type |
| service (hybrid) | latency, error, kill, overload, socket faults | service, node, type |

Every fault: `precheck -> apply -> verify -> (observe) -> revert` and emits a ground-truth record. Unverified = failed experiment.

### A.5 Telemetry / graph / dataset (target)

- Metrics: interface counters, qdisc, BGP state/RIB, probe RTT/loss, node CPU/mem, service RED metrics (hybrid).
- Events: state transitions (link up/down, BGP FSM changes, fault apply/revert).
- Layered dependency graph generated from spec: `service -> host -> router/interface -> link -> router`.
- Propagation measures: blast radius, propagation delay, recovery time.
- Dataset: randomized experiments, each case = manifest + ground truth + metrics/logs/events (+ traces in hybrid).
- Baselines/eval: RCAEval-style baselines; hold out whole topologies; compare against real behavior where possible.

### A.6 Dashboard (target)

React UI: live topology graph, fault controls, failure spread animation, experiment timeline/replay. Consumes API/WebSocket from orchestrator. Data/engine first; dashboard is Phase 9.

---

## B. v1 slice (locked) — Phase 4 foundation

This is what we build and validate now. It is deliberately local (no Kubernetes runtime) but preserves the target invariants.

### B.0 Locked decisions

| Decision | Value |
|---|---|
| VMM | Firecracker |
| Guest OS | Alpine Linux |
| Kernel | Firecracker CI `vmlinux` (ELF, x86_64) |
| Language | Go (orchestrator, agent, tooling) |
| Privilege | run orchestrator interactively under `sudo` |
| Reset | Firecracker full snapshot + restore |
| Containers / K8s runtime | none in v1 |
| Scope | pure network: 3 routers + 3 hosts |

### B.1 Topology

```
h1 --- r1 --- r2 --- r3 --- h3
              |
              h2
```

Logical roles: routers run FRR (BGP); hosts generate/receive probes. 6 microVMs, 5 data links, 1 mgmt bridge.

### B.2 Topology spec (YAML)

```yaml
name: pure-3r3h
seed: 42
defaults:
  vcpu: 1
  mem_mb: 256
  kernel: lab/kernel/vmlinux
  base_image: lab/images/alpine-frr.ext4
  mgmt_subnet: 172.31.0.0/24
  mgmt_gateway: 172.31.0.1
nodes:
  r1: { role: router, asn: 65001, router_id: 10.0.0.1, loopback: 10.0.0.1/32, mgmt_ip: 172.31.0.11 }
  r2: { role: router, asn: 65002, router_id: 10.0.0.2, loopback: 10.0.0.2/32, mgmt_ip: 172.31.0.12 }
  r3: { role: router, asn: 65003, router_id: 10.0.0.3, loopback: 10.0.0.3/32, mgmt_ip: 172.31.0.13 }
  h1: { role: host, mgmt_ip: 172.31.0.21 }
  h2: { role: host, mgmt_ip: 172.31.0.22 }
  h3: { role: host, mgmt_ip: 172.31.0.23 }
links:
  - { id: l1, a: h1, b: r1, subnet: 10.0.10.0/30, a_ip: 10.0.10.2, b_ip: 10.0.10.1 }
  - { id: l2, a: r1, b: r2, subnet: 10.0.12.0/30, a_ip: 10.0.12.1, b_ip: 10.0.12.2 }
  - { id: l3, a: r2, b: r3, subnet: 10.0.23.0/30, a_ip: 10.0.23.1, b_ip: 10.0.23.2 }
  - { id: l4, a: r3, b: h3, subnet: 10.0.30.0/30, a_ip: 10.0.30.1, b_ip: 10.0.30.2 }
  - { id: l5, a: r2, b: h2, subnet: 10.0.20.0/30, a_ip: 10.0.20.1, b_ip: 10.0.20.2 }
hosts:
  h1: { default_via: 10.0.10.1 }
  h2: { default_via: 10.0.20.1 }
  h3: { default_via: 10.0.30.1 }
probes:
  ping:
    - { from: h1, to: 10.0.30.2, interval_ms: 1000 }
```

Rules (enforced by loader):
- `eth0` is always mgmt (first NIC added to VMM).
- data NICs `eth1..N` assigned in the order the node's links appear in `links`.
- MAC = `02:fc:00:00:<node_idx>:<if_idx>`. Guest CID unique per VM.
- Loader fails on: duplicate IDs, unknown node refs, overlapping subnets, invalid role/ASN/address.

### B.3 Address/AS plan

| Item | Value |
|---|---|
| Loopbacks | `10.0.0.1/32, .2/32, .3/32` |
| ASNs | r1=65001 r2=65002 r3=65003 |
| P2P links | `10.0.12.0/30`, `10.0.23.0/30` |
| Host links | `10.0.10.0/30`, `10.0.20.0/30`, `10.0.30.0/30` |
| Mgmt | `172.31.0.0/24`, gw `.1` |

### B.4 Node/image model

- Base image: `lab/images/alpine-frr.ext4` (built once, no Docker) containing `alpine-base`, `frr`, `frr-openrc`, `iproute2`, `iputils`, `iperf3`, `stress-ng`, `ca-certificates`, and the `lab-agent` binary.
- Per-node runtime copy: `lab/runtime/<lab>/<node>/rootfs.ext4` (config baked in). Copy-on-write optimization is a later improvement.
- Rendered into image: `/etc/frr/frr.conf` (routers), `/etc/lab/node.json`, `/etc/lab/net.sh` (hosts), `/etc/init.d/lab-*` services.
- Routers: zebra programs interface addresses from `frr.conf` (single source). Hosts: `net.sh` applies addresses/default route.

`r2` FRR sketch:

```
frr defaults traditional
hostname r2
service integrated-vtysh-config
!
interface eth1
 ip address 10.0.12.2/30
interface eth2
 ip address 10.0.23.1/30
interface eth3
 ip address 10.0.20.1/30
interface lo
 ip address 10.0.0.2/32
!
router bgp 65002
 bgp router-id 10.0.0.2
 no bgp ebgp-requires-policy
 neighbor 10.0.12.1 remote-as 65001
 neighbor 10.0.23.2 remote-as 65003
 address-family ipv4 unicast
  network 10.0.0.2/32
  network 10.0.12.0/30
  network 10.0.20.0/30
  network 10.0.23.0/30
 exit-address-family
```

### B.5 Firecracker (per node)

Rendered to API calls (not necessarily written as one file): boot-source (vmlinux, `console=ttyS0 reboot=k panic=1 pci=off root=/dev/vda rw`), root drive (rw), machine-config, network-interfaces (mgmt first, then data TAPs), vsock (unique CID, UDS path). **All devices before `InstanceStart`.** No hot-add.

### B.6 Link model (the invariant)

For link `l2 (r1 <-> r2)`:

```
guest r1 eth2 -- tap-r1-2 --+
                            +-- br-l2 (no IP, no STP) -- fault handle
guest r2 eth1 -- tap-r2-1 --+
```

- Exactly 2 ports, no IP on bridge, no routing on bridge.
- Naming: `br-<link>`, `tap-<node>-<ifidx>`, mgmt `tap-<node>-0`.

**Direction semantics (critical):**
- root qdisc on `tap-r1-2` shapes packets host sends into r1 => shapes direction `r2 -> r1`.
- to shape `r1 -> r2`, qdisc goes on `tap-r2-1`.
- symmetric => both TAPs.
- `ip link set <tap> down` => link down. Every fault record carries explicit `direction`.

### B.7 Control plane (vsock)

- Host connects to `lab/runtime/<lab>/<node>/vsock.sock` (Firecracker vsock UDS) with line-delimited JSON.
- Guest `lab-agent` (Go, static binary) listens on vsock port; allowlisted commands only.

Request: `{"id":7,"cmd":"exec","argv":["vtysh","-c","show bgp summary json"],"timeout_s":5}`
Response: `{"id":7,"ok":true,"rc":0,"stdout":"...","stderr":"","host_ts":"..."}`

Commands: `ping`, `exec` (allowlist: `vtysh`,`ip`,`ping`,`iperf3`,`tc`,`cat`,`stress-ng`), `write_file` (only `/etc/lab/`,`/etc/frr/`), `stress_start/stop`, `shutdown`. Agent enforces allowlist.

### B.8 Fault model

Ground-truth record (JSONL):

```json
{"fault_id":"f-0007","experiment":"exp-...","device":"r1","component":"tap-r1-1","link":"l2","type":"link_delay",
 "params":{"delay_ms":200,"jitter_ms":10,"direction":"r2->r1"},
 "t_start":"...","t_end":"...","applied":true,"verified":true,"verify_detail":"qdisc netem 200ms present"}
```

Catalog (v1):

| id | layer | apply | verify (must pass) |
|---|---|---|---|
| link_down | link | `ip link set <tap> down` | operstate down; probes fail |
| link_delay | link | `tc qdisc ... netem delay X` | `tc -s` shows qdisc |
| link_jitter | link | netem delay X Y | qdisc params |
| link_loss | link | netem loss P% | qdisc params/counters |
| link_corrupt | link | netem corrupt P% | qdisc params |
| link_reorder | link | netem reorder ... | qdisc params |
| link_bandwidth | link | tbf rate ... | qdisc params |
| iface_flap | link | loop down/up | transition count |
| bgp_reset | guest | `vtysh clear bgp *` | FSM leaves/returns Established |
| bgp_withdraw | guest | remove `network` | prefix absent in peer RIB |
| bgp_asn_mismatch | guest | wrong remote-as | session drops/mismatch |
| router_crash | vmm | kill Firecracker | process gone/unreachable |
| router_reboot | vmm | kill+cold boot | reboot in serial log |
| cpu_stress | guest | stress-ng cpu | load/CPU rises |
| mem_stress | guest | stress-ng vm | mem pressure rises |

Interface: `Precheck/Apply/Verify/Revert` (Go interface). `Apply` without passing `Verify` fails the run.

### B.9 Telemetry

JSONL, one record per line, host-timestamped:

```json
{"ts":"...","node":"r2","scope":"bgp","peer":"10.0.12.1","metric":"state","value":"Established"}
{"ts":"...","node":"h1","scope":"probe","target":"10.0.30.2","metric":"rtt_ms","value":0.41}
```

Sources/cadence (1s default): `iface` `/proc/net/dev`; `qdisc` `tc -s`; `bgp` `show bgp * json`; `rib` `show ip route json`; `probe` ping/iperf3; `sys` `/proc/stat,/proc/meminfo`; `events` orchestrator transitions.

Windows: `pre` (baseline, 30s), `fault`, `post` (recovery, 60s). Export only if `pre` has no gaps and is stable.

### B.10 Experiment lifecycle

`init -> planned -> built -> wired -> launched -> converged -> snapshotted -> baseline -> faulted -> observing -> reverted -> post -> restored -> exported` (failure -> `failed`, state kept).

Layout:
```
experiments/<id>/
  manifest.yaml
  topology.resolved.yaml
  ground_truth.jsonl
  metrics.jsonl
  events.jsonl
  summary.md
```

### B.11 Snapshot/reset

- Snapshot after convergence only. Full snapshot per node (mem + state).
- Keep bridges/TAPs alive across restore; VMM reopens same TAP names.
- After restore: reconverge + probe stability + fingerprint compare; mismatch aborts repetition.
- Verify vsock behavior across restore in Phase 1 (open item).

### B.12 Orchestrator (Go) layout

```
/home/shivam/FaultTown/
  docs/                      # 00-03
  lab/
    images/                  # build-alpine.sh, build-image.sh (no Docker)
    kernel/                  # vmlinux (Firecracker CI)
    topologies/pure-3r3h.yaml
    runtime/                 # generated, git-ignored
  cmd/
    lab/main.go              # CLI
    lab-agent/main.go        # guest agent
  internal/
    topology/                # load/validate/render/assign
    net/                     # bridges, TAPs, tc, teardown (root)
    vm/                      # Firecracker API, boot, snapshot/restore
    guest/                   # vsock client, exec/readiness
    fault/                   # catalog + apply/verify/revert
    telemetry/               # pollers, writers, gap detection
    experiment/              # state machine, windows, export
  configs/
    frr/frr.conf.tmpl
    guest/net.sh.tmpl
    guest/node.json.tmpl
  experiments/               # generated, git-ignored
  go.mod
```

CLI (v1): `lab build|up|status|snapshot|run|restore|export|down [--clean]`.

### B.13 Security/isolation

- MicroVM boundary = isolation between nodes (satisfies no shared kernel).
- Orchestrator runs as root (CAP_NET_ADMIN for bridges/TAPs/tc); prefix-scoped teardown (`br-l*`,`tap-*`).
- Agent allowlist, no shell interpolation, no host FS access beyond image.
- No secrets in specs. Jailer = hardening step later.

### B.14 Sharp edges (verify, don't assume)

1. x86_64 Firecracker needs ELF `vmlinux` (not bzImage).
2. Guest NIC order == device-add order; abort if mismatch.
3. `root=/dev/vda` matches root drive.
4. netem direction on TAPs (B.6); symmetric = both ends.
5. TAPs/bridges persist across snapshot restore.
6. vsock across snapshot restore (reconnect if needed).
7. Kernel has netns/netlink/virtio needed by FRR; confirm in Phase 1.
8. `stress-ng` present in image.
9. Stagger concurrent boots to reduce timing noise.

### B.15 Validation

| Check | Pass |
|---|---|
| fault verified | 100% verify() pass |
| observable effect | probe/metric delta above baseline noise |
| no false effect | off-path link fault leaves probe unchanged |
| baseline stability | gap-free; variance documented |
| reset determinism | post-restore fingerprint matches |
| BGP correctness | RIB matches plan |
| repeatability | N runs -> same affected set |

Cross-validate later (Phase 10): reproduce link-down/delay in real lab (e.g. EVE-NG) and compare effect shape/direction, not exact timings.

## C. Gates (recorded)

- **CNI (decided):** FaultTown will build its own Go CNI plugin for microVM topologies. meshnet-cni/KNE/Kata/fc-containerd/tc-redirect-tap are reference/validation only.
- **Phase 5 gate (open):** microVM runtime (Kata vs firecracker-containerd vs other) and K8s integration details. Do not assume.
- **Fallback (open):** decide when building our own CNI if microVM-on-K8s stalls.
