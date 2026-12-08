The Rolling AI Commons: A Dynamic Patent Framework for Foundation Models

Executive Summary

Modern artificial intelligence is built on an asymmetric social contract. Frontier AI laboratories ingest the collective output of humanity—open-source code, public encyclopedias, scientific literature, and community forums—to train foundation models. Yet while the inputs are drawn from an open commons built on reciprocity, the resulting model weights are increasingly locked behind proprietary API paywalls.

Existing intellectual property (IP) frameworks are failing to resolve this tension. Traditional copyright law was designed for linear, human-scale works, while 20-year patents assume slow, multi-year R&D cycles. Applying either model to an exponential industry results in either the destruction of R&D incentives (if all weights are forced open immediately) or the permanent enclosure of the digital commons (if labs hold perpetual monopolies over compressed public knowledge).

This paper proposes **The Rolling AI Commons**: a dynamic, self-calibrating patent system tailored for foundation models. Under this framework, **immediate open-weight release is the default**, while **temporary commercial exclusivity is earned strictly through verifiable, intra-lab breakthroughs in intelligence density**—and automatically expires as soon as the technological frontier moves forward.

---

Part I: Why Existing IP Law Breaks Down at Foundation Scale

1. The Collapse of the Digital Commons (Asymmetric Extraction)

Open-source licenses (such as GPL or CC BY-SA) and public knowledge platforms (like Wikipedia and Stack Overflow) operate on a fragile loop of reciprocity: contributors donate labor freely because the resulting knowledge pool remains open to everyone. When a commercial entity trains a closed-weight model on this commons and locks the output behind an API, it severs that feedback loop. Users stop contributing answers to public forums and instead query proprietary models, starving the public commons of new data while private models compound their advantage.

2. Market Substitution and Untraceable Laundering

Under traditional copyright doctrines like U.S. "Fair Use," courts evaluate whether a derivative work is _transformative_ and whether it harms the _potential market_ of the original creator. Historical spin-offs or parodies rarely threatened the survival of the original author. Generative models operating at industrial scale, however, become direct economic substitutes for the very developers, writers, and researchers whose public work trained them. Furthermore, because neural networks diffuse information across billions of floating-point parameters, attribution becomes mathematically untraceable—allowing labs to commercially exploit copyleft and public data with near-total plausible deniability.

3. Why Static Patent Timers Fail in an Exponential Industry

If foundation models are treated like technical inventions—granting creators temporary exclusivity in exchange for eventual public disclosure—traditional static timelines (e.g., 10 or 20 years, or even a fixed 2-year window) fail completely. In an industry where state-of-the-art capabilities advance every few months, a static calendar timer guarantees that by the time Model N becomes open-weight, the lab is already commercializing Model N+3. The public receives obsolete scraps while the frontier remains permanently enclosed.

4. Why Revenue Caps and Global Benchmarks Fail

Alternative triggers for patent expiration fail under adversarial conditions:

- **Revenue-Recoupment Caps** (e.g., releasing weights once a lab earns 2× its training cost) fail because most frontier labs operate at massive net capital burns. Combined with creative R&D accounting, a profit-based trigger becomes an indefinite monopoly.
- **Cross-Company Capability Thresholds** (e.g., releasing weights once a rival builds a smarter model) collapse under _Goodhart’s Law_. Competitors would aggressively "benchmaxx" small, throwaway models on target benchmarks specifically to force a rival’s flagship model into the public domain.

---

Part II: The Rolling AI Commons Framework

To prevent permanent enclosure without destroying the capital incentives required to fund multi-billion-dollar training runs, IP protection for AI must shift from **static time** to **dynamic, intra-lab progression**.

1. The Core Default: Immediate Open-Weight Release

Any model trained on public or copyleft-licensed data defaults to **mandatory open-weight release at launch (Day 0)**, _unless_ it qualifies for a temporary proprietary exclusivity window.

_(Note: Agentic scaffolds, system prompts, and tool-calling harnesses remain governed by traditional software law, as they represent standard application code rather than compressed public knowledge and can be replicated by external developers once underlying weights are open.)_

2. Qualification: The Total-Parameter Pareto Standard

