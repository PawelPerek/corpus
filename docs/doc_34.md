# Meridian Errata Sheet — Osprey / KF3 / Noonlight

**Manifest entry:** #34
**Document class:** Errata sheet (silicon + firmware)
**Platform:** Halcyon Meridian (codename Antares), 6th generation, launched 2000
**Silicon covered:** HMS-6264 "Osprey" CPU · Kingfisher-3 (KF3 / HMS-V630) GPU · HMS-A64 "Plover" audio · HMS-D47 "Aperture" DVD drive · HSF "Noonlight" boot firmware
**Owner:** HES Validation, Meridian program
**Status:** Living document. Supersedes all per-stepping ERN memos. Rev 11, 2003-Q4.

---

## Preface

This sheet is the errata of record for every silicon and firmware defect confirmed on shipping Meridian hardware. It does not restate correct behavior — for that see the *HMS-6264 "Osprey" Programmer's Reference Manual*, the *Kingfisher-3 (KF3) Graphics Programming Guide*, the *Meridian Memory Map & MMIO Register Reference*, and the *HSF "Noonlight" Field-Updatable Firmware Specification*. Where an erratum touches running Gen4/Gen5 titles, the definitive back-compat behavior lives in *Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian*; this sheet only lists where the compat path is broken, not how it is supposed to work.

Per HES house rule ("the errata sheet is the product"), an erratum is not closed until either the silicon is fixed in a later stepping or a Noonlight workaround is shipped and verified. "Fixed" without a stepping or firmware version is not a valid state.

### Stepping legend

**Osprey (HMS-6264):**
- **A0/A1** — engineering samples, 0.18 µm, never retail.
- **B0** — first pilot, limited developer kits only.
- **C0** — launch retail stepping (2000), marked **HMS-6264C-600**, 600 MHz, 0.18 µm.
- **C1** — mid-life metal-fix retail stepping (2001), same mask family, same **-600** marking.
- **C2** — 0.15 µm optical shrink (Meridian revision B, 2002), marked **HMS-6264C2**; ships at the canonical 600 MHz base, with an internal 733 MHz option held OFF spec so that base-compat timing assumptions never change. Except where noted, C2 clears the metal-fixable C0/C1 bugs.

**KF3 (HMS-V630):** **V630-A** (launch) and **V630-B** (rev-B mainboard).
**Plover (HMS-A64):** single mask, microcode-revved via Noonlight.
**Aperture DVD (HMS-D47):** sled firmware **DF1.x**, mechanism unchanged across board revs.
**Noonlight (HSF v3):** field-flashable; fixes cite the earliest v3.x that carries them.

---

## 1. Osprey out-of-order core — ERR-600 series

Osprey is the first out-of-order Alpha in the line (see *Tradeoff Analysis: In-Order vs. Out-of-Order for the Sixth Generation (Sparrow→Osprey)* for why the 80-entry ROB and full register rename were accepted despite the validation cost). Every bug below is a direct consequence of that transition; none can occur on the in-order Sparrow it replaced.

### ERR-601 — Store-to-load forward across the 64 KB D-cache virtual-index alias
**Affected:** C0, C1. Fixed in C2.
**Repro:** The 64 KB, 2-way, virtually-indexed L1 D-cache indexes bits [15:6], which exceeds the 8 KB page and creates virtual aliases at 16 KB stride. A load that hits the store queue on physical address but lands in the *other* virtual set may take a stale forwarded value when the store is still in the 32-deep store queue and the load's virtual index differs by exactly 0x4000.
**Impact:** Silent data corruption in code that self-modifies display lists or double-buffers through two virtual mappings of one physical page — common in the aerie DMA staging idiom. One-in-millions; nondeterministic under OoO replay.
**Workaround:** Osprey PALcode (shipped Noonlight v3.1) forces D-cache virtual coloring on page allocation so no two live mappings of a physical page differ only in bit 14. The *Meridian Developer SDK & Programming Guide* aerie chapter documents the coloring allocator; hand-rolled page mappers must honor it.

### ERR-602 — Mispredicted-branch replay leaks a GX3 rename tag
**Affected:** B0, C0. Fixed in C1.
**Repro:** When the tournament predictor (local/global chooser) mispredicts a branch whose shadow contains a GX3 128-bit op still awaiting its second 64-bit half, the squash frees the destination physical register but not its paired half-tag in the GX free list. After ~2^16 such events the GX rename pool is exhausted and the machine stalls issue permanently.
**Impact:** Hang, not corruption. Reproduces on shader-heavy titles that branch inside vector inner loops; MTBF hours-to-days.
**Workaround:** C1 metal fix reclaims both half-tags atomically. On C0, PALcode installs a periodic GX free-list scrub on the 2 ms timer tick (Noonlight v3.0a); the scrub costs ~40 cycles and is invisible to titles.

