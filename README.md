# Bid-Price Stimulation Rationing for Open Wearable Seizure Decoding and Graded Response

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Neural Decoding](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=neural-decoding)

---

### Why We Invented This Technology
Closed-loop seizure decoding (detecting seizure onset from intracranial brain signals and responding within milliseconds) is sold by one vendor in one country: NeuroPace's RNS, which costs roughly $50,000 per device and had reached only about 8,000 implants by the end of 2025, almost all at US Level 4 epilepsy centers and labeled only for adults with focal epilepsy. About 50 million people live with epilepsy and roughly 15 million are drug-resistant (my background estimates, not checked in this run); they face ongoing uncontrolled seizures, injury, lost work and schooling, and an elevated risk of sudden death, while long-term data put median seizure reduction at about 75% for the few who get the device. I could not verify the patent portfolio or expiry dates in my one search, so the enclosure claim rests on single-vendor exclusivity and a proprietary detection, telemetry and data stack rather than on confirmed patent numbers; if nothing changes, children, people with generalized epilepsy and essentially everyone outside the US stay excluded.

### The Innovation
## Abstract
An open-specification wearable seizure decoder and responder is disclosed whose trigger is not a detection threshold but a continuously recomputed bid price, borrowed from airline revenue management. Non-invasive responses (auricular vagus stimulation, patient cues, caregiver alerts) consume scarce, perishable budgets: stimulation time, patient tolerance, caregiver attention and energy. A small linear program, fed by a circadian and multiday seizure-hazard forecast, yields a shadow price for each budget. A candidate event receives a response only when its posterior-weighted expected benefit exceeds the priced cost of the resources consumed. Inexpensive, false-alarm-prone ear-EEG decoders can then run in a hypersensitive early-onset regime without exhausting tolerability, enabling responsive therapy outside implant ecosystems.

## Background & Prior Work
The NeuroPace RNS System (Morrell 2011) pairs intracranial detection with imperceptible cortical stimulation, so its detectors can fire hundreds of times daily at no tolerability cost. Non-invasive building blocks exist separately: ear-EEG seizure recording, transcutaneous auricular vagus nerve stimulation (taVNS; Bauer 2016), heart-rate-triggered implanted VNS, and a patent combining auricular EEG with automatic taVNS (US 12,642,486).

Their trigger logic takes one of four forms:
- a fixed or self-adjusting threshold (US 8,131,352);
- a forecast-probability threshold (US 6,594,524);
- a quickest-detection stopping rule (Santaniello 2011);
- reinforcement learning with a soft stimulation penalty (Guez 2008).

None treats perceptible stimulation and alerts as hard, perishable capacities priced against forecast future demand. Wearable systems must therefore choose between late, specific detection and early detection that swamps the user with false responses. This concept supplies the missing allocation layer.

## Competitive Landscape & Strategic Edge
NeuroPace, LivaNova, Medtronic, Precisis, Epiminder and UNEEG pursue implants. Empatica, NightWatch and Byteflies sell detect-and-alert wearables, mainly for convulsive seizures. Commercial taVNS stimulators run open-loop. The shared blind spot is that the field optimizes detector accuracy, while the binding constraint for non-invasive response is allocation: which false alarms can be afforded, and when. Seizure forecasting is used only to lower thresholds in high-risk periods, ignoring that forecast risk should also raise the present price of capacity. A price-based controller is hardware-agnostic and vendor-neutral. It is also clinician-legible, because the tuning inputs are budgets and harm weights rather than opaque detector parameters, and it can be published as a complete open specification.

## Core Concept
**Layer 1, sensing node.** Each ear carries two-channel ear-EEG or behind-the-ear EEG (Ag/AgCl or conductive-silicone electrodes, 250 Hz, 24-bit front end, design target ≤1 µVrms input noise), ear PPG (25–50 Hz) and a 3-axis IMU (50 Hz). Every 0.5 s a deliberately hypersensitive front end flags candidate events, for example line length or 4–30 Hz band power above 2–3 times its running median, or abrupt heart-rate acceleration. The design target is tens to hundreds of candidates per day. A calibrated classifier (logistic regression or small gradient-boosted trees over line length, band powers, inter-ear coherence, heart-rate slope and motion) returns a log-likelihood ratio ℓ and a severity distribution π(s) over s ∈ {focal aware, focal impaired awareness, convulsive}. ℓ is discretized into K≈8 evidence classes k.