To earn a temporary private window, a laboratory must prove that its new model represents a genuine leap in **intelligence density**—beating the laboratory’s _own_ prior record within the same **total-parameter weight class** (e.g., ≤ 10B, ≤ 32B, ≤ 80B, ≤ 250B, and 250B+ total weights) by a meaningful margin (e.g., **≥ 10% on a standardized, continuously updated composite intelligence index** such as Artificial Analysis or LiveBench).

- **Why Optimize for Intelligence Density:** Simply open-sourcing massive 2-trillion total parameter flagships does little for individual developers if no one outside a data center has the hardware to load them. By granting temporary exclusivity per weight class for ≥ 10% efficiency leaps, laboratories retain strong financial incentives to invest in distillation, architecture optimization, and model compression—ultimately feeding high-intelligence, locally runnable models into the public commons.
- **Why Intra-Lab Measurement:** Comparing a lab strictly against _its own_ historical curve eliminates cross-company benchmark sabotage. A rival cannot force a competitor's model open by gaming a test; only a lab's own engineering progress triggers the clock.
- **Closing the Commodity Distillation Loophole:** Any model or distilled variant that fails to beat the lab’s existing record in its total-parameter bracket by ≥ 10% receives zero private grace period and must be released open-weight on Day 0.

_(Alternative Policy Variant — The Absolute Frontier Standard: Lawmakers seeking a more aggressive pro-commons posture could alternatively restrict exclusivity strictly to a lab's single highest-performing flagship tier—requiring a ≥ 10% gain over the lab's previous overall best model—and mandate Day 0 open-weight release for all smaller models regardless of efficiency gains. While this eliminates all exclusivity below the absolute peak, it risks reducing corporate R&D investment in compact, local-friendly models.)_

3. Rolling Expiration (N-1 Supersession + Hard Ceiling)

Once a model earns a temporary private window in its weight class, that exclusivity automatically expires—and its weights enter the public commons—at whichever milestone occurs first:

1. **Intra-Lab Supersession (The N-1 Rule):** The laboratory commercializes a successor model in the same total-parameter bracket that beats it by ≥ 10%. The moment a lab proves it has moved to the next tier of intelligence density, its previous tier becomes a public utility.
2. **The Hard Calendar Backstop:** A short, fixed ceiling (e.g., **12 months**) passes. This prevents a dominant incumbent from halting R&D simply to milk a single flagship model indefinitely.

3. Fine-Tuning & Anti-Evergreening Rules

To prevent labs from infinitely extending a model’s patent window via minor updates ("evergreening"), post-trained variants are governed by a strict threshold:

- **Incremental Fine-Tunes (< 10% Composite Gain):** Inherit the exact expiration date of their parent base model (or release immediately on Day 0 if the parent is already open-weight).
- **Breakthrough Post-Training (≥ 10% Composite Gain):** Qualify as a new generational model within their total-parameter class and earn a fresh exclusivity timer.

5. The Internal Security Sandbox & The 1,000-User Tripwire

Frontier laboratories increasingly train specialized, unaligned models for internal red-teaming and cybersecurity vulnerability discovery (such as OpenAI’s Daybreak Red or Anthropic’s Project Glasswing). Forcing the immediate release of raw offensive security tools would pose severe infrastructure risks, while granting a blanket "security exemption" would invite corporate abuse.

This framework resolves both risks via a deployment tripwire:

- **Purely Internal R&D (0 External Users):** Models kept strictly internal for automated alignment, safety testing, or red-teaming are exempt from the release clock.
- **The ~1,000-User Threshold:** The moment external access—via APIs, developer sandboxes, or vetted partner programs—exceeds **1,000 external individuals**, the model loses its internal R&D exemption and enters the standard Per-Lab Pareto release clock. (For specialized offensive cyber fine-tunes that cross this threshold, base weights release on schedule while exploit-specific post-training may retain a temporary defensive patching buffer).

---

Conclusion: Restoring Reciprocity to the AI Ecosystem

The Rolling AI Commons resolves the central economic and ethical paradox of modern artificial intelligence. It acknowledges that frontier models could not exist without the collective knowledge of the public commons, while respecting the immense capital and engineering risk required to advance the state of the art.

By making open weights the default and granting temporary monopolies strictly for verifiable intra-lab leaps in intelligence density, this framework turns proprietary AI labs into engines of continuous public enrichment. Laboratories retain a protected commercial runway on the bleeding edge of both scale and efficiency, while society gains a rolling conveyor belt of locally runnable intelligence—ensuring that what is built from the commons inevitably returns to the commons.
