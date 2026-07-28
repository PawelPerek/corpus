# ADR-703: Custom Alpha Silicon vs. Commodity x86 for the Seventh Generation

**Status:** Accepted — 2004-03-11. Supersedes the exploratory memo ADR-679 ("x86 Feasibility Scoping"). Binding on the Zenith (Polaris) program and, by covenant, on all silicon carrying the Goshawk part family. Ratified by the HES Architecture Board; recorded dissent attached (see *Dissent*).

**Decision owners:** Dr. Elaine Vosburgh (architecture, chair) and R. T. "Cass" Castellano (systems/firmware). Program: Zenith / HMS-7364 "Goshawk."

**Affected generations:** Authored during the Gen6 (Meridian / Antares) mid-life, deciding the Gen7 (Zenith / Polaris) CPU strategy. Cross-generational (⇄) because the choice is load-bearing for the entire Astra→Corona→Meridian→Zenith lineage.

---

## Context

By 2001 the console division faced the first genuine existential question in its history that was not an engineering question. It was an economics question dressed as one.

**The Brightwater threat.** Brightwater Corp., the Redmond-adjacent software giant, entered console hardware in the sixth generation with a box built on commodity x86 silicon. Brightwater did not fabricate a custom CPU; they bought a merchant-market x86 part, paired it with a merchant GPU, and shipped. The strategic consequence was immediate and it was not about performance — it was about the shape of the cost curve. Brightwater's silicon rode the desktop-PC volume ramp. Every process shrink, every yield improvement, every price cut that the broader PC industry paid to achieve arrived on Brightwater's bill of materials for free, amortized across tens of millions of desktop units that had nothing to do with games. Halcyon, by contrast, paid for every Osprey wafer, every mask set, every tape-out, and every process port out of console volume alone. The margin war that opened in 2001 was therefore not a war Halcyon could win by being *better*; it was a war whose terms were set by whether we could be *cheap enough per unit* while carrying our own silicon amortization.

The Meridian program absorbed the first blows. The 2002 revision-B shrink (0.15 µm Osprey, with an off-spec 733 MHz option we deliberately kept out of the base compatibility contract) bought cost headroom, and the 2003 launch of Halcyon Net gave the platform a services attach the commodity box initially lacked. But every quarter of the margin war made the same argument to Finance: *the cheapest path to a competitive Gen7 CPU is to stop building CPUs.* ADR-703 exists to answer that argument on the record, with numbers, for a program (Zenith) whose CPU decision could not be un-made after tape-out.

**The DEC covenant.** The second half of the context is the 1990 perpetual Alpha AXP ISA license. Halcyon holds, in perpetuity, the right to implement the Alpha AXP instruction set and to fabricate cut-down console derivatives — on the single condition that Halcyon never ships Alpha parts into the workstation or server market. That covenant is the reason the entire line, from the 66 MHz Larke in the 1991 Astra to the dual-core Goshawk targeted for the 2006 Zenith, is Alpha-accurate at the ISA level. It is also an asset with a very specific shape: it is free at the ISA-royalty line (we owe no per-core license fee to a third party for the instruction set itself), it is exclusive in our chosen market (no competitor can ship an Alpha console), and it is *use-it-or-lose-its-value* — the covenant's worth is realized only so long as we keep shipping Alpha. Walking away from Alpha for Gen7 would not merely change one CPU; it would strand a sixteen-year investment and convert a durable moat into a footnote.

**The stakes the CPU choice actually governs.** The Board's central finding is that the Gen7 CPU decision is not a component decision. It is a *compatibility* decision, and compatibility is the line's defining product promise. Three continuities ride on the CPU ISA:

1. **The Alpha ISA spine.** All four CPUs — Larke (EV4-class), Sparrow (EV5-class), Osprey (EV6-class), and the proposed Goshawk (EV7-class) — are ISA-accurate Alpha AXP. A user-mode integer/FP binary mastered for the 1991 Astra is a legal binary on Zenith silicon; only I/O and timing differ. This is not an accident of engineering pride. It is the mechanism by which a Gen4 or Gen5 title's actual CPU code runs natively — not emulated — on later hardware.