**Posterior with hazard prior.** p = 1/(1+exp(−(ℓ + ln ρ(t)))), with prior odds ρ(t) = λ_sz(t)/λ_FA(t, state).
- λ_sz(t) = λ₀·exp[κ_c cos(φ_c−θ_c) + κ_m cos(φ_m−θ_m)] is the hazard of front-end-flagged seizures.
- φ_c is circadian phase from clock time.
- φ_m is multiday phase, taken as the phase of the 5–40-day band-passed daily resting heart rate (after Karoly 2021), extrapolated forward with an autoregressive model to avoid filter edge lag.
- λ_FA is the false-candidate rate tabulated per behavioral state (sleep, rest, ambulation) from the IMU.

**Layer 2, resources and response products.** Each resource i has remaining capacity r_i:
- R1: stimulation on-time, default 60–240 min/day (the upper value mirrors the 4 h/day used in chronic taVNS trials).
- R2: patient tolerance, a user-set count of perceptible events (e.g. 20–60/day awake, 5–15 asleep).
- R3: caregiver attention (e.g. 2–7 non-emergency alerts/week, pro-rated daily with carry-over).
- R4: battery energy.

Each product j consumes a_ij of resource i:

| Product | Response | Consumption |
|---|---|---|
| P1 | Haptic responsiveness prompt requiring a button press | 0.2 R2 |
| P2 | 30-s taVNS train | 0.5 min R1, 1 R2 |
| P3 | 60-s train plus spoken safety cue | 1 min R1, 2 R2 |
| P4 | Caregiver notification | 1 R3 |

taVNS is delivered at the left cymba conchae as charge-balanced biphasic pulses: 25 Hz, 250 µs/phase, 0.5–5 mA titrated below pain threshold, ≤1.25 µC/phase. Benefits b_js are set by clinician and patient in harm-averted units. Illustrative severity weights are 1, 5 and 25, scaled by a per-product efficacy estimate η_j ∈ [0,1].

**Layer 3, bid-price controller.** Every 10 min, and after every accepted response, solve the deterministic linear program

max Σ_k Σ_j v_jk·y_jk subject to Σ_k Σ_j a_ij·y_jk ≤ r_i (all i); Σ_j y_jk ≤ D_k (all k); y ≥ 0

- v_jk = p_k·Σ_s π_k(s)·b_js is the expected benefit of product j for class k.
- D_k = ∫ₜᵀ [λ_sz(τ)·q_k + λ_FA(τ)·f_k] dτ is the expected number of class-k candidates before budget reset T.
- q_k and f_k are the class probabilities given seizure and non-seizure.

The optimal duals μ_i of the capacity constraints are the bid prices. For each candidate, the controller delivers the product with the largest surplus v_j − Σ_i a_ij·μ_i, provided the surplus is positive; otherwise it only logs. The program has about 32 variables and 12 constraints, small enough for a phone or a Cortex-M4-class microcontroller. A single-resource fallback is a closed-form quantile rule: choose the threshold p* at which the expected number of remaining candidates with p ≥ p* equals r/a. Slack resources price at zero by complementary slackness, so battery energy gates nothing until it becomes scarce.

**Non-obvious behavior.** The hazard forecast acts twice and in opposite directions. It raises ρ(t) at the moment of high risk, which lowers the effective threshold. It also raises D_k over the remaining horizon, and hence μ_i now, which raises thresholds hours before a forecast nocturnal peak and reserves capacity for it. The equivalent evidence threshold is ℓ*(t) = ln[c_j/(B_j − c_j)] − ln ρ(t), with c_j = Σ_i a_ij·μ_i and B_j the severity-weighted benefit (B_j > c_j). Higher prices automatically lengthen evidence integration (1–8 s), trading latency for specificity only when capacity is scarce.

Two further revenue-management refinements apply:
- **Protection level.** A Littlewood protection level y* reserves capacity for convulsive-class events. Lower classes are refused when r_i ≤ y*, where P(convulsive demand > y*) = v_low/v_high.
- **Cancellation refund.** A train is truncated if p falls below half its trigger value within 5 s. Unused R1 and half the R2 charge are credited back, which permits controlled overbooking.

**Settlement and safety.** Events are labeled afterwards by prompt response, caregiver confirmation or post-event signature (sustained tachycardia, EEG slowing). The labels update q_k, f_k, λ₀, κ and η_j through exponentially weighted counts with a half-life of about 30 days. Optionally, under ethics approval, 5% of accepted low-severity events are randomly withheld to estimate η_j within-patient. Two overrides are never priced: a sustained convulsive signature of ≥20 s always alerts a caregiver, and ≥5 min triggers emergency escalation. During trains the stimulated-ear channel is blanked ±2 ms around each pulse, and decoding relies on the contralateral channel, PPG and IMU.