### ERR-603 — Load-hit-store ordering violation at the HBI/3 split-transaction boundary
**Affected:** C0, C1, C2 (all). **Not fixable in silicon; architectural.**
**Repro:** HBI/3 is split-transaction: an address phase can retire before its data phase. Two loads to the same 128-bit line issued in program order may complete out of order across the split boundary if one hits L2 (256 KB, 8-way) and the other misses to DDR. Osprey's memory-ordering model permits this for normal (cacheable) space, but titles ported straight from in-order Sparrow assume the Gen5 total order.
**Impact:** Not a bug in Osprey — a bug in ported code. Manifests as flickering geometry when a fence was elided.
**Workaround:** Insert `MB` (memory barrier) between dependent loads that a Sparrow port relied on ordering implicitly. The *HBI Bus Family Protocol Reference (HBI/1–HBI/4)* transaction-phase table is normative. SDK 6.2 adds a porting lint that flags Sparrow-era fence-free sequences.

### ERR-604 — ROB deadlock when the 32 KB aerie prefetch DMA and a demand miss target the same DDR bank
**Affected:** C0. Fixed in C1.
**Repro:** An explicit aerie prefetch DMA and a demand L2 miss to the same DDR SDRAM bank (200 MHz, 128-bit) can each hold half of the two-entry bank-open credit. Under a full 80-entry ROB with the oldest instruction blocked on the demand miss, neither transaction makes progress; classic credit deadlock.
**Impact:** Full core hang within seconds on aerie-streaming engines.
**Workaround:** C1 adds a third bank credit reserved for demand traffic. On C0, the SDK aerie library serializes prefetch issue so no prefetch is outstanding to a bank with a pending demand miss (Noonlight-independent; library-side).

### ERR-605 — Tournament predictor global-history corruption on nested PALcode entry
**Affected:** B0, C0, C1. Fixed in C2.
**Repro:** A PALcode entry (trap/CALL_PAL) that itself takes a second trap before the global-history register is checkpointed leaves the 12-bit global history advanced by the aborted path. Subsequent user-mode prediction accuracy degrades measurably (~4–6% MPKI increase) until the history self-heals.
**Impact:** Performance only, no correctness issue. Worst on the back-compat trap window (Section 2), which is trap-dense by design.
**Workaround:** C2 checkpoints global history at PAL entry unconditionally. On earlier steppings the trap-window handlers (Noonlight v3.2) manually snapshot/restore the history MSR around re-entrant traps.

### ERR-606 — FP16 denormal flush disagreement between Osprey GX3 and KF3 Talon-TL
**Affected:** C0, C1, C2 (all) paired with V630-A/B.
**Repro:** GX3 packed FP16 flushes denormals to zero; KF3's Talon-TL hardware transform unit does not, so a vertex transformed on the CPU vs. the same vertex transformed on the GPU can differ by one ULP near zero. Titles that transform some meshes on GX3 and some on Talon-TL see seam cracks along the boundary.
**Impact:** Visible geometry seams; cosmetic but shipping-blocking for some titles.
**Workaround:** Pick one transform path per contiguous mesh. If mixing is required, enable Talon-TL denormal-flush mode via KF3 register `TL_FPCTL.DAZ` (see *Kingfisher-3 (KF3) Graphics Programming Guide*). No silicon fix planned — the two units are deliberately different pipelines.

---

## 2. Back-compat trap-window corner cases — ERR-620 series

The back-compat trap window catches HABI-1 syscalls and Gen4/Gen5 MMIO accesses (the legacy `0x0000_0000`–`0x1FFF_FFFF` low windows, preserved verbatim per the *Meridian Memory Map & MMIO Register Reference*) and re-vectors them to HLE handlers. These errata are the sharp edges; correct operation is documented in the *Gen6 Backward-Compatibility Deep-Dive*.

