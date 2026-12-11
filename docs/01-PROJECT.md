# 01 — Project

**FaultTown** is a deterministic microVM network lab: build a real routed topology, break it on purpose, and record exactly what happened.

> One line: a real network, small enough to run on a laptop, that you can break and reset byte-for-byte.

---

## 1. The problem

- **Failures are hard to study.** Retry storms, overload and cascading outages are rare, unpredictable and hard to reproduce in production.
- **Kubernetes hides the network.** Standard CNI gives pods a flat address space. No routers, no per-link identity, no BGP — so network-level faults cannot be modeled.
- **Network emulators ignore applications and isolation.** They emulate routers/links but are not built to study how failures travel from network into services.
- **No labeled data for topology-level RCA.** Public RCA datasets are service-level and Kubernetes-flat; detection and root-cause models cannot be trained or fairly evaluated on topologies.

## 2. Proposed solution (target)

- **Topology as code:** a topology spec (YAML now; CRD later) declares nodes, links, dependencies.
- **MicroVM nodes:** each router/switch/host is a Firecracker microVM — strong isolation, fast boot/reset.
- **Custom CNI plugin (Go, our own):** instead of one flat network, create a separate virtual link per spec edge and attach it to the microVM through a TAP. Every link is its own interface, so any single link can be degraded, cut or flapped. Other projects are reference/validation only, not final decisions.
- **Fault-injection engine:** link faults (delay/loss/cut), router faults (BGP reset/withdraw/crash), host faults (CPU/memory/freeze), service faults — each logged with ground truth.
- **Telemetry and analysis:** metrics from every node/link, a layered dependency graph, propagation analysis (blast radius, propagation delay, recovery time).
- **Dashboard (React):** live topology, fault controls, failure spread, experiment replay.
- **Dataset generation:** automated randomized experiments produce labeled data for anomaly detection and RCA.

## 3. Where this sits

| | NetAI (monitoring) | FaultTown simulator idea | FaultTown (this project) |
|---|---|---|---|
| Direction | observe, then react | inject, then observe | inject, then observe |
| Environment | real devices (EVE-NG/Arista/BGP/gNMI) | abstract simulated services | real microVMs, real FRR (then K8s) |
| Layer | network | application/service | network (v1), service (hybrid) |
| Output | alerts, health score, RCA | simulated cascade | labeled telemetry + ground truth |
| Strength | grounded in reality | cheap, repeatable | real code paths, repeatable via snapshots |
| Weakness | cannot replay | unvalidated model = "pretty dashboard" | no hardware, small scale |

**NetAI** watches a real network and tells you when it breaks. **FaultTown** is the ground truth it lacks: real packets, real control plane, deliberately broken, recorded, resettable. Every fault is applied to real software (Linux kernel, FRR) and verified before it becomes data.

## 4. Current locked v1 slice (the thing we build now)

This is the **Phase 4 foundation** (see `03-ROADMAP.md`), implemented in **Go from day 1**:

- 3 routers + 3 hosts as **Firecracker microVMs** (Alpine + FRR), own kernels.
- Topology declared in one YAML; bridges + TAPs wired per link by a Go orchestrator run under `sudo`.
- Faults: link (delay/loss/cut/...) and node/router (BGP reset/withdraw/crash/stress) with `apply/verify/revert` and ground truth.
- Telemetry as JSONL, host-timestamped; 60 s gap-free baseline.
- Snapshot/restore for deterministic reset.
- No Docker, no Kubernetes in the v1 runtime. (K8s/CNI is the target; runtime decided at Phase 5 gate.)

## 5. Goals

- **G1. Topology as code.** One spec generates bridges/TAPs/MACs/addresses/FRR configs/graph — no drift.
- **G2. Real guest kernels.** Every node is a microVM. No shared host kernel. Hard requirement.
- **G3. Real control plane.** FRR (`zebra` + `bgpd`) with eBGP.
- **G4. Verified faults.** `apply` + `verify` + `revert`. Unverified fault = failed experiment.
- **G5. Labeled telemetry.** Machine-readable metrics + ground truth with stable schema.
- **G6. Deterministic reset.** Snapshot/restore to byte-identical starting state.
- **G7. Go.** Orchestrator, agent, tooling in Go.
- **G8. Path to K8s.** Design keeps the "one link = one interface = one fault handle" invariant so Phase 6 CNI can own the same model.

