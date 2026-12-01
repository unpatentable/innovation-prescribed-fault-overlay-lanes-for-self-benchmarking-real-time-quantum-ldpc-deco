# Prescribed-Fault Overlay Lanes for Self-Benchmarking Real-Time Quantum LDPC Decoders

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Quantum Information Theory](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=quantum-information-theory)

---

### Why We Invented This Technology
The root constraint is real-time decoding of quantum error-correcting codes: quantum LDPC codes now promise roughly 10x fewer physical qubits per logical qubit than surface codes, but no open, low-power decoder can yet keep pace with syndrome data at microsecond latency with high accuracy at scale, so every fault-tolerant roadmap stalls at the same classical-hardware bottleneck. This is from my own knowledge of the field; I did not run a web search, so the size and unsolved status are unverified here. Those who suffer are indirect but numerous: a few thousand quantum hardware researchers lose years to proprietary, incompatible decoder stacks, and the hundreds of millions of people who would benefit from quantum-simulated fertilizer catalysts, battery materials and drug candidates wait longer; if nothing changes, decoders get locked behind corporate patents and useful fault-tolerant machines slip by perhaps 5-10 years and stay confined to a handful of wealthy firms.

### The Innovation
## Abstract
This disclosure describes an open decoder shell that runs any real-time quantum LDPC decoding core in parallel lanes on one live syndrome stream. A control lane decodes the true stream. Probe lanes decode the same stream XORed with signatures of known, software-generated ("prescribed") faults. Because detector and logical-observable maps are linear over GF(2), each probe lane's correct logical answer is known exactly relative to the control lane. Any disagreement is therefore a labelled decoder failure, obtained without ground truth, a noise model or extra qubit shots. The resulting failure-versus-dose curve provides a platform-independent resilience benchmark, burst and leakage warning, and a governor that holds decoding effort and power at the minimum showing measured margin.

## Background & Prior Work
Message-passing decoders with memory and ensembling (Relay-BP, arXiv:2506.01779) and their FPGA realisation for the gross code (arXiv:2510.21600) indicate that qLDPC decoding can reach real-time latency. An open-source QEC system with sub-microsecond decoding-feedback latency has also been reported (arXiv:2603.16203). Three gaps remain:

- **No ground truth at run time.** Effort (iterations, bit-width, window length, ensemble size) is provisioned for worst-case noise.
- **Certification is offline.** Logical error rates come from brute-force counting, or from simulation with an assumed or syndrome-learned noise model (arXiv:2504.14643, arXiv:2606.11496) and rare-event splitting (arXiv:1308.6270, arXiv:2511.15177).
- **Adaptation is heuristic.** ADaPT (arXiv:2605.01149) steers window size from decoder-internal confidence, not a labelled outcome.

This concept instead manufactures exact labels in situ. Known synthetic faults are superposed on real syndromes, so the device's own noise sample, including correlations no model captures, is the background.

## Competitive Landscape & Strategic Edge
Proprietary stacks (IBM, Google, Riverlane, Quantum Machines, GPU-based pipelines) optimise decoding cores and report logical error rates tied to their own noise models and circuits. This makes cross-platform comparison difficult. The blind spot is verification: decoder accuracy is treated as something measured offline, before or after a run. Restoration ecology treats resilience as the disturbance a system absorbs before changing state, measured by prescribed low-intensity disturbance against a paired control plot. Applying that paired design to decoding yields a core-agnostic, platform-agnostic shell any laboratory can attach to any decoder. Verification, benchmarking and power management become one open mechanism instead of three proprietary ones.

## Core Concept

**Linear overlay principle.** Let H be the binary detector matrix and L the logical-observable matrix of the code's fault model, as in a detector error model. For a real, unknown fault set E the stream is s = HE. Choose a known fault set S and form s′ = s ⊕ HS, with known logical effect τ = LS. Then s′ is the syndrome the device would have produced had S also occurred. A control lane decodes s to correction ĉ; a probe lane decodes s′ to ĉ′. The differential frame Δ = Lĉ′ ⊕ Lĉ ⊕ τ is zero whenever both lanes are logically correct. Let f(λ) be the logical failure probability per commit under device noise composed with synthetic dose λ. The flip rate r(λ) = Pr[Δ ≠ 0] satisfies |r(λ) − f(λ)| ≤ f(0). So r(λ) measures the decoder's failure rate under amplified real noise wherever f(λ) ≫ f(0).

