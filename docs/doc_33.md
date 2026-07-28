# Manifest #33 — Astra & Corona Consolidated Errata Sheet

**Document class:** Errata sheet (⇄ cross-generational, G4/G5)
**Covers:** Astra (Vega) — HMS-1064 "Larke", Kingfisher-1 (KF1 / HMS-V210), Sanderling (HMS-A08), Talon cart, HPort/1, HSF "Sunrise" · Corona (Rigel) — HMS-5164 "Sparrow", Kingfisher-2 (KF2 / HMS-V520), Sanderling-2 (HMS-A16), Halo-MO (HMS-D54), Talon-2 slot, HPort/2, HSF "Daybreak"
**Revision:** 7.1 — supersedes 7.0. Sealed against Canon Bible Rev 1.0.
**Owner:** HES Silicon Validation, Hudson.

This sheet consolidates the two shipped in-order generations into one document because their bug classes rhyme (GX/GX2 datapath, write-through L1, HBI legacy decode) and because Corona must run Astra titles, so Astra errata are live hazards on Corona hardware. Meridian (Osprey/KF3) errata are OUT of scope — see **"Meridian Errata Sheet (Osprey/KF3/Noonlight)"**. Register names, gate numbers, and window bases are as defined in **"Astra Memory Map & MMIO Register Reference"**, **"Corona Memory Map & MMIO Register Reference"**, and **"HBI Bus Family Protocol Reference (HBI/1–HBI/4)"**; opcode encodings are per **"Alpha AXP Console Subset & GX SIMD Extension Reference"**.

## Conventions

**Stepping legend.**
Larke: **A0** (1991 launch mask), **A1** (1992 metal-only respin), **A2** (1993, Astra Slim single-chip glue, marked HMS-1064A-66 rev A2).
Sparrow: **B0** (1996 launch), **B1** (1997 metal respin), **B2** (1998, Corona Duo, integrated MO controller).
KF1: **V210 r0/r1**. KF2: **V520 r0/r1/r2**.

**Severity:** CRIT (data loss / hang / corruption reachable from unprivileged code) · MAJ (visible defect, deterministic) · MIN (cosmetic / rare / bounded) · DOC (silicon is as-designed, documentation was wrong).

**Fixed-in** cites the first stepping where the defect is absent in silicon. "WA-firmware" means Sunrise/Daybreak works around it in PALcode with no silicon change.

---

## SECTION A — HMS-1064 "Larke" (G4 CPU) · ERR-100 block

### ERR-101 — GX packed MAC accumulator not flushed on trap replay · CRIT
**Affected:** A0, A1. **Fixed-in:** A2.
**Repro:** Issue a `GXMAC.16` (packed 16-bit multiply-accumulate) into the GX accumulator, then take a synchronous trap (DTB miss, arithmetic) within the shadow of the co-issued integer slot before the MAC retires. On trap return the pipe replays the MAC but the 40-bit wide accumulator staging latch is NOT re-cleared, so the replayed MAC adds into stale partials.
**Impact:** Silent ±1 to ±3 LSB error on the accumulated lane. Deterministic per trap alignment; invisible without golden compare. Hit hardest by display-list transform loops that fault on nest-RAM alias boundaries.
**Workaround:** Software must not leave a live GX accumulate spanning a potential trap. Bracket MAC runs with `GXFLUSH` (encoded as `MISC/0x81`) or disable DTB-missable loads inside the accumulate window by pre-touching the nest-RAM page. Sunrise v1.2+ marks the nest-RAM alias non-faulting for the display-list heap, which removes the common trigger. See "…GX SIMD Extension Reference," §GX.4.