### ERR-621 — Trapped write to the Gen4 MMIO window at 0x1E00_0000 loses byte-enable when speculative
**Affected:** C0, C1. Fixed in C2.
**Repro:** A Gen4 title's sub-word store into the legacy GPU/audio/pad MMIO region at `0x1E00_0000` traps to the HLE handler. If the store was still speculative when the fault fired, Osprey re-presents the address but drops the HBI byte-enable mask to the handler, which then applies a full 32-bit write. Emulated 8-bit pad-latch and audio-key registers get their upper bytes clobbered.
**Impact:** Gen4 (Astra) titles: stuck audio voices, phantom pad input. Reproduces on any title that pokes single bytes into the old MMIO block.
**Workaround:** Noonlight v3.1 reconstructs the byte-enable from the faulting instruction's size field before the handler runs. C2 preserves the mask through the trap natively. Validate with the Kingfisher boot egg (Down + Select + both secondary buttons) to confirm the Sunrise-compat PALcode image is live before blaming the title.

### ERR-622 — HABI-1 syscall gate number aliasing above gate 191
**Affected:** All steppings (firmware defect, not silicon). Fixed in Noonlight v3.2.
**Repro:** HABI-1 froze syscall gates 0–191; HABI-2 added gates 192+. An Astra/Corona binary that (illegally, but shipped) passed garbage in the gate-number register with the high bit set would, on real Gen4/5 hardware, wrap harmlessly. The v3.0/v3.1 trap window masked only 8 bits and re-vectored such calls into the HABI-2 range, invoking a Gen6 syscall with Gen4 argument conventions.
**Impact:** Rare hard crash in a handful of late Corona titles that had this latent bug (benign on original hardware, fatal under HLE).
**Workaround:** Noonlight v3.2 masks the gate number to the frozen 0–191 range whenever the Sunrise/Daybreak compat image is active. The frozen gate map is normative in *HABI-1 → HABI-2 ABI Reference & Migration Guide*.

### ERR-623 — Nest-RAM alias window at 0x1F00_0000 not shadowed for Gen4 tight-loop code
**Affected:** C0. Firmware-mitigated all steppings.
**Repro:** Gen4 code executes display-list loops out of the 2 KB nest-RAM at its fixed alias `0x1F00_0000`. Osprey has no physical nest-RAM there (it has the 32 KB aerie elsewhere). The trap window must shadow the alias into aerie. On C0 the shadow was set write-through but not execute-coherent, so self-modified nest code ran stale after an I-cache fill.
**Impact:** Gen4 titles using self-modifying display lists (a documented Astra idiom) render garbage.
**Workaround:** Noonlight v3.1 marks the shadowed alias non-cacheable-execute and inserts an `IMB` on trap exit. Accept the perf hit — these are 1991 titles.

### ERR-624 — Double-fault when a trapped Gen5 MMIO access straddles the 0x1FFF_FFFF top-of-legacy boundary
**Affected:** C0, C1. Fixed in C2.
**Repro:** An unaligned Gen5 access whose bytes straddle `0x1FFF_FFFF`/`0x2000_0000` faults twice — once for the legacy decode, once for the high-memory decode — and the second fault arrives before the first handler checkpoints, tripping the re-entrant-trap history bug (ERR-605) and occasionally a machine-check.
**Impact:** Hang or MCHK on a small number of Corona titles doing unaligned DMA descriptor reads near the window top.
**Workaround:** C2 fixes ERR-605, which removes the cascade. On C0/C1, Noonlight v3.2 pads the legacy decode region so a straddling access faults only once. Cross-reference ERR-605.

---

## 3. GX3 SIMD edge cases — ERR-640 series

GX3 is the 128-bit fused SIMD unit (two 64-bit datapaths), additive over GX2/GX per the frozen opcode map in the *Alpha AXP Console Subset & GX SIMD Extension Reference*. Legacy GX/GX2 code must run unchanged; several errata are exactly where that guarantee frays.

### ERR-641 — Packed FP32 dot-product rounds the accumulator once, not per-lane
**Affected:** All Osprey steppings. **Documentation defect; behavior is now specified, not fixed.**
**Repro:** The GX3 4-wide FP32 dot-product (T&L lighting op) accumulates in a wide internal format and rounds once at the end, whereas the GX2 fixed-point 4×16 dot it supersedes rounded per add. Code that bit-matched GX2 results (e.g., a Corona lighting reference) diverges.
**Impact:** No visual defect; breaks bit-exact regression suites that were pinned to GX2.
**Workaround:** Re-baseline the reference against GX3. The single-round behavior is faster and more accurate and is now the specified behavior; do not expect GX2 bit-parity. Documented in the Osprey PRM GX3 chapter.