## 6. Non-goals (v1)

- Not hardware-fidelity (no ASIC/optics/line-rate/hardware faults).
- Not a production digital twin.
- Not a UI-first project (data first; dashboard is Phase 9).
- Not a simulator of retries/overload (that belongs to hybrid/Phase 8; simulating it in pure network = "pretty animation").
- Not Kubernetes in v1 runtime.

## 7. Core concepts

| Term | Meaning |
|---|---|
| Node | One microVM (`router` or `host`) |
| Link | One Linux bridge + 2 TAPs (one per endpoint) — the fault boundary |
| Topology | Graph of nodes/links, declared in YAML |
| Convergence | All BGP sessions `Established` and expected routes present |
| Fault | One deliberate change with params, start/end, device/component/type |
| Ground truth | `(device, component, root_cause)` + timestamps + verified |
| Snapshot | Firecracker full snapshot (memory + device state) |
| Experiment | topology + fault schedule + windows + seed |
| Blast radius | nodes/links/prefixes whose telemetry changed measurably |
| Recovery | time from fault end to baseline envelope |

## 8. Fidelity contract (be honest)

**Faithful (real):** guest kernel + network stack; FRR BGP FSM/timers/best-path; packet forwarding (MTU/ARP/TTL/frag); link delay/jitter/loss/corrupt/reorder/rate via `tc`; interface up/down, session reset, route withdraw, config mismatch; process crash and CPU/mem starvation in a real kernel.

**Not faithful:** ASIC/TCAM/buffers/line rate; optics/PSU/backplane; scale; timing jitter from host contention; application retries/timeouts/overload (v1).

Claim: **functionally real, physically synthetic.** Failure *shape* is real; exact seconds are not. This is the validation FaultTown needs, not the simulator.

## 9. Datasets: use, don't replay

Datasets are **recordings, not injectors**. You cannot "inject RCAEval" to cause a fault.

| Harvest | From | Use |
|---|---|---|
| Fault catalog + params | NIKA registry, RCAEval §3.2 | seed injector |
| Ground-truth schema | NIKA `(device,component,root_cause)` + verify | label format |
| Workload stimulus | traces/load scripts | traffic only (not ground truth) |
| Eval baselines | RCAEval 15 baselines | score detectors/RCA |
| Pretraining data | RE2/RE3 telemetry | train before own data exists |

Mapping (v1 pure network): `delay/loss` = direct. `cpu/mem` = partial (router != pod). `disk/socket/f1-f5` = hybrid/service only.

## 10. Success criteria (v1)

1. `lab up` brings 3 routers + 3 hosts from YAML; 4 BGP sessions `Established`; h1<->h3 reachable.
2. `lab snapshot` + `lab restore` returns identical converged state.
3. Every catalogued fault applies, verifies, reverts, and appears in telemetry.
4. 60 s baseline has no gaps.
5. Same experiment twice from restored snapshot = same affected set and comparable numbers.
6. Each experiment dir contains manifest, ground truth, metrics, summary.
7. No Docker required.

## 11. Risks / limits (honest)

- Existing pieces exist separately (meshnet/KNE/Kata/tc-redirect-tap) — used as **reference/validation only**, not dependencies or final decisions. FaultTown will write its **own CNI**; this is risky, so we borrow proven mechanisms where they fit and validate against them.
- K8s+Firecracker is hard (KVM/nested virt); firecracker-containerd K8s compatibility is limited; Kata is more mature but runtime is a Phase 5 gate.
- FRR on Linux != vendor hardware; fast-network effects not reproduced.
- Injected/synthetic faults => care with real-world generalization claims.
- 1 microVM per node = memory heavy, limits size.
- No validation yet of emulated propagation vs production behavior (must be done).

## 12. Expected contribution

An open, reproducible platform that turns invisible failure propagation across network and service layers into measurable experiments, plus a labeled dataset and a baseline evaluation of detection and root-cause methods on it.