### ERR-102 — Write-through D-cache drops the second store of a co-issued store pair · CRIT
**Affected:** A0. **Fixed-in:** A1 (metal).
**Repro:** Dual-issue two integer stores to the same 32-byte D-cache line in one cycle where both hit the write-through buffer while the buffer is draining a prior fast-page-mode burst to HBI/1. The write-buffer arbiter grants the older store and **silently retires** the younger without allocating a buffer entry.
**Impact:** Lost store. Main RAM stale by one word. Highest incidence under back-to-back MMIO-adjacent writes at 66 MB/s bus saturation.
**Workaround:** Insert an `MB` (memory barrier) between adjacent stores targeting the same line, or space stores to distinct lines. Astra SDK's `hbi_store2()` macro was reissued (SDK 1.1) to emit the barrier automatically. Note this reproduces when a Corona runs Astra code — Daybreak's Sunrise-in-a-box does NOT patch title binaries, so the barrier must be in the shipped Astra image; A0 Astra titles are unaffected only because the store buffer on Sparrow is deeper (see ERR-503 contrast).

### ERR-103 — I-cache not invalidated by nest-RAM DMA rewrite · MAJ
**Affected:** A0, A1, A2 (all — as-designed hazard, documented late). **Fixed-in:** none (DOC/architectural).
**Repro:** Larke has no coherent path between the KF1/audio DMA engines writing the `0x1F00_0000` nest-RAM alias and the 8 KB direct-mapped I-cache. Self-modifying display lists that overlay code into nest-RAM and jump to it execute stale I-cache lines.
**Impact:** Wrong code executed; typically a hang or garbage blit. Intermittent — depends on I-cache line residency.
**Workaround:** Execute `IMB` (I-stream memory barrier, PALcode gate 0x86) after any DMA into an executable nest-RAM region. Reclassified DOC in Rev 6.0: the "no-L2, write-through, non-coherent I-side" model is correct EV4-heritage behavior and is now called out in "HMS-1064 'Larke' Programmer's Reference Manual" §4.7.

### ERR-104 — Saturating-add flag (GX `SADD`) reports UNsaturated on exact-max result · MIN
**Affected:** A0, A1. **Fixed-in:** A2.
**Repro:** `GXSADD.16` producing exactly `0x7FFF` (positive max) by a sum that lands on the boundary without exceeding it sets the sticky saturation flag `GXSR[SAT]` = 0, but a sum of `0x8000+` correctly sets it. Boundary-exact is misreported.
**Impact:** Audio limiter and clamp routines that branch on `GXSR[SAT]` mis-detect the exact-peak sample. Inaudible in practice (one sample, correct value emitted); flag only.
**Workaround:** Treat `result == 0x7FFF` as saturated in software rather than trusting the flag. Low priority; most callers never read the flag.

### ERR-105 — PALcode boot-lock re-arms on warm reset, corrupting Kingfisher-egg vector · MIN
**Affected:** A0. **Fixed-in:** A1 (metal) + Sunrise v1.1 (belt-and-suspenders).
**Repro:** Warm reset (Reset line pulsed without power cycle) while the boot-locked PALcode image is mid-swap re-asserts the lock latch one cycle early, leaving the reset vector pointing into the half-swapped image. The **Kingfisher easter-egg** handler (Down+Select+both secondary buttons) is the usual first casualty because its dispatch lives adjacent to the swap window.
**Impact:** Warm-reset boot may hang before splash ~1 in 400 resets on A0. Cold boot always clean.
**Workaround:** Sunrise v1.1 forces a full re-lock quiesce (16-cycle stall) before honoring the reset vector. The egg is the canonical liveness probe for this — if the kingfisher draws, the PALcode swap completed. Back-compat manuals reuse this exact diagnostic; see "Gen6 Backward-Compatibility Deep-Dive…".

---

## SECTION B — Kingfisher-1 (KF1 / HMS-V210) · ERR-120 block

### ERR-121 — 129th sprite on a scanline steals the line-buffer wrap slot · MAJ
**Affected:** V210 r0, r1 (all). **Fixed-in:** none (hard limit, DOC).
**Repro:** KF1 is speced for 128 sprites/line into the 4 KB on-chip line buffer. Programming a 129th active sprite on one scanline does not drop it — it aliases into the buffer's wrap slot and overwrites sprite #1's rightmost tile.
**Impact:** Left-edge sprite corruption when the per-line budget is exceeded. Deterministic.
**Workaround:** Enforce the 128/line cap in the display-list builder. KF1 raises `V210_STAT[OVR]` when the 129th is latched; poll it during authoring. Documented as a limit, not a bug, in "Kingfisher-1 (KF1) Graphics Programming Guide" §3.