### ERR-642 — GX2 saturating add executed on GX3 mis-saturates the high 64-bit lane after a datapath-fuse stall
**Affected:** C0. Fixed in C1.
**Repro:** When a legacy GX2 64-bit saturating add issues in the cycle the two 64-bit datapaths are being fused for a following 128-bit GX3 op, the saturation logic for the high lane samples the wrong carry, saturating to the wrong bound.
**Impact:** Breaks the additive-compatibility guarantee for GX2 code — rare, but a correctness bug in exactly the case the ISA promises safe. Audio mixdown and old geometry-assist code affected.
**Workaround:** C1 gates saturation off the fuse state correctly. On C0, the compiler (SDK 6.1) inserts a one-cycle separation between a GX2 saturating op and any following 128-bit GX3 op. Hand assembly must add a `BIS r31,r31,r31` spacer.

### ERR-643 — Aerie prefetch of a GX3 vector spanning two cache lines drops the trailing 64 bits
**Affected:** C0, C1. Fixed in C2.
**Repro:** An aerie explicit-prefetch DMA of a 128-bit GX3 operand that is 16-byte-aligned but line-split (crosses a 64-byte L1 line) fetches only the leading line into aerie; the trailing 8 bytes read stale.
**Impact:** Corrupt vector loads in tightly prefetched inner loops; silent.
**Workaround:** Align GX3 vectors that will be aerie-prefetched to 16 bytes *and* keep them within one 64-byte line (natural for a 16-byte type in a 64-byte line — the bug is a DMA-engine off-by-one on the split case). C2 fixes the DMA descriptor walk. SDK aerie allocator over-aligns to 64 bytes as a belt-and-suspenders mitigation.

---

## 4. KF3 graphics — T&L and multitexture — ERR-660 series

KF3 (HMS-V630) directly succeeds KF2 and retains KF2's 2D/blit and KF1's sprite pipelines in silicon for two-generations-back back-compat. Its new surfaces — the Talon-TL hardware transform unit, 2-tex/pass multitexture, and cube maps — carry most of the graphics errata. Full register semantics are in the *Kingfisher-3 (KF3) Graphics Programming Guide*.

### ERR-661 — Multitexture second-stage LOD bias ignored when both stages sample the same texture
**Affected:** V630-A. Fixed in V630-B.
**Repro:** With 2 tex/pass enabled and both texture stages bound to the same texture object (a common detail-mapping trick), stage 1's LOD bias register is loaded but stage 0's value is used for both, because the two stages share one LOD latch on V630-A.
**Impact:** Detail maps shimmer / mip incorrectly. Cosmetic, widespread on titles using self-detail multitexture.
**Workaround:** Bind two distinct texture objects that alias the same texel data with independent LOD state, or apply the bias in the combiner. V630-B splits the LOD latch. No firmware component.

### ERR-662 — Talon-TL clip-guardband overflow drops triangles with a vertex beyond ±4× viewport
**Affected:** V630-A, V630-B (all). Architectural guardband limit.
**Repro:** Talon-TL's screen-space guardband is ±4× the viewport extent in a 12.4 fixed-point coordinate. A triangle with one vertex projected beyond that range wraps the guardband coordinate and is either dropped or drawn as a full-screen shard.
**Impact:** Near-plane geometry (large polys with a vertex close behind the eye) flickers or splashes. Reproduces at wide FOV.
**Workaround:** Enable near-plane clipping in Talon-TL (`TL_CLIPCTL.NEARCLIP`), or pre-clip large polys in GX3 before handing vertices to the transform unit. This is the same guardband philosophy as KF2; the *KF3 Graphics Programming Guide* clip chapter gives the exact fixed-point range.

### ERR-663 — Per-pixel fog applied before alpha blend on the KF2 fallback path
**Affected:** V630-A, V630-B (all).
**Repro:** When a title runs the KF2-compatible 2D/blit fallback (used by back-compat and by some Gen6 2D overlays), per-pixel fog — a KF3-native feature — is erroneously left enabled in the pipe and applies to fallback fragments before blend, tinting 2D overlays.
**Impact:** Corona (Gen5) titles running under back-compat, and Gen6 HUD overlays drawn via the fallback path, get fogged incorrectly.
**Workaround:** Explicitly clear `PIX_FOGEN` when selecting the KF2 fallback pipe. Noonlight v3.1 clears it in the back-compat GPU-state prologue so Gen5 titles are safe without patching; Gen6 titles using the fallback for overlays must clear it themselves.