**Hardware-agnostic reference fault set.** Synthetic faults come from a code-level phenomenological set that needs only H_X, H_Z and the logical operators, never the platform's gate schedule:

- A data-qubit X or Z before round t flips that round's detectors of the adjacent checks, and the observables whose logical operator contains the qubit.
- A measurement flip of check c at round t flips detectors (t, c) and (t+1, c).

Each location fires independently with probability λ·p_ref, with p_ref = 10⁻³ as the reference dose unit. For the [[144,12,12]] gross code this is 2·144 + 144 = 432 locations per round, or 0.43 synthetic faults per round at λ = 1. The generator is a seeded counter-based pseudo-random source, a 432-entry signature ROM and one XOR stage. Each ROM entry holds at most three detector indices plus a 12-bit observable mask. Published seeds make every overlay bit-reproducible in software.

**Lanes and comparator.** Each lane is an independent sliding-window instance of the same core (window W rounds, commit C rounds) with its own boundary state. The comparator accumulates Δ per commit and counts transitions. Probe lanes run in epochs of 64 commits. At each epoch boundary the probe's boundary state is overwritten from the control lane and its overlay restarted, which prevents drift after a flip. Probe lanes sit entirely off the feedback path, so the control lane's output is never altered or delayed and the overlay cannot cause a logical error. Assuming 1 µs rounds and C = 3, one lane yields 3.3 × 10⁵ commits per second, so r = 10⁻³ gives about 330 labelled failures per second. Comparing lanes on identical real syndromes reduces shot-to-shot variance, as in before-after-control-impact field designs.

**Dose-response benchmark.** Lanes run a geometric ladder of doses (λ, 2λ, 4λ, 8λ), auto-ranged so r spans roughly 10⁻⁴ to 10⁻¹, producing a curve r(λ). Two reported quantities are measured directly:

- the absorbed-dose margin λ*, the dose at which r = 10⁻³ per commit;
- the local slope β = d ln r / d ln λ.

A third is a labelled extrapolation. Fitting r(λ) = A(κ + λ)^β gives the equivalent reference dose κ of the device noise and the estimate f(0) ≈ Aκ^β. In memory experiments the final readout supplies the true observable, so the control-lane approximation is removed and r(λ) = f(λ) exactly. Dose units and fault signatures are defined on the code, so (λ*, β, κ) are comparable across superconducting, ion, neutral-atom and photonic implementations of the same code.

**Canary-first effort governor.** The core exposes an effort ladder. Illustrative values:

| Level | Window W (rounds) | Iteration cap | Message bits |
|---|---|---|---|
| E0 | 6 | 16 | 4 |
| E1 | 8 | 32 | 5 |
| E2 | 12 | 64 | 6 |
| E3 | as E2, with probe lanes re-tasked as extra ensemble legs | | |

A canary lane runs one level below the control lane with an operator-chosen guard dose, so it is expected to fail first. Canary epochs alternate between dose λ_g and 2λ_g. The control lane steps up immediately if a CUSUM detector on λ_g-epoch flips crosses threshold. It steps down only if the 2λ_g-epoch flip rate stays below 10⁻³ over 10⁵ commits, which gives a hysteresis band. To first order, dynamic power scales with edges(W) × iterations × bit-width, so effort tracks real conditions instead of worst-case provisioning. Sudden rises in r(λ), or in the mean and lag-1 autocorrelation of iterations-to-convergence, flag bursts and leakage build-up. These flags can trigger prior re-weighting or leakage-reduction requests.

**Reference core and embodiments.** The shell wraps any core through a streaming interface (detection events in, frame bits out). The reference core is quantised normalised min-sum with per-variable posterior memory on the windowed detector error model. Optional embodiments:

- **Offline overlay** on recorded shots, for laboratories without real-time hardware.
- **Parameter tuning** by paired lanes with different core settings under equal dose.
- **Physical prescribed faults**: sparse known Pauli gates on data qubits, with signatures subtracted before decoding, to validate detector timing. This adds gate error and is not required.

## Physics & Logical Feasibility
The overlay relies on one established fact. In stabilizer circuits, Pauli faults propagate through Clifford gates deterministically, so detection events and observable flips are GF(2)-linear in the fault set. This is the basis of detector error models. Only the synthetic component must be Pauli; real noise enters unchanged as the measured sample, including drift and correlated events. The identity is exact when real noise acts additively on detectors. It is approximate when a real leakage or coherent fault lies on the propagation path of a synthetic fault within the same round, a second-order coincidence. The bound |r − f(λ)| ≤ f(0) follows because Δ is the XOR of the two lanes' logical errors. Extrapolation to λ = 0 is model-dependent and is reported as an estimate. Nothing is added to the feedback path: overlay generation is one ROM lookup and XOR per round, in the probe lanes only.