## Physics & Logical Feasibility
- **Charge.** At 5 mA and 250 µs the charge is 1.25 µC/phase. Over 0.3–0.5 cm² contacts this is 2.5–4.2 µC/cm², within ranges used in published taVNS trials.
- **Stimulation power.** Into roughly 5 kΩ (25 V compliance, boost converter required), pulse power is 125 mW at 1.25% duty, about 1.6 mW average during trains.
- **Battery life.** With a 2–5 mW sensing and compute budget (estimate), a 100 mAh, 3.7 V cell lasts roughly three days.
- **Artifact.** Blanking 4 ms of each 40 ms period preserves 90% of ipsilateral samples.
- **Optimality.** Bid-price control from a deterministic linear program is an established, asymptotically optimal heuristic for perishable capacity (Talluri & van Ryzin 1998).

Critical assumptions:
- Ear-EEG sensitivity is best for temporal-lobe seizures.
- Hazard cycles are patient-specific and must be learned over weeks.
- Acute abortive efficacy of taVNS is unproven.

The controller remains valid if η_j is small, because it then shifts budget toward cues and alerts.

## Implementation Readiness & Key Constraints
- **Phase 1 (0–12 months).** Retrospective simulation on public wearable EEG datasets (e.g. SeizeIT2), comparing bid-price gating with fixed and forecast-lowered thresholds at equal budgets. Metrics are seizure coverage, latency and false responses per day.
- **Phase 2 (12–30 months).** An alert-only build from commodity parts (nRF52-class microcontroller, ADS1299-class front end, optical heart-rate module), with open firmware, a controller reference implementation and a conformance test suite.
- **Phase 3 (30–60 months).** Stimulation-enabled clinical investigation.

Key dependencies:
- dry-electrode ear-EEG signal quality during motion;
- causal multiday phase estimation;
- label noise in settlement;
- regulatory classification of closed-loop stimulation, which probably requires a De Novo or premarket-approval-level dossier in the US and should be confirmed with regulators.

## Utility & Purpose
The system makes early-onset responsive intervention possible with sensors and stimulators that cost orders of magnitude less than an implant, by solving the false-alarm affordability problem instead of demanding implant-grade specificity. Beneficiaries are people with drug-resistant epilepsy who are ineligible for, unable to afford or far from implant centers, along with their caregivers and low-resource health systems. Immediate uses, even before stimulation efficacy is established, are price-gated safety cues that prompt the patient to get to a safe position, alarm-fatigue-controlled caregiver alerts, and an automatically labeled seizure diary for treatment titration.

## Potential Applications & Impact
- **Research.** The controller offers an open testbed for micro-randomized, within-patient evaluation of any acute response, including trigeminal stimulation, transcranial electrical stimulation, sensory cueing and prompted rescue medication. Each new modality is added simply as a product with a consumption vector.
- **Industry.** The same layer can ration battery and charge in implants, or alarms in hospital telemetry.
- **Consumer devices.** It gives hearables a principled way to budget user interruptions.

More broadly, shadow prices become interpretable clinical telemetry. A persistently high tolerance price signals under-provisioned budgets or a degraded decoder. The approach reframes closed-loop neuromodulation from threshold tuning to capacity allocation, a pattern transferable to migraine, tremor and cardiac monitoring.

## Market/Adoption Feasibility (If Applicable)
A bill of materials of about US$60–150 for a bilateral ear unit is an estimate based on commodity components. Finished-device cost will be dominated by regulatory, quality-system and clinical-evidence expense rather than hardware. The controller is pure software and runs on existing phones. Enabling factors are mature Bluetooth system-on-chips, low-noise biopotential front ends, growing ear-EEG evidence and published multiday-cycle forecasting. Barriers are the need for trial evidence, reimbursement pathways for non-implant responsive devices, and clinician trust. The trust barrier is eased because the configuration consists of budgets and harm weights that patients can understand and consent to.

## Risk & Counterarguments
- **Unproven benefit.** Responsive taVNS may not abort seizures, which would reduce the benefit to cueing and alerting.
- **Mispricing.** A miscalibrated hazard forecast or posterior could exhaust budgets before a seizure or withhold responses. Protection levels and unpriced overrides bound this risk but do not remove it.
- **Budget setting.** Users may set budgets too low, causing under-treatment.
- **Randomized withholding.** This raises ethical questions and must remain optional and supervised.
- **Skin and cardiac safety.** Skin irritation and cardiac effects of auricular stimulation need monitoring.
- **Novelty objection.** A sceptic may call the scheme constrained thresholding. The reply is that the dual-price mechanism produces qualitatively different, forecast-reserving behavior.
- **Legal exposure.** Liability for missed events and cybersecurity of a therapy-triggering wearable need explicit governance.