### ERR-664 — Cube-map face seam on the +X/−X boundary at 32 MB VRAM pressure
**Affected:** V630-A. Mitigated V630-B.
**Repro:** Under VRAM pressure near the 32 MB DDR limit, the cube-map face-selection unit can evict the +X face's edge texels while sampling across the +X/−X seam, sampling a wrong-face texel for one column.
**Impact:** A one-pixel seam on reflective cube-mapped surfaces when VRAM is nearly full. Rare.
**Workaround:** Reserve edge texels (border-texel replication) on cube faces, or drop one mip to relieve VRAM pressure. V630-B enlarges the face-edge cache. Note the 128-bit / 5.3 GB/s GPU bus is not the bottleneck here — this is a cache-eviction race, not bandwidth.

### ERR-665 — Talon-TL vertex throughput collapses when fed from HBI/3 split-read misses
**Affected:** V630-A, V630-B (all), interacting with Osprey C0/C1.
**Repro:** When Talon-TL pulls index/vertex data over HBI/3 and the reads miss L2 into DDR under split-transaction, the ~25 M tri/s peak collapses to a fraction because Talon-TL stalls in-order on each split-read completion.
**Impact:** Severe (2–4×) geometry throughput loss on cache-cold vertex streams.
**Workaround:** Stage vertex data through the 32 KB aerie with explicit prefetch (SDK geometry patterns), keeping Talon-TL fed from on-die memory. This is the intended Gen6 geometry idiom; see the *Meridian Developer SDK & Programming Guide*. Interacts with ERR-604 — do not prefetch and demand-miss the same DDR bank on C0.

---

## 5. Aperture DVD, region, and Noonlight firmware — ERR-680 series

The Aperture drive (HMS-D47) reads 4.7 GB DVD-ROM at 11 MB/s (8×), is region-coded, and reads Gen5 Halo-MO discs through a dual-pickup sled for back-compat. Noonlight (HSF v3, 2 MB flash) is field-updatable — the line's first — which makes several of these fixable in the field.

### ERR-681 — Region-code compare reads uninitialized flash byte after a failed Noonlight update
**Affected:** Noonlight v3.0 only. Fixed v3.0a.
**Repro:** If a field flash is interrupted (power loss) during the region-descriptor block rewrite, the region byte in the 2 MB flash is left at 0xFF. The v3.0 region compare treats 0xFF as "region-free" and plays out-of-region discs.
**Impact:** Region enforcement silently disabled after a botched update. A compliance defect, not a crash.
**Workaround:** v3.0a validates the region block CRC and refuses to boot to the disc channel if it fails, forcing a re-flash. The dual-image flash layout (see *HSF "Noonlight" Field-Updatable Firmware Specification*) means the recovery image always re-flashes cleanly. Zenith's *Zenith Errata Sheet (Goshawk/KF4/Gloaming)* carries the descendant of this fix in Gloaming.

### ERR-682 — Dual-pickup sled selects the DVD pickup for a Halo-MO disc after a warm reset
**Affected:** Sled firmware DF1.0, DF1.1. Fixed DF1.2 (shipped with Noonlight v3.2).
**Repro:** The dual-pickup sled must select the MO pickup for Gen5 Halo-MO discs and the red-laser pickup for DVD. After a warm reset with a Halo-MO disc already loaded, DF1.0/1.1 default to the DVD pickup and report a dirty/unreadable disc.
**Impact:** Corona (Gen5) back-compat titles fail to read after a soft reset; power-cycle clears it. High RMA-desk call volume.
**Workaround:** DF1.2 re-runs disc-type discrimination on every reset, not just cold insert. This is the same sled discrimination logic the *Gen6 Backward-Compatibility Deep-Dive* relies on; a mis-selected pickup is the single most common false "bad back-compat" report.

### ERR-683 — 8× DVD read-error retry storm starves the Plover ARAM DMA
**Affected:** Sled DF1.0–DF1.2 with Plover HMS-A64.
**Repro:** A marginal DVD sector at 8× triggers an aggressive read-retry loop that saturates HBI/3, and because Plover streams samples over the same bus into its 2 MB ARAM, audio underruns during the retry storm.
**Impact:** Audio dropouts / looping during DVD streaming from a marginal disc. Not a data-integrity issue.
**Workaround:** Noonlight v3.3 caps DVD retry burst length and interleaves Plover ARAM refill with elevated priority. Titles can also raise the Plover streaming watermark (see *Plover / Plover-2 Programmable Audio DSP Manual*). The 11 MB/s drive has ample headroom over the audio budget when retries are bounded.