## Implementation Readiness & Key Constraints
- **Stage 1 (about 6 months).** A software twin using open tools (Stim detector error models, open BP decoders) validates the algebra on simulated and public experimental syndrome records. It also tests the dose-response fit against directly counted failure rates.
- **Stage 2 (6 to 18 months).** Open HDL for the overlay generator, comparator and governor, synthesised with open toolchains on commodity FPGAs and wrapped around a pluggable core. The overlay logic is estimated at below 1,000 LUTs, small beside any BP core.
- **Stage 3 (18 to 36 months).** Integration with open control stacks, and a cryo-CMOS study.

The main constraint is lane cost, since each probe lane is another core instance. On microsecond-cycle hardware, probes are duty-cycled (1/16 to 1/4 of epochs). On millisecond-cycle ion and atom platforms, a single core can time-multiplex all lanes in its slack.

## Utility & Purpose
The shell addresses the trust and provisioning problems that keep real-time decoding proprietary. Operators get a continuously measured safety margin, so decoders need not be over-built for worst-case noise. That eases power and logic budgets near the cryostat and shortens the tail latency that drives backlog. Experimentalists get logical-performance evidence at error rates too low to count. Funders, standards groups and users get one reproducible figure set for comparing platforms. Universities and laboratories in lower-income countries can qualify an open decoder on their own device, or on recorded data, without a vendor's calibrated noise model or licensed control stack.

## Potential Applications & Impact
Immediate uses are qualification of open decoders on gross-code-class memories, and acceptance testing of decoder upgrades by paired lanes. A further use is live health monitoring during long computations and magic-state factories, where undetected degradation is costly. Repeater nodes and error-corrected sensors operate unattended; they can use the governor to stay within small power budgets and report margin remotely. Code and decoder designers gain an experimental instrument: measured dose-response slopes expose effective distance loss from correlated noise that simulations miss.

Longer term, a public dose-response format could become a common language for logical performance, much as bit-error-rate margin testing standardised classical links. Recorded probe failures also form labelled training sets for learned decoders on real device noise.

## Market/Adoption Feasibility
Cost of entry is low. The overlay and comparator are small logic blocks and a few hundred lines of software, independent of the decoding core and of qubit modality. The offline embodiment needs no hardware at all. The barriers are the area of duplicate lanes on microsecond-cycle systems, and community agreement on reference dose units and reporting. The enabling pieces already exist: the detector-error-model convention, open decoders, open FPGA toolchains and open control stacks. The shell certifies a vendor's core without competing with it, so commercial stacks can adopt it without disclosing internals. That favours it becoming a shared measurement convention.

## Risk & Counterarguments
- **Common-mode blindness.** If both lanes make the same logical error, the comparison misses it, so r(λ) deviates from f(λ) by at most f(0).
- **Extrapolation.** The estimate of f(0) depends on the fitted form and is ill-conditioned when κ ≪ λ. It must be labelled an estimate.
- **Reference set coverage.** The phenomenological set does not exercise circuit-specific hook faults, so equal λ* across platforms does not imply equal f(0).
- **Non-monotonicity.** Decoder failure need not be monotone in effort or dose, so the canary-first assumption must be checked from measured curves.
- **Overhead.** Probe lanes add area and power that can exceed governor savings on quiet devices.
- **Gaming.** Public seeds and replayable overlays limit benchmark manipulation.

## Open Questions & Future Research Directions
- How accurately does the equivalent-dose fit predict directly counted failure rates across codes, decoders and noise types?
- Which functional form (power law, or non-negative polynomial failure spectrum) is best conditioned?
- Which dose ladders and epoch lengths minimise estimator variance per unit lane cost?
- Can targeted overlays near low-confidence regions estimate f(0) with splitting-style ratio chains, using real syndromes as the base level?
- Do convergence-time autocorrelation statistics warn of bursts earlier than detection-event density does?
- How should overlays be defined for logical operations, lattice-surgery-style measurements and non-CSS codes?
- Can overlay-labelled failures train learned decoders on-line without overfitting to the reference fault set?

