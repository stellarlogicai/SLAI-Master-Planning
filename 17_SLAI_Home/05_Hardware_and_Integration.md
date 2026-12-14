# HomeBase hardware and device integration strategy

Document Status: Complete (concept capture; proposed details require founder review)
Implementation Status: Planned / Parked
Last Updated: 2026-12-13
Implementation Repo: N/A
Related Commits: This planning addition; no implementation commits
Validation: Planning review only; no hardware, integrations, safety, performance or commercial claims validated
Remaining Follow-Ups: See [activation gates and open decisions](07_Roadmap_and_Validation.md).

## Build software first, integrate hardware

Dedicated local computing appliance (working name SLAI HomeBase; distinct from Eufy's HomeBase product) manages integrations, local models, recordings, history, dashboards and health. Earlier concept considered desktop-class CPUs, PCIe GPU/accelerator and dedicated display output. Compact AI PCs such as AMD Ryzen AI Halo are potential future reference platforms, not selected or purchased. Assess CPU, GPU, NPU, unified memory, memory bandwidth, decoding, drivers, supported model runtimes, idle power, thermals and cost. AMD developer/partner relationship is an opportunity to investigate, not an established agreement.

| Resource | Candidate workload |
|---|---|
| CPU | Core services, database, adapters, deterministic logic, event processing |
| NPU | Efficient small compatible models, object/audio classification and continuous inference |
| GPU | Video decoding/analysis, larger vision/language inference, parallel compute |
| Dedicated storage | Recording retention, telemetry, configurations and backup |
| Network | Segmented switches/access points, local access and authorized remote gateway |
| UPS | Short-term support, safe shutdown/recovery of critical local computing |

Allocation depends on measured capability, not marketing TOPS alone. Evaluate optional accelerators and low-power alternatives. Separate footage storage from core data; plan redundancy, encryption, capacity and disk-full policy. Local LAN dashboards can serve dedicated security monitor, TVs and other authorized displays without direct video cabling to every screen.

## Compatibility and initial environment

Founder proposes own property as eventual development/test site as infrastructure becomes available. Existing Eufy Video Smart Lock E330, planned Eufy HomeBase 3 and exterior cameras, planned MRCOOL multi-zone HVAC, future UPS/solar/battery/generator and greenhouse are candidate integration targets only. Do not assume vendor API, camera streams, event access or local lock controls are available. No specific camera positions, floorplans or private security configuration retained here. Actual readiness and consent must be checked at activation.

Maintain device compatibility matrix: vendor/model/firmware, protocol, local/cloud dependence, read/write capabilities, auth, supported events, rate limits, failure behavior, native override, update policy, privacy implications, test evidence. Prefer documented/supported interfaces (evaluate standards and local protocols at activation). No vendor lock-in by design, but do not promise universal compatibility or circumvent security controls. Start with one supported read-only device, verify behavior through network failure and reboot before expanding.

## Illustrative configurations (hub hardware only)

| Tier | Preliminary target | Intended capacity |
|---|---:|---|
| Essential | $300–600 | Basic automation, sensors, small local models, limited vision |
| Advanced | $800–1,500 | Multi-camera analysis, assistant, energy monitoring, expanded storage |
| Professional | $2,500–4,500+ | Larger property/multi-camera workloads, advanced local inference and energy coordination |

These are unvalidated concept targets, not retail quotes, budgets or purchasing authorization. Exclude cameras, storage/network as applicable, installation, electrical equipment, taxes, support and other infrastructure. Common software should degrade gracefully with hardware capability; licensing must not disable essential independent local safety functionality.

## Benchmarks and lifecycle gates

Benchmark representative simultaneous camera feeds (resolution/FPS/codec, decode load), inference latency/accuracy, event bursts, local assistant concurrency, idle/peak power, temperatures, disk throughput/retention, network loss, recovery and 24/7 stability. Run long-duration soak and fault-injection tests. Compare power/cost per useful workload and missed detection, not peak benchmark alone. Decide storage retention and measured headroom before hardware selection. Define repairability, warranty, support duration, signed firmware/software update, replacement hub restore and secure decommissioning. Use off-the-shelf/certified components and qualified installers; do not develop custom boards or electrical protection until a separately justified future program.