2. **HABI ABI carry-forward.** HABI-1 (the Gen4/5 ABI) is a strict subset of HABI-2 (Gen6/7). Syscall gate numbers, register conventions, and struct layouts are frozen, and every later PALcode honors HABI-1 traps. On Meridian this is the "back-compat trap window"; on Zenith it becomes the **three-image compat stack** in Gloaming PALcode.

3. **HBI bus family + the three-generation back-compat stake.** HBI/1→/2→/3→/4 preserve transaction semantics and, critically, keep every legacy MMIO window at its **original base address** so that a trapped Gen4/5 access decodes correctly. Zenith's contractual headline is that it runs **Gen6, Gen5, and Gen4** titles — three generations back — via the Gloaming three-image compat stack, the triple-pickup optical sled (Halo-BD / DVD / Halo-MO), KF4's in-silicon KF3/KF2/KF1 fixed-function fallbacks, and the RBox coherency window used to emulate older UMA behavior.

Every one of those three continuities is anchored to the Alpha ISA. Change the ISA, and native back-compat does not degrade — it *disappears*, and must be reconstructed in software emulation at whatever fidelity and cost the new host CPU can afford. That reframing — "we are not choosing a CPU, we are choosing whether three generations of back-compat remain native or become emulated" — is the load-bearing insight of this record.

---

## Decision

**Halcyon will build the Zenith (Polaris) seventh-generation console around custom Alpha silicon: the dual-core HMS-7364 "Goshawk" (21364/EV7-class), fabricated at 0.13 µm, with the on-die memory controller and on-die router, GX4 SIMD, and the RBox GPU-coherency window.** We will not adopt a commodity x86 CPU, and we will not adopt a hybrid x86-plus-Alpha-companion topology. The Alpha spine, the HABI carry-forward, the HBI legacy-decode contract, and the three-generation native back-compat promise are retained intact.

The decision is justified not on a claim that custom Alpha is cheaper per unit than commodity x86 — it is not — but on the finding that the *fully loaded* cost of an x86 transition, once the emulated-back-compat engineering, the stranded DEC-covenant value, and the two-front software-ecosystem discontinuity are priced in, exceeds the per-unit BOM premium of staying custom across the Zenith product life. The margin war is real, but the correct response to it is to attack Goshawk's BOM and integration cost (which the on-die controller/router does — see RFC-611), not to detonate the compatibility franchise to chase a cost curve we do not control and cannot influence.

---

## Considered Options

### Option A — Custom Alpha (Goshawk) — **CHOSEN**

Continue the spine. Ship the EV7-derived dual-core Goshawk as the Gen7 CPU.

**Pros.**
- **Native three-generation back-compat, at essentially zero incremental CPU cost.** Because Goshawk is ISA-accurate Alpha, Gen4/5/6 user-mode code runs natively. The compat burden is confined to PALcode images, MMIO re-vectoring, and the media sled — all of which are already understood from Meridian's two-generation trap window. This is the single largest line item in the decision and it favors A decisively.
- **DEC covenant value fully realized.** The perpetual, royalty-free, market-exclusive Alpha license keeps paying. No competitor can field an Alpha console; the moat persists into a fourth generation.
- **Continuity of the whole toolchain and internal IP.** GX4 is additive over GX3/GX2/GX (opcodes never removed), so engine code and SIMD idioms carry forward. The nest/aerie scratchpad thread, the HBI decode map, and the HABI syscall gates all continue. Fifteen years of internal compilers, PALcode, profilers, and errata knowledge remain valid.
- **Architectural upside is real and ours to keep.** EV7's on-die memory controller and on-die router let us ship the line's first multi-core part (two Goshawk cores glued by the router) and expose the RBox coherency window to KF4 — a coherent CPU/GPU memory model no merchant part offered us on comparable terms in the 2004 planning window.