### ERR-122 — Affine texture quad drops LSB of V coordinate at UMA bank cross · MAJ
**Affected:** V210 r0. **Fixed-in:** V210 r1.
**Repro:** An affine-mapped quad whose texture fetch walk crosses a fast-page-mode DRAM bank boundary (every 512 bytes of the 2 MB UMA) truncates the V texel coordinate LSB for the first texel of the new page, because the page-open stall clobbers the interpolator's carry latch.
**Impact:** One-texel vertical shear seam at bank boundaries on rotated/scaled sprites. Cosmetic but visible on gradients.
**Workaround:** Align texture bases to 512-byte pages so the walk stays intra-page per span, or pad textures to avoid mid-span crossings. KF1 authoring tool `kf1pack -align512` added in Astra SDK 1.2.

### ERR-123 — Palette write during active display latches on wrong 15-bit RGB entry · MIN
**Affected:** V210 r0, r1. **Fixed-in:** none (WA-firmware).
**Repro:** CPU writes to the 4096-entry palette CLUT (sourced from 15-bit RGB) during active scanout — not vblank — occasionally land in entry N+1 instead of N because the CLUT write port and scanout read port share an address latch with no write-priority arbitration.
**Impact:** Single wrong palette entry flickers for one frame if palette is animated outside vblank.
**Workaround:** Restrict CLUT writes to the vblank window (`V210_STAT[VB]` = 1). Sunrise's display-list DMA scheduler defers queued palette writes to vblank automatically for titles that use the ROM helper.

---

## SECTION C — Sanderling / Talon / HPort/1 (G4 subsystems) · ERR-140 block

### ERR-141 — Sanderling ADPCM voice underflow clicks when sample cache thrashes · MIN
**Affected:** HMS-A08 (all Astra). **Fixed-in:** none (WA-software).
**Repro:** With all 8 PCM/ADPCM voices active at 32 kHz and streaming from main RAM, the 2 KB sample cache miss rate exceeds the HBI/1 refill budget (66 MB/s shared with KF1 and CPU). A starved voice replays its last decoded nibble, producing a click.
**Impact:** Audible click under simultaneous heavy KF1 blitting + 8 voices. Bounded to contention spikes.
**Workaround:** Cap simultaneous streaming voices to 6 when KF1 fill exceeds ~24 Mpixel/s, or resident-load hot samples into the 2 KB cache. ADSR release masks most events. See "Sanderling & Sanderling-2 Audio DSP Manual" §2.

### ERR-142 — Talon cart at 0x0800_0000 mis-reads first word after cold insert until one dummy fetch · MIN
**Affected:** All Astra boards; worse on A2 (Astra Slim glue). **Fixed-in:** none (WA-firmware).
**Repro:** The mask-ROM Talon cart, memory-mapped at `0x0800_0000` with zero-latency execute-in-place at 8 MB/s, presents undefined data on the very first read after a cold insert because the cart-edge transceiver's output enable settles one HBI/1 cycle late. Subsequent reads are clean.
**Impact:** If the boot loader reads the cart header word 0 before the transceiver settles, cart-detect can misfire.
**Workaround:** Sunrise issues a throwaway dummy fetch of `0x0800_0000` and discards it before validating the header magic. The battery-SRAM save region is unaffected (never read at t=0). This is the G4-side finding referenced by "Field-Failure Postmortem: Corona Halo-MO Sled Wear & Gen4-Cart Contact Corrosion" — corroded cart edge contacts widen the settle window and turn this MIN into a hard detect failure on aged carts.