## Open Questions & Future Research Directions
- Is η_j measurably above zero for acute non-invasive stimulation, and for which seizure types?
- How much does bid-price gating improve seizure coverage per false response over forecast-only thresholds on real long-term data?
- Do stochastic dynamic programming or randomized-linear-program prices outperform the deterministic program at small capacities?
- Can hierarchical priors pooled across patients shorten the weeks-long learning period?
- Should habituation be modeled as a slowly replenishing resource?
- Can replenishment be handled with leaky-bucket budgets and hourly constraints?
- Are prices themselves prognostic biomarkers?
- Can the controller extend to sub-scalp recorders and open implant platforms?

## Novelty Threshold Justification
**Medium Novelty**, as a cross-domain synthesis. The hardware pairing is anticipated by [US 12,642,486](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12642486). Adaptive thresholds are anticipated by [US 8,131,352](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8131352), forecast thresholds by [US 6,594,524](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6594524), soft stimulation penalties by [Guez 2008](https://www.cs.mcgill.ca/~jpineau/files/guez-iaai08.pdf), and risk-timed stimulation by [Daraie 2026](https://onlinelibrary.wiley.com/doi/10.1002/epi.70224). What is new is the combination of:
1. hard, perishable multi-resource budgets;
2. linear-program dual bid prices computed from hazard-derived demand forecasts;
3. the forecast's opposing dual role in prior odds and in price;
4. severity protection levels;
5. cancellation refunds.

Three searches found no publication of this mechanism. Three searches are not exhaustive.

## References & Prior Art Checks
From recall:
- Morrell, Neurology 2011 (RNS pivotal trial).
- Bauer et al., Brain Stimulation 2016 (taVNS trial).
- Baud et al., Nature Communications 2018 (multiday rhythms).
- Karoly et al., EBioMedicine 2021 (heart-rate cycles).
- Santaniello et al., Epilepsy & Behavior 2011 (quickest detection).
- Talluri & van Ryzin, Management Science 1998 (bid-price control).
- Littlewood 1972 (protection levels).

Found by search: the five items linked above.

**Prior art searched:**
1. Query: `closed-loop responsive neurostimulation seizure "stimulation budget" OR "bid price" OR "revenue management" OR "shadow price" adaptive detection threshold constrained`. No direct hits. Used [US 8,131,352](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8131352).
2. Query: `closed-loop transcutaneous auricular vagus nerve stimulation ear-EEG seizure detection triggered wearable responsive epilepsy`. Used [US 12,642,486](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12642486) and [NCT01415362](https://clinicaltrials.gov/study/NCT01415362) (EEG-triggered tDCS pilot).
3. Query: `seizure forecast circadian multidien adaptive stimulation threshold "constrained Markov decision" OR "Lagrangian" OR "knapsack" OR "reinforcement learning" limited stimulation allocation closed-loop epilepsy`. Used [Daraie 2026](https://onlinelibrary.wiley.com/doi/10.1002/epi.70224), [Guez 2008](https://www.cs.mcgill.ca/~jpineau/files/guez-iaai08.pdf) and [US 6,594,524](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6594524).

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/bid-price-stimulation-rationing-for-open-wearable-seizure-decoding-and-graded-response)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-bid-price-stimulation-rationing-for-open-wearable-seizure-decoding-and-graded-response)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-bid-price-stimulation-rationing-for-open-wearable-seizure-decoding-and-graded-response)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Bid-Price-Stimulation-Rationing-for-Open-Wearable-Seizure-Decoding-and-Graded-Response.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Bid-Price-Stimulation-Rationing-for-Open-Wearable-Seizure-Decoding-and.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Bid-Price-Stimulation-Rationing-for-Open-Wearable-Seizure-Decoding-a.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/1zitDhqdAUijsZJ9nKpeuYzOB8JCFGwHM99TDIlc4J4)
- [View Implementation Guide on Arweave](https://arweave.net/bEtJTTs5U2ziqYt3YM7BZFvGKWALRbYRMXFyMFfxb_E)

**Suggested Citation:**
> Unpatentable.org (2026). *Bid-Price Stimulation Rationing for Open Wearable Seizure Decoding and Graded Response.* Defensive Publication Series.
> https://unpatentable.org/innovation/bid-price-stimulation-rationing-for-open-wearable-seizure-decoding-and-graded-response

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Neural Decoding",
  "published": "2026-12-05",
  "arweave_main_tx": "1zitDhqdAUijsZJ9nKpeuYzOB8JCFGwHM99TDIlc4J4",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "bEtJTTs5U2ziqYt3YM7BZFvGKWALRbYRMXFyMFfxb_E",
  "value_unlocked": "$47B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