**Cons.**
- **Highest per-unit silicon cost.** We amortize every wafer, mask set, and process port across console volume alone. Rough BOM modeling (2004 planning figures, launch-year) put the Goshawk die at a **~$55–70 CPU cost** at the ~397 mm² / 0.13 µm target versus a **~$30–40** merchant x86 of comparable game-relevant throughput riding desktop volume — a **~$20–30/unit CPU premium**, before the on-die integration savings (no external northbridge; see RFC-611) claw part of it back.
- **We carry all NRE.** Tape-out, verification, and the physical design of a dual-core-plus-router die are on our books, estimated in the **low tens of millions** for the Goshawk program, none of it shared with an outside volume base.
- **We own the process-shrink treadmill.** Every future cost reduction (the planned Zenith Slim / 120 GB Rookery revision) requires our own port; the commodity competitor gets shrinks handed to it by the PC industry.
- **Dev-tool maturity gap versus mainstream x86.** Our Alpha toolchain is mature *internally* but narrow; third-party middleware increasingly assumes x86/PC provenance, imposing a porting tax on external studios.

**Quantified tradeoff summary (Option A):** +$20–30/unit CPU BOM; low-tens-of-millions captive NRE; ~0 incremental cost for native Gen4/5/6 back-compat; full retention of covenant, toolchain, and multi-core/RBox upside.

### Option B — Commodity x86

Buy a merchant-market x86 CPU (the Brightwater playbook), pair with a merchant GPU, ship.

**Pros.**
- **Lowest per-unit CPU BOM,** riding the desktop volume ramp: ~$30–40 launch-year, with future shrinks effectively subsidized by the PC market. Directly neutralizes Brightwater's cost advantage on the CPU line.
- **Zero captive CPU NRE.** No tape-out, no physical design, no verification of a custom core on our books.
- **Deepest dev-tool ecosystem.** Mainstream compilers, debuggers, profilers, and the bulk of third-party middleware target x86 first. External-studio onboarding cost drops sharply.
- **Fastest schedule to a competitive raw-throughput number,** since we integrate rather than architect the core.

**Cons — and they are severe.**
- **Native back-compat is destroyed.** x86 is not Alpha. Every Gen4/5/6 title — the entire back catalog — would have to run under **CPU emulation**, not native execution. On 2004-planning silicon, faithfully emulating an OoO Alpha (Osprey) plus its PALcode, MMIO timing, GX3 SIMD, and the HBI decode contract on an x86 host is a multi-year, high-risk software program whose fidelity ceiling is uncertain. The three-generation back-compat promise — Zenith's headline — becomes a software gamble instead of a silicon guarantee. The Board judged this the disqualifying cost.
- **The DEC covenant is stranded.** Sixteen years of Alpha investment and a perpetual, market-exclusive license are written down to near-zero the moment Gen7 ships non-Alpha. The moat evaporates and cannot be rebuilt.
- **HABI/HBI carry-forward breaks at the ISA line.** HABI-1's frozen syscall gates and register conventions, and the HBI legacy MMIO decode map, assume Alpha register/trap semantics; on x86 they must be re-hosted inside the emulator, compounding the fidelity risk.
- **GX SIMD lineage is orphaned.** GX→GX2→GX3→GX4 additive opcode continuity ends; every SIMD-heavy engine must be re-vectorized to x86 SIMD, and old GX code only runs under emulation.
- **The console-only covenant constraint cuts the *other* way, too.** Even if we wished to hedge by monetizing an x86 design elsewhere, the covenant governs Alpha, not x86 — but abandoning Alpha forfeits the one market position (console-exclusive Alpha) the covenant actually grants. We would be trading a defended, exclusive position for an undifferentiated one where we compete with Brightwater on Brightwater's own commodity terms and volume.
- **We become a downstream integrator in a market whose cost curve we do not set.** The very dependency that makes x86 cheap also makes our roadmap hostage to a supplier's priorities.