### ERR-143 — HPort/1 synchronous-serial pad poll drops a frame if issued in the same cycle as KF1 DMA grant · MIN
**Affected:** All Astra. **Fixed-in:** none (WA-firmware).
**Repro:** An HPort/1 controller poll (HC-1 "Merlin pad") that collides with a KF1 DMA bus grant on HBI/1 loses arbitration and returns the previous frame's button state.
**Impact:** One-frame input latency spike, ~1 in 1000 polls under heavy blit. Not perceptible in practice.
**Workaround:** Poll pads during vblank when KF1 is idle. SDK input helper does this by default.

---

## SECTION D — HMS-5164 "Sparrow" (G5 CPU) · ERR-500 block

### ERR-501 — GX2 4×16 dot-product rounds toward zero instead of nearest on tie · MAJ
**Affected:** B0, B1. **Fixed-in:** B2.
**Repro:** The GX2 fixed-point 4×16 dot-product (the lighting primitive `GX2DOT.16`) uses round-toward-zero on exact-half ties instead of the round-to-nearest-even the "…GX SIMD Extension Reference" §GX2.6 specifies. Reproduces on any dot whose 40-bit intermediate lands on a `.5` boundary at the programmed shift.
**Impact:** ≤1 LSB bias on per-vertex lighting, cumulative over long GX2 geometry-assist runs feeding HBI/2; can produce a slow luminance drift across a mesh. Golden-image diffs flagged it.
**Workaround:** Add a `+0.5 LSB` bias constant before the shift, or on B0/B1 use the scalar FP path for lighting where determinism matters. Corona SDK's `gx2_light()` inline switched to the bias form in SDK 2.0. Note back-compat: this does NOT affect Astra GX (16-bit integer MAC has no fractional shift), so Astra titles running under Daybreak are immune.

### ERR-502 — Scache (96 KB, 3-way) victim buffer aliases on nest-2 DMA writeback · CRIT
**Affected:** B0. **Fixed-in:** B1.
**Repro:** When the 16 KB nest-2 scratchpad DMA engine writes back to a main-RAM line that is simultaneously being evicted from the 3-way on-die Scache, the Scache victim buffer and the nest-2 DMA both target the same HBI/2 write slot; the victim buffer's tag compare uses a stale way-select, so the WRONG cached line can be written back over the DMA'd data.
**Impact:** Data corruption of a 32-byte line when nest-2 GPU-DMA overlaps a Scache eviction to the same page. Rare but silent and non-recoverable.
**Workaround:** Serialize nest-2 writeback DMA against Scache eviction by draining the write buffer (`MB`) before arming a nest-2→main DMA that targets recently-touched pages, or place nest-2 DMA staging buffers in a page range excluded from the Scache (uncached window). Daybreak's DMA library added the barrier. Detailed in "HMS-5164 'Sparrow' Programmer's Reference Manual" §5.3, erratum note.

### ERR-503 — Quad-issue store buffer accepts 5th store, silently coalescing two to one address · CRIT
**Affected:** B0, B1. **Fixed-in:** B2.
**Repro:** Sparrow's four-wide in-order pipe can present up to four stores plus a retiring fifth to the store buffer in a window. When the 4-deep store buffer is full and a fifth store to an address matching an in-flight entry arrives, the buffer coalesces them but uses the NEWER data with the OLDER byte-enable mask, dropping bytes that differ in enable.
**Impact:** Partial-word store loss under maximal store pressure (memcpy-style unrolled loops hitting MMIO-adjacent ranges). Deterministic given exact issue alignment.
**Workaround:** Break store bursts with `MB` every 4 stores when byte-enables vary, or align stores to full words. This is the Sparrow analogue of Astra's ERR-102; the deeper buffer changes the trigger from 2 to 5 stores but the class is identical. Compiler `-mstore-barrier` (Corona toolchain 2.1) inserts the fence.