### ERR-684 — Acorn memory-card hot-remove during write corrupts the HPort/3 FIFO
**Affected:** All board revs; firmware-mitigated.
**Repro:** Pulling the 8 MB Acorn flash card mid-write leaves the HPort/3 (USB-derived, 12 Mb/s) serial FIFO in a half-framed state; because HPort/3 still speaks HPort/2 framing for old pads, the stuck frame can also wedge a legacy pad enumerated behind it.
**Impact:** Save corruption on the card plus, occasionally, a dead controller port until reset.
**Workaround:** Noonlight v3.1 adds an HPort/3 FIFO flush + re-enumerate on card-removal interrupt. Titles must honor the "card busy" status before declaring a save complete — the SDK save API does this; direct HPort pokers must not.

### ERR-685 — Noonlight compat-image loader picks Sunrise when a hybrid disc presents both Gen4 and Gen5 signatures
**Affected:** Noonlight v3.0–v3.2. Fixed v3.3.
**Repro:** A small number of Corona titles shipped with a legacy Astra signature block still present in the disc header. The compat-image loader scans lowest-gen-first and loads the **Sunrise-compat** PALcode (Gen4) instead of **Daybreak-compat** (Gen5), so a Gen5 title runs under the Gen4 back-compat layer and immediately faults on Gen5 MMIO it expects to exist.
**Impact:** Affected Corona titles fail to boot under back-compat.
**Workaround:** v3.3 scans highest-gen-first and prefers the Daybreak image when both signatures are present. Confirm the correct image is live with the Kingfisher egg: booting the title should draw the **Gen5** kingfisher (Daybreak), not the Gen4 one. A wrong-gen kingfisher is the canonical tell, as noted across the back-compat manuals.

---

## Appendix A — Errata cross-reference by subsystem

| ERR | Subsystem | Worst affected stepping | Closed by |
|-----|-----------|-------------------------|-----------|
| 601 | Osprey D-cache alias | C0/C1 | C2 + Noonlight v3.1 |
| 602 | GX3 rename leak | B0/C0 | C1 (+ v3.0a scrub) |
| 603 | HBI/3 ordering | all | code fence (architectural) |
| 604 | Aerie/DDR deadlock | C0 | C1 + SDK |
| 605 | Predictor history | B0–C1 | C2 (+ v3.2) |
| 606 | FP16 DAZ mismatch | all | KF3 DAZ mode |
| 621 | Trap byte-enable | C0/C1 | C2 + v3.1 |
| 622 | HABI-1 gate alias | firmware | v3.2 |
| 623 | Nest alias shadow | C0 | v3.1 |
| 624 | Legacy-boundary double-fault | C0/C1 | C2 + v3.2 |
| 641 | GX3 dot rounding | all | re-baseline (spec) |
| 642 | GX2 saturate on fuse | C0 | C1 + SDK spacer |
| 643 | Aerie line-split DMA | C0/C1 | C2 + SDK align |
| 661 | Multitex LOD latch | V630-A | V630-B |
| 662 | Talon-TL guardband | all | near-clip / pre-clip |
| 663 | Fallback fog | all | clear PIX_FOGEN (+ v3.1) |
| 664 | Cube-map seam | V630-A | V630-B + border texels |
| 665 | Talon-TL split-read stall | all | aerie staging |
| 681 | Region byte 0xFF | v3.0 | v3.0a |
| 682 | Sled pickup select | DF1.0/1.1 | DF1.2 (v3.2) |
| 683 | Retry-storm audio starve | DF1.x | v3.3 |
| 684 | Acorn hot-remove FIFO | all | v3.1 + SDK |
| 685 | Compat-image mis-select | v3.0–v3.2 | v3.3 |

## Appendix B — Steppings safe for mastering

For final-master validation, HES certifies against the **worst** shipping stepping, not the best. As of Rev 11 the certification floor is **Osprey C0 + KF3 V630-A + Noonlight v3.3 + sled DF1.2**: any title that passes on that combination is guaranteed on C1/C2 and V630-B. Titles that rely on a C2-only silicon fix (601, 605, 621, 624, 643) must instead route around the bug in software per the workarounds above; HES will not certify a master that requires C2 silicon, because the C0/C1 install base is permanent and field-un-upgradeable (only firmware is field-flashable, not the die).

Anything found after this revision goes to the *Zenith Errata Sheet (Goshawk/KF4/Gloaming)* if it also reproduces on the Osprey-derived Goshawk core; Osprey-only additions append here.

*— HES Validation, Meridian program. The errata sheet is the product.*