## Novelty Threshold Justification
**Medium Novelty.** The ingredients (GF(2) linearity of detector error models, lane ensembles, adaptive effort) are known; the synthesis is new. Three searches found no publication that superposes known synthetic faults on live or recorded experimental syndromes to obtain labelled decoder failures. The closest art is:

- [ADaPT](https://arxiv.org/pdf/2605.01149), which adapts windows from a cluster-based confidence metric;
- syndrome-based noise learning followed by simulation ([2504.14643](https://arxiv.org/pdf/2504.14643), [2606.11496](https://arxiv.org/pdf/2606.11496));
- simulation-only rare-event splitting ([Fail fast](https://arxiv.org/html/2511.15177v1)).

From recall, classical pseudo-error monitors (Gooding, 1968) and Razor timing-speculation canaries (Ernst et al., 2003) are analogous in spirit. New here are exact differential labels from prescribed faults on real noise, a code-defined dose-response benchmark, and a canary-first effort governor.

## References & Prior Art Checks
- Relay-BP, arXiv:2506.01779, and gross-code FPGA decoding, arXiv:2510.21600 (recall; IDs corroborated by search).
- [Open-source QEC system, arXiv:2603.16203](https://arxiv.org/pdf/2603.16203) (title only).
- [ADaPT](https://arxiv.org/pdf/2605.01149).
- [Estimating detector error models](https://arxiv.org/pdf/2504.14643); [Logical error estimation from syndrome data](https://arxiv.org/pdf/2606.11496).
- [Bravyi & Vargo](https://arxiv.org/html/1308.6270.pdf); [Fail fast](https://arxiv.org/html/2511.15177v1).
- [Calibrated decoders](https://arxiv.org/pdf/2110.04285).
- Recall only: Gidney, Stim (2021); Holling (1973); Gooding (1968); Ernst et al., Razor (2003).

**Prior art searched:**
1. "XOR synthetic Pauli fault detection events onto experimental syndrome data to estimate logical error rate of decoder noise amplification extrapolation". Used arXiv:2606.11496, 2504.14643 and 2110.04285. No direct hit.
2. "real-time QEC decoder in-situ self-test injected known errors syndrome stream shadow decoder confidence adaptive decoding effort qLDPC FPGA". Used arXiv:2605.01149, 2603.16203, [2605.30765](https://arxiv.org/html/2605.30765v1) and [2511.21660](https://arxiv.org/pdf/2511.21660). No direct hit.
3. "estimate ultra-low logical error rate on hardware by adding simulated errors to experimental detection events (XOR shots) rare-event splitting decoder margin quantum error correction". Used arXiv:2511.15177, 1308.6270 and [2408.13687](https://arxiv.org/pdf/2408.13687v1). No direct hit.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/prescribed-fault-overlay-lanes-for-self-benchmarking-real-time-quantum-ldpc-decoders)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-prescribed-fault-overlay-lanes-for-self-benchmarking-real-time-quantum-ldpc-decoders)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-prescribed-fault-overlay-lanes-for-self-benchmarking-real-time-quantum-ldpc-decoders)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Prescribed-Fault-Overlay-Lanes-for-Self-Benchmarking-Real-Time-Quantum-LDPC-Decoders.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Prescribed-Fault-Overlay-Lanes-for-Self-Benchmarking-Real-Time-Quantum.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Prescribed-Fault-Overlay-Lanes-for-Self-Benchmarking-Real-Time-Quant.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/Xl22dsTV_3Z1NfEq2m-Yca1_N1eCnR7C17uizYX2-8M)
- [View Implementation Guide on Arweave](https://arweave.net/AQ8Mj1hzuI4PudT0DhSIBMQiS89SihzwCQ5X3yJxNn8)

**Suggested Citation:**
> Unpatentable.org (2026). *Prescribed-Fault Overlay Lanes for Self-Benchmarking Real-Time Quantum LDPC Decoders.* Defensive Publication Series.
> https://unpatentable.org/innovation/prescribed-fault-overlay-lanes-for-self-benchmarking-real-time-quantum-ldpc-decoders

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Quantum Information Theory",
  "published": "2026-12-01",
  "arweave_main_tx": "Xl22dsTV_3Z1NfEq2m-Yca1_N1eCnR7C17uizYX2-8M",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "AQ8Mj1hzuI4PudT0DhSIBMQiS89SihzwCQ5X3yJxNn8",
  "value_unlocked": "$40B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