### ERR-504 — Geometry-assist vertex FIFO to HBI/2 wraps one entry early on 200 MHz boundary · MAJ
**Affected:** B0. **Fixed-in:** B1.
**Repro:** In geometry-assist mode, GX2 feeds transformed vertices straight into HBI/2 via a 32-entry FIFO. At the full 200 MHz core clock with HBI/2 at 66 MHz (3:1 crossing), the FIFO's gray-coded write pointer is sampled one CDC cycle early under worst-case fill, reporting full at 31 entries and dropping vertex 32.
**Impact:** Occasional single dropped triangle vertex → one malformed/degenerate triangle per heavy geometry burst. Cosmetic flicker.
**Workaround:** Program the FIFO high-water to 30 (`GX2_FIFO_CTL[HWM]=30`) so software never presents the 32nd concurrently. Corona SDK default changed in 2.0.

### ERR-505 — Sunrise-in-a-box compat PALcode mis-vectors an Astra HABI-1 gate under Daybreak · MAJ
**Affected:** Daybreak v2.0, v2.1; independent of Sparrow stepping. **Fixed-in:** Daybreak v2.2 (WA-firmware).
**Repro:** When a Gen4 Talon cart boots on Corona, the "Sunrise-in-a-box" compat PALcode swaps in to honor HABI-1. Gate number 0x2C (an Astra-era timer syscall) was re-vectored to the wrong Daybreak handler because the compat table off-by-one skipped a reserved slot, so Astra titles calling gate 0x2C got the HABI-2 audio gate instead.
**Impact:** A handful of Astra titles hang or mis-time on Corona back-compat. HABI-1 is a strict subset of HABI-2 and MUST be honored verbatim per "HABI-1 → HABI-2 ABI Reference & Migration Guide"; this violated that contract.
**Workaround:** Daybreak v2.2 corrects the compat gate table. Kingfisher-egg still draws (PALcode swap itself was fine), so the egg is NOT a sufficient compat-liveness test for gate-table correctness — added caveat in "HSF 'Daybreak' Boot ROM & System Software Specification" §7.

---

## SECTION E — Kingfisher-2 (KF2 / HMS-V520) · ERR-520 block

### ERR-521 — Z-buffer read-modify-write races bilinear texel fetch on 32-bit VRAM window · CRIT
**Affected:** V520 r0, r1. **Fixed-in:** V520 r2.
**Repro:** KF2's Z-buffer RMW and the bilinear texture unit both arbitrate the 4 MB RDRAM-class VRAM over the single 32-bit window. When a perspective-correct triangle does a Z-test RMW in the same VRAM page cycle as a bilinear 4-texel gather, the Z write can be issued with the texel unit's row address still open, writing depth to the wrong pixel.
**Impact:** Sparse depth-buffer corruption → single-pixel z-fighting speckles under simultaneous bilinear + dense overdraw. Non-deterministic.
**Workaround:** Enable the VRAM arbiter's "Z-serialize" mode (`V520_ARB[ZSER]=1`), costing ~4% fill throughput (150→~144 Mpixel/s), or disable bilinear on depth-heavy passes. r2 fixes the arbiter; leave ZSER off on r2. See "Kingfisher-2 (KF2) Graphics Programming Guide" §6.

### ERR-522 — Fog blend uses pre-alpha color when alpha-blend and fog both enabled · MAJ
**Affected:** V520 r0. **Fixed-in:** V520 r1.
**Repro:** With hardware alpha-blend and per-vertex fog both enabled on a triangle, the fixed-function pipe applies fog to the SOURCE color before the alpha blend rather than after, inverting the documented order.
**Impact:** Fogged transparent surfaces (glass, water) render too bright at distance. Deterministic, visible.
**Workaround:** On r0, pre-darken source vertex colors by the fog factor in GX2 geometry, or disable one of the two features on the affected pass. r1 corrects blend/fog ordering.