**Quantified tradeoff summary (Option B):** −$20–30/unit CPU BOM and ~0 captive CPU NRE, purchased at the price of: total loss of native back-compat (replaced by a multi-year, uncertain-fidelity emulation program), full write-off of the DEC covenant, rupture of HABI/HBI/GX continuity, and permanent strategic dependency on a rival-defined cost curve.

### Option C — Hybrid (x86 main CPU + Alpha companion for back-compat)

Ship a commodity x86 as the primary game CPU, plus a small cut-down Alpha companion core (a Larke/Sparrow/Osprey-class derivative) on the board or in-package, dedicated to running legacy titles natively.

**Pros.**
- **Preserves native back-compat** for at least the generations the companion can host, without emulating Alpha on x86.
- **Captures the x86 volume BOM curve** for new-title execution.
- **Politically attractive** — it appears to give Finance the cost win and Engineering the compat win simultaneously.

**Cons.**
- **Two ISAs, two toolchains, two bus attach points, forever.** Every SDK, profiler, and OS service must straddle x86 and Alpha. The complexity is not additive; it is multiplicative across the product life.
- **The companion Alpha still incurs custom NRE and the covenant's constraints** — so we do *not* actually escape building Alpha silicon; we just build a smaller, less capable one *and* pay for x86 on top. The BOM saving is largely illusory once the companion die, its RAM, and its board area are counted.
- **The compat model is worse than either pure option.** The companion would need its own access to the RBox-equivalent coherency, the triple-pickup sled, the legacy HBI decode, and the audio compat banks — but it is not the main memory/router owner, so cross-ISA coherency and the legacy-UMA emulation the RBox provides on a pure-Alpha Zenith become a bespoke, fragile bridge. Which generations the companion can natively host (Gen6 Osprey? or only Gen4/5?) is itself an unresolved cost/scope fight.
- **Firmware and PALcode complexity balloons.** Gloaming would host a compat stack for the companion *and* an emulation path for anything the companion cannot run, plus a boot-time arbitration between two CPUs. Castellano's team scoped this as the highest-risk firmware effort of any option.
- **Validation and errata surface doubles.** Two cores, two errata sheets, cross-ISA hazards.

**Quantified tradeoff summary (Option C):** captures only a fraction of x86's BOM win (companion Alpha die + RAM + board area erode it), while multiplying toolchain, firmware, coherency, and validation cost, and delivering a back-compat model *inferior* to Option A's native, single-ISA, RBox-coherent stack.

---

## Decision drivers, weighted

The Board scored the options against the drivers that actually govern the line:

- **Back-compat fidelity and cost (highest weight):** A ≫ C > B. Native single-ISA back-compat is the product promise; A delivers it at ~0 incremental cost, C delivers a fragile subset at high complexity, B destroys it and buys it back as risky emulation.
- **DEC-covenant value retention:** A (full) > C (partial, and self-defeating) > B (total write-off).
- **Per-unit BOM against the Brightwater war:** B (best) > C (marginal) > A (worst on CPU line alone — but see RFC-611's on-die integration savings, which narrow the gap by deleting the external northbridge).
- **Dev-tool maturity / third-party onboarding:** B > C > A. Acknowledged as A's real weakness; mitigation is a first-party toolchain and middleware investment funded out of the money *not* spent on an emulation program.
- **Architectural upside (multi-core, on-die MC/router, RBox coherency):** A > C > B. The EV7 feature set is the enabler of Zenith's headline architecture; a merchant part did not offer it to us on comparable terms in the planning window.
- **Strategic independence:** A > C > B. A keeps our cost curve and roadmap ours; B makes us a downstream integrator on a rival's curve.

The single decisive line: **the fully loaded cost of Option B's emulated back-compat program plus the written-off covenant value exceeds the multi-year, whole-product BOM premium of Option A.** The margin war is answered by attacking Goshawk integration cost (on-die controller/router, deleted northbridge) and by services/HDD attach (Halcyon Net, Rookery installs), not by abandoning the spine.

---

## Consequences

**Positive.**
- Zenith ships the promised **three-generation native back-compat** (Gen6/5/4) via the Gloaming three-image compat stack, triple-pickup sled, KF4 fixed-function fallbacks, and the RBox legacy-UMA coherency window — a silicon guarantee, not a software gamble.
- The **Alpha spine reaches four generations.** Larke→Sparrow→Osprey→Goshawk remain one evolving platform; HABI-1 subset, HBI legacy decode, GX additive SIMD, and the nest/aerie scratchpad thread all carry forward. The Kingfisher boot egg (Down + Select + both secondary buttons) continues to work across all compat images as the canonical "is compat PALcode live?" diagnostic.
- The **DEC covenant keeps compounding** — royalty-free ISA, market-exclusive, no Alpha competitor possible.
- Goshawk's **on-die memory controller + router** (ratified separately in RFC-611) recovers a meaningful slice of the BOM premium by deleting the external northbridge and enables the line's first dual-core part and the RBox-coherent GPU.

**Negative / accepted costs.**
- We accept the **~$20–30/unit CPU BOM premium** versus commodity x86 and the **captive NRE** of the Goshawk tape-out and verification. Mitigation: aggressive on-die integration, and a planned mid-life **Zenith Slim / 120 GB Rookery** cost-reduction revision that we control.
- We accept a **third-party toolchain/middleware onboarding tax** relative to x86. Mitigation: fund a first-party SDK, compiler, and middleware-porting effort from the budget *not* consumed by an x86 emulation program.
- We accept **ongoing exposure to the Brightwater cost curve** on raw CPU BOM; we do not pretend Option A wins that line. We assert it loses the line and wins the product.

**Follow-on decisions triggered.**
- **RFC-611** (On-Die Memory Controller & Router Adoption for Goshawk) — the integration lever this ADR leans on for BOM recovery.
- Gloaming firmware scope: the three-image compat stack and network-updatable menu OS.
- Continued investment in the first-party Alpha toolchain and a middleware-porting program to blunt the dev-tool-maturity con of Option A.

---

## Dissent

**Recorded dissent, filed by the Finance-nominated board member and one systems architect (names withheld per board convention; positions recorded):**

*Dissent 1 (Finance).* "The record concedes Option A loses the per-unit CPU line by $20–30 and carries all NRE, in the middle of a declared margin war we did not start and cannot win on our opponent's terms. The rebuttal — that emulation and covenant write-off cost more — rests on a *forecast* of emulation difficulty and a *qualitative* valuation of the covenant, neither of which is a hard number the way BOM is. I accept the decision but record that if the emulation-cost forecast proves pessimistic, or if third-party studios defect to the commodity box over the toolchain tax, this ADR will read as engineering sentiment overriding the cost sheet. The margin war is measured quarterly; the covenant's value is asserted."

*Dissent 2 (Systems architect).* "I concur with staying on Alpha but dissent on the rejection of Option C without a funded prototype. A cut-down Osprey-class companion, in-package on the router, was scoped out on complexity grounds we estimated rather than measured. Native Gen6 back-compat on a dedicated Alpha companion, with x86 volume BOM for new titles, may have been the true optimum; we discarded it on a whiteboard. My dissent is procedural: the hybrid deserved a tape-out feasibility study, not a paragraph."

**Board response (attached to the record):** The chair (Vosburgh) acknowledges Dissent 1's asymmetry between measured BOM and forecast emulation cost, and directs that the emulation-cost estimate be re-scoped and countersigned before any future generation revisits Option B. On Dissent 2, the Board affirms that Option C's multiplicative toolchain, firmware, and cross-ISA coherency costs — and the finding that the companion Alpha does *not* escape custom NRE or the covenant — justify rejection without a tape-out, but records the procedural objection. Castellano notes for the firmware record that a two-CPU boot arbitration in Gloaming was the single scariest line in the entire scoping exercise, and that this weighed against C independent of BOM.

**Decision stands: custom Alpha (Goshawk) for Zenith. The spine continues.**