### ERR-523 — KF1-fallback sprite path ignores 128/line cap check, re-exposing ERR-121 · MIN
**Affected:** V520 r0, r1, r2. **Fixed-in:** none (inherited; WA-software).
**Repro:** KF2 retains KF1's sprite/blit path as a 2D fallback for Astra back-compat. That path reuses the V210 line-buffer logic and therefore inherits ERR-121 (129th sprite aliases sprite #1), but the KF2 fallback does NOT raise the `OVR` status bit KF1 r1 provided.
**Impact:** Astra titles that (incorrectly) exceed 128 sprites/line show the same left-edge corruption on Corona back-compat, with no status flag to catch it.
**Workaround:** None in silicon. The 128/line cap is a fixed KF1 limit; well-formed Astra titles never trip it. Documented in the KF2 guide's back-compat appendix and cross-linked from "Gen6 Backward-Compatibility Deep-Dive…" (Meridian inherits the same fallback silicon).

---

## SECTION F — Halo-MO drive (HMS-D54) timing errata · ERR-540 block

### ERR-541 — Sustained read collapses to seek-thrash when block-queue depth < 2 · MAJ
**Affected:** HMS-D54 on Corona B0/B1 mainboards (discrete MO controller). **Fixed-in:** B2 (Corona Duo integrated controller) partially; WA-firmware otherwise.
**Repro:** The 540 MB Halo-MO disc sustains 1.4 MB/s only with the read-ahead queue kept ≥2 blocks deep. If the title's streaming loop lets the queue drain to a single outstanding request, the sled re-seeks (~200 ms) between blocks instead of tracking, collapsing effective throughput to ~0.3 MB/s.
**Impact:** Streaming stalls, audio/video hitches on MO-fed content when the DMA loop is starved by CPU work.
**Workaround:** Keep ≥2 (prefer 4) MO read requests queued; double-buffer into ARAM/main RAM. Corona SDK's MO streaming layer enforces depth-4. The Corona Duo integrated controller adds a 64 KB prefetch FIFO that hides single-block drains; see "Corona Developer SDK & Programming Guide" §MO and "…Halo-MO Sled Wear…" postmortem for the wear angle (thrash accelerates sled wear — the two errata compound).

### ERR-542 — Seek settle reports READY ~3 ms early after a long full-stroke seek · MAJ
**Affected:** HMS-D54 all; Daybreak v2.0–v2.2. **Fixed-in:** Daybreak v2.3 (Corona Duo, WA-firmware).
**Repro:** After a full-stroke seek (inner↔outer, worst-case ~200 ms), the drive asserts `D54_STAT[RDY]` about 3 ms before the servo has fully settled. A read issued immediately returns a soft ECC error ~5% of the time.
**Impact:** Spurious retry, added latency; rarely an uncorrectable if the disc is also marginal.
**Workaround:** Daybreak v2.3 inserts a 4 ms guard delay after any seek exceeding 120 ms before honoring RDY. Pre-v2.3 titles should add their own post-seek settle in the streaming layer.

### ERR-543 — MO write-verify pass corrupts save if power browns out mid-verify · MIN
**Affected:** HMS-D54 all. **Fixed-in:** none (WA-firmware).
**Repro:** Halo-MO save writes do a write-then-verify. A brownout during the verify window (magneto-optical head hot, ~40 ms) can leave the block in a half-erased thermal state that reads back as neither old nor new data.
**Impact:** Rare save corruption on power loss during save. Bounded to the active block.
**Workaround:** Daybreak writes saves as A/B ping-pong with a commit flag written last; a half-erased block is detected by flag mismatch and the prior good copy is used. Never single-buffer MO saves.

---

## SECTION G — Talon-2 cart slot & cross-gen back-compat · ERR-560 block

### ERR-561 — Talon-2 slot address decode leaks 0x0800_0000 window when no cart present · MIN
**Affected:** Corona B0. **Fixed-in:** B1.
**Repro:** With no cart in the Talon-2 slot, reads to the legacy `0x0800_0000` cart window (preserved per "Corona Memory Map & MMIO Register Reference" for Gen4 back-compat) float rather than returning a defined `0xFF` pattern, because the slot's not-present pulldown is undersized on B0.
**Impact:** Cart-detect can false-positive on a floating bus, causing Daybreak to attempt a Gen4 boot with no cart.
**Workaround:** Daybreak reads the window twice and requires a stable non-`0x0000`/non-float pattern plus valid header magic before declaring a cart present (this also covers Astra's ERR-142 late-settle). B1 fits the correct pulldown.

### ERR-562 — Battery-SRAM save contact intermittency on aged Gen4 carts in Talon-2 slot · MAJ
**Affected:** Any aged Gen4 Talon cart in any Corona Talon-2 slot. **Fixed-in:** none (field/mechanical).
**Repro:** The Talon-2 slot accepts original Gen4 Talon carts for save-data and back-compat boot. Oxidation on the Gen4 cart's edge contacts (10+ insertion-years) raises contact resistance; the battery-SRAM save region reads intermittently, and the ERR-142 first-word settle window widens past Daybreak's guard.
**Impact:** Save data on old carts reads as corrupt/absent on Corona though the same cart may read on original Astra hardware (lower bus speed, more margin).
**Workaround:** Contact cleaning per service bulletin; this is the primary field finding driving the revision-B fixes in "Field-Failure Postmortem: Corona Halo-MO Sled Wear & Gen4-Cart Contact Corrosion." No silicon fix — mechanical/field only.

### ERR-563 — Kingfisher-egg combo not preserved when HC-2 Kestrel pad reports analog-only secondary state · MIN
**Affected:** Daybreak v2.0, v2.1; HC-2 "Kestrel pad". **Fixed-in:** Daybreak v2.2 (WA-firmware).
**Repro:** The Kingfisher egg requires Down + Select + both secondary buttons at cold boot, and the back-compat layer must preserve the combo so a Gen4 title boots the Gen4 kingfisher. On the HC-2 Kestrel pad the two secondary buttons are mapped under the analog shoulder triggers; early Daybreak read only the analog axis, not the digital detent, so a fully-pressed trigger did not register the secondary-button bit and the egg would not fire.
**Impact:** Egg (and thus the canonical "is compat PALcode live?" diagnostic) unreliable on Kestrel pads. Service techs lost a diagnostic.
**Workaround:** Daybreak v2.2 treats analog trigger > 90% as the digital secondary-button press for egg/compat detection. Restores the documented combo across HC-1 and HC-2. Referenced by service/back-compat manuals that use the egg as a liveness probe.

---

## Cross-references

- Opcode/flag definitions: **"Alpha AXP Console Subset & GX SIMD Extension Reference"** (ERR-101/104/501).
- CPU pipeline detail: **"HMS-1064 'Larke' Programmer's Reference Manual"**, **"HMS-5164 'Sparrow' Programmer's Reference Manual"**.
- Windows/registers: **"Astra Memory Map & MMIO Register Reference"**, **"Corona Memory Map & MMIO Register Reference"**, **"HBI Bus Family Protocol Reference (HBI/1–HBI/4)"**.
- GPU: **"Kingfisher-1 (KF1) Graphics Programming Guide"**, **"Kingfisher-2 (KF2) Graphics Programming Guide"**.
- Audio: **"Sanderling & Sanderling-2 Audio DSP Manual"**.
- Firmware/back-compat: **"HSF 'Sunrise' Boot ROM & System Software Specification"**, **"HSF 'Daybreak' Boot ROM & System Software Specification"**, **"Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian"**.
- ABI contract (ERR-505): **"HABI-1 → HABI-2 ABI Reference & Migration Guide"**.
- Field/mechanical (ERR-142/541/562): **"Field-Failure Postmortem: Corona Halo-MO Sled Wear & Gen4-Cart Contact Corrosion"**.
- Forward errata: **"Meridian Errata Sheet (Osprey/KF3/Noonlight)"** for G6; ERR-102/503 and ERR-121/523 lineage notes continue there where the KF fallbacks and store-buffer behavior carry into Osprey/KF3.

**End of Manifest #33. Nothing in this sheet overrides Canon Bible Rev 1.0; where a number is not fixed by canon it is a validation-invented erratum figure and is authoritative only within this document.**
