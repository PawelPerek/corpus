# Zenith Errata Sheet (Goshawk / KF4 / Gloaming)

**Manifest #35 · Document type: Errata Sheet · Generation: G7 (Halcyon Zenith, codename Polaris)**
**Subject silicon:** HMS-7364D-1400 "Goshawk" dual-core CPU · HMS-V740 "Kingfisher-4" (KF4) GPU · HSF "Gloaming" v4.x firmware
**Status:** Living document. The errata sheet is the product. Numbers herein are canon-locked against the Halcyon Console Line Canon Bible Rev 1.0.

---

## Stepping legend

**Goshawk CPU (HMS-7364):**
- **D0** — first engineering silicon, internal only, never in retail.
- **D1** — launch stepping, marked **HMS-7364D-1400**, 1.4 GHz, 0.13 µm. All 2006 retail Zenith units.
- **D2** — planned slim-revision stepping (paired with the 120 GB Rookery mid-life board). Fixes noted where committed.

**KF4 GPU (HMS-V740):**
- **A0** — pre-production.
- **A1** — launch retail silicon.
- **B0** — planned respin, slim revision.

**Gloaming firmware (HSF v4.x):** v4.0 (launch), v4.1, v4.2 (network-pushed). "Fixed in FW v4.x" means the workaround is applied in that PALcode/menu-OS image; the silicon defect persists.

---

## Section A — Dual-core coherency (RBox / MESI)

### ERR-701 — RBox coherent GPU snoop drops O→M upgrade
**Affected:** Goshawk D0, D1. **Fixed:** D2.
**Description.** The on-die router's RBox coherency window presents KF4 as a third MESI agent alongside the two Goshawk cores over the shared 1.75 MB, 7-way L2 Scache. When a core holds a line in Owned and issues a store to upgrade Owned→Modified in the same router cycle that the RBox forwards a KF4 read-shared snoop for the identical L2 index, the upgrade acknowledgment and the snoop response collide on the ring and the upgrade is silently dropped. The core proceeds as if Modified; the line remains Owned.
**Conditions to reproduce.** Both cores plus KF4 actively touching one 64-byte line mapped in the RBox coherent aperture; store-heavy producer on core 0, KF4 texture-fetch consumer, sustained for >10⁶ ring cycles.
**Impact.** Lost store; stale pixel/vertex data read by KF4. Rare, workload-dependent, non-deterministic.
**Workaround.** Software: place producer/consumer shared buffers on distinct L2 congruence classes (stride buffers by ≥ 256 KB / 7-way set span). Gloaming SDK allocator flag `RBOX_NOCOLOR` does this automatically for coherent GPU buffers. Firmware v4.1 sets the RBox arbiter to stall KF4 snoops one cycle behind pending core upgrades.

### ERR-702 — Cross-core spinlock via aerie sees stale E-line
**Affected:** Goshawk D0, D1. **Workaround only.**
**Description.** Each Goshawk core carries a 64 KB software-managed aerie scratchpad. When a lock word lives in normal cacheable DRAM but a core prefetches the surrounding cache line into aerie via explicit prefetch DMA, the aerie copy is **not** a MESI participant. A lock released by core 1 (write to DRAM, Modified) is not reflected in core 0's aerie shadow, and core 0 spins on the stale Exclusive-era value.
**Conditions to reproduce.** Any hand-rolled test-and-set lock whose backing line was pulled into aerie by an aggressive prefetch descriptor.
**Impact.** Hang / lost wakeup on cross-core mutual exclusion.
**Workaround.** Never place synchronization variables in aerie-shadowed lines. Use the HABI-2 `gsync` gate (LDL_L/STL_C load-locked / store-conditional pair), which bypasses aerie and goes to the coherent L2. Documented in the Zenith Developer SDK dual-core threading chapter.

### ERR-703 — L2 victim eviction races RBox coherent read return
**Affected:** Goshawk D1. **Fixed:** D2.
**Description.** A shared-L2 victim eviction (7-way pseudo-LRU) that targets a line currently in flight to KF4 through the RBox read pipe can retire the writeback to the on-die memory controller **after** the RBox has already sourced the pre-eviction data. If the evicting core immediately re-reads and re-modifies the same address, KF4 observes an intermediate value that no longer exists in memory.
**Conditions to reproduce.** L2 thrashing (working set > 1.75 MB) concurrent with high-rate KF4 coherent vertex streaming from the same address range.
**Impact.** Torn geometry / transient coherency violation; no crash.
**Workaround.** Pin coherent GPU-shared vertex pools with the `L2_LOCK` way-reservation (reserves 1 of 7 ways) so those lines are never victimized while the RBox holds them. Firmware v4.1 enables way-reservation for the SDK coherent heap by default.

### ERR-704 — On-die router credit starvation deadlock
**Affected:** Goshawk D0, D1. **Fixed:** D2 (extra ring credits); firmware mitigation in v4.0.
**Description.** HBI/4 is the on-die router fabric. Under a specific three-way pattern — core 0 memory-controller read, core 1 legacy-bridge MMIO write (routed to the external HBI/3 bridge), and KF4 RBox writeback — all three can hold the last ring credit each is waiting to release, producing a classic circular-wait deadlock at the router.
**Conditions to reproduce.** Simultaneous DRAM read + posted MMIO write to `0x1E00_0000`-block legacy registers + GPU coherent flush, sustained under full ring occupancy.
**Impact.** Hard hang; watchdog reset.
**Workaround.** Firmware v4.0 reserves one dedicated ring credit for the external HBI/3 bridge path so the legacy-MMIO agent can always drain, breaking the cycle. Application software should not busy-poll legacy MMIO from both cores simultaneously.

---

## Section B — Memory-ordering hazards

### ERR-705 — Write-combine buffer defeats MB across on-die MC
**Affected:** Goshawk D0, D1. **Workaround only.**
**Description.** Alpha AXP is a weakly ordered memory model; correctness relies on explicit MB / WMB barriers. The on-die memory controller's write-combining buffer coalesces stores to adjacent addresses. An MB issued by the core drains the core store queue but, in D0/D1, does **not** flush the MC write-combine buffer, so a later reader on the other core can observe stores out of program order across the barrier.
**Conditions to reproduce.** Producer writes payload then a "ready" flag with an MB between; consumer on the other core reads flag then payload. Payload and flag fall in the same write-combine window.
**Impact.** Consumer sees ready flag before payload lands. Classic ordering bug.
**Workaround.** Separate the flag from its payload by ≥ 64 bytes (one WC-window) so they never co-combine, **and** issue MB on both producer and consumer. The HABI-2 message-queue primitive already enforces this padding; hand-rolled producer/consumer code must replicate it.

### ERR-706 — WMB does not fence RBox-coherent GPU stores
**Affected:** Goshawk D1, KF4 A1. **Fixed:** firmware v4.2 (adds MC drain to fence path).
**Description.** A WMB (write-memory-barrier) orders CPU stores against each other but does not order a CPU store against an outstanding KF4 coherent store already accepted by the RBox. The GPU write may retire to memory after a CPU write that program-order-follows the barrier.
**Conditions to reproduce.** CPU writes a command-buffer tail pointer after WMB while KF4 is coherently writing framebuffer tiles to overlapping GDDR pages.
**Impact.** Command processor reads a tail pointer advanced past not-yet-visible GPU output.
**Workaround.** Use the KF4 `FENCE_RBOX` register (write-1, poll-0) to drain outstanding coherent GPU stores before advancing any CPU-visible pointer. Firmware v4.2 folds an RBox drain into the SDK fence macro so legacy WMB-only code linked against the new runtime is corrected.

### ERR-707 — Posted legacy-MMIO write reorders past core store
**Affected:** Goshawk D1 (external HBI/3 bridge path). **Workaround only.**
**Description.** Writes to the preserved legacy MMIO window (`0x1E00_0000` GPU/audio/pad block, retained for trapped Gen4/Gen5 decode) are posted through the external HBI/3 bridge. The bridge acknowledges posting before completion, so a subsequent core store to normal DRAM can become globally visible before the MMIO write completes at the peripheral.
**Conditions to reproduce.** Back-compat / HLE code programming a legacy MMIO register then setting a DRAM completion flag without an intervening MB.
**Impact.** Software believes a legacy device is configured before it actually is; primarily affects the compat stack.
**Workaround.** Follow every posted legacy-MMIO write with a dummy read-back of the same register (forces bridge completion) before any dependent store. The Gloaming compat-stack HLE handlers do this; native G7 titles should avoid the legacy window entirely.

---

## Section C — GX4 SIMD corner cases

### ERR-708 — GX4 FMA flushes denormal intermediate inconsistently
**Affected:** Goshawk D0, D1. **Fixed:** D2.
**Description.** GX4 adds fused multiply-add. The fused product's full-width intermediate should not be rounded before the add. On D0/D1 a denormal **intermediate** (below the FP32 normal range but which would renormalize after the add) is flushed to zero before the add on one of the two fused datapaths (the second 64-bit lane of the fused 128-bit unit), giving a lane-dependent result.
**Conditions to reproduce.** Vectorized FMA where lane 1 produces a denormal product that the addend would pull back into normal range; lane 0 does not.
**Impact.** Small per-lane numerical divergence in lighting / transform math; visible as faint shading seams.
**Workaround.** Set GX4 control `FMA_DNZ=0` (disable denormal-flush) for FMA-heavy shading kernels; costs a few cycles on true denormals but restores IEEE-consistent behavior across lanes. SDK math library sets this in its transform preamble.

### ERR-709 — GX4 4×4 matrix-transform op mishandles all-zero column
**Affected:** Goshawk D1. **Workaround only.**
**Description.** GX4's 4×4 matrix-transform primitive computes a vector-matrix product in one issue. When an input column is exactly all-zero **and** the accumulator carries a signed-zero of opposite sign, the internal reduction produces −0.0 where +0.0 is expected, which a downstream reciprocal turns into −∞.
**Conditions to reproduce.** Degenerate transform matrices (e.g., a projection with a zeroed axis) fed to the fused matrix op followed by a perspective divide.
**Impact.** Vertices fling to −∞; single-frame geometry explosion.
**Workaround.** Clamp/normalize degenerate matrices before submission, or decompose the transform into GX3-style discrete multiply-add sequence (which does not exhibit the reduction sign fault). SDK `mtx4_safe()` path selects the decomposition when a zero column is detected.

### ERR-710 — GX4 vs GX3 rounding mismatch breaks bit-exact back-compat
**Affected:** Goshawk D1 running Gen6 titles under compat. **Fixed:** firmware v4.1 (compat rounding mode).
**Description.** GX opcodes are additive and a Gen6 GX3 binary executes unchanged on the GX4 unit. But GX4's fused FMA path produces a single-rounded result where the original GX3 code expected two roundings (separate multiply then add). Bit-exact replay divergence appears in Gen6 titles that depend on deterministic fixed-point accumulation (physics, RNG seeding).
**Conditions to reproduce.** Any Gen6 title under the three-image compat stack that hashes or compares GX3 arithmetic results.
**Impact.** Desync / replay corruption in a small set of back-compat titles.
**Workaround.** Firmware v4.1 arms a per-title compat quirk bit `GX_LEGACY_ROUND` that forces GX4 to emulate GX3 double-rounding when the Daybreak/Noonlight compat image is active. Maintained in the Gloaming per-title compatibility database.

---

## Section D — KF4 shader / framebuffer bugs

### ERR-711 — FP framebuffer blend produces NaN on overflow
**Affected:** KF4 A0, A1. **Fixed:** B0; firmware clamp in v4.0.
**Description.** KF4 introduces a floating-point framebuffer. Additive blending that overflows the FP32 range yields +∞, and a subsequent multiply-blend by zero (∞×0) produces NaN, which then propagates as a persistent black/garbage pixel because NaN fails all subsequent depth/blend comparisons.
**Conditions to reproduce.** HDR additive particle stacks (many bright sprites) into an FP target, followed by a modulate pass.
**Impact.** Sparkling black pixels in HDR scenes.
**Workaround.** Enable KF4 `FB_CLAMP_POS` (clamps blend result to max-finite before store) via the render-target descriptor. SDK HDR target template sets it. B0 clamps in hardware unconditionally.

### ERR-712 — Shadow-map depth precision collapses at 256-bit tile seam
**Affected:** KF4 A1. **Workaround only.**
**Description.** Hardware shadow maps are stored tiled across the 256-bit GDDR bus. At the boundary between two 256-bit memory tiles the depth-compare unit uses a truncated (not rounded) fraction, halving effective depth precision for the two texel columns straddling the seam.
**Conditions to reproduce.** Shadow-casting geometry whose projected depth gradient crosses a shadow-map tile boundary at grazing angle.
**Impact.** Thin shadow acne / peter-panning stripes aligned to tile seams.
**Workaround.** Add a small constant depth bias tuned to the tile pitch, or size shadow maps so seams fall outside the frustum's high-gradient region. SDK shadow helper applies a seam-aware slope-scaled bias.

### ERR-713 — Divergent branch across 8 shader pipes stalls indefinitely
**Affected:** KF4 A0, A1. **Fixed:** B0; firmware watchdog in v4.0.
**Description.** KF4's 8 shader pipes execute in lock-step within a warp. A dynamic branch that leaves exactly one pipe active while the other seven are masked can, under a specific reconvergence-stack push/pop ordering, fail to signal warp retire, and the pipe cluster stalls waiting for a reconverge token that never arrives.
**Conditions to reproduce.** Data-dependent shader loops with early-out affecting a single lane; nested divergence deeper than the reconvergence stack's fast path.
**Impact.** GPU hang on one pipe cluster; frame timeout.
**Workaround.** Avoid single-lane-survivor nested divergence; flatten shallow branches with predication (SDK shader compiler `-flatten` heuristic). Firmware v4.0 arms a KF4 shader watchdog that force-reconverges and resets the cluster on timeout, converting a hang into a dropped frame.

### ERR-714 — KF3 fixed-function fallback z-fights under compat
**Affected:** KF4 A1 in Gen6 compat mode. **Fixed:** firmware v4.1.
**Description.** KF4 retains KF3/KF2/KF1 fixed-function fallbacks for back-compat rendering. When emulating KF3's Talon-TL pixel pipeline, KF4's higher-precision depth interpolator generates depth values a few ULP off from genuine KF3 silicon, so Gen6 titles authored around KF3's exact z-fighting behavior show flicker where the original masked it.
**Conditions to reproduce.** Gen6 titles with intentionally coplanar decals relying on KF3 depth quantization.
**Impact.** Cosmetic z-fighting in specific back-compat titles.
**Workaround.** Firmware v4.1 forces the KF4 depth interpolator into a reduced-precision `KF3_ZQUANT` mode when the Noonlight compat image is active, matching original quantization. Per-title override available in the compat database.

---

## Section E — Compat-stack quirks

### ERR-715 — Sunrise trap vector mis-decodes at 0x1FC0_0000 under three-image stack
**Affected:** Gloaming firmware v4.0. **Fixed:** v4.1.
**Description.** The three-image compat stack (Noonlight / Daybreak / Sunrise) selects a PALcode image at boot. When the Sunrise (Gen4) image is live and a trapped access hits the boot-ROM window `0x1FC0_0000`, the v4.0 trap dispatcher mis-computes the vector offset, routing a Gen4 PALcall to the Daybreak handler table.
**Conditions to reproduce.** Boot a Gen4 Talon-cart title; trigger any Sunrise PALcode syscall that overlaps a Daybreak gate number.
**Impact.** Wrong HLE handler; Gen4 title crash or misbehavior at startup.
**Workaround.** Firmware v4.1 corrects the per-image vector base so each compat image's `0x1FC0_0000` traps resolve to its own table. No software workaround on v4.0 other than the v4.1 update.

### ERR-716 — Kingfisher egg combo missed on HC-4 wireless pad
**Affected:** Gloaming v4.0, HPort/4 wireless path. **Fixed:** v4.1.
**Description.** The Kingfisher boot easter egg / compat diagnostic requires **Down + Select + both secondary buttons** held at cold boot. On the wireless HC-4 "Peregrine" pad, RF association does not complete until after the boot-ROM samples the pad matrix, so the combo is missed and service technicians cannot confirm the compat PALcode is live via the egg.
**Conditions to reproduce.** Cold-boot egg attempt with a wireless-only pad; no wired HC-4 attached.
**Impact.** Diagnostic false-negative; egg (and thus compat-PALcode confirmation) unavailable wirelessly.
**Workaround.** Use a wired HC-4 on an HPort/4 USB port for the egg / service diagnostic, or hold the combo through the RF-dock association window. Firmware v4.1 extends the boot-ROM pad-sample window past wireless association.

### ERR-717 — RBox legacy-UMA emulation misses Gen4 self-modifying display list
**Affected:** Goshawk D1 + Gloaming compat. **Workaround only.**
**Description.** Gen4/Gen5 UMA behavior is emulated via the RBox coherency window (GPU and CPU sharing memory as the old consoles did). Gen4 titles that self-modify a display list in place and expect the KF1-fallback path to observe the change immediately can race: the RBox coherent view lags a CPU I-stream-adjacent write when the modified bytes were fetched into aerie (see ERR-702 family).
**Conditions to reproduce.** Gen4 title patching an in-flight display list without a cache flush (legal on Larke's write-through D-cache, unsafe on Goshawk).
**Impact.** Stale display-list command executed; visual glitch in specific Gen4 titles.
**Workaround.** Gloaming compat shim marks emulated Gen4 display-list pages write-through and flushes them from aerie on the emulated GPU kick. Per-title flag `G4_SMDL_FLUSH` for the handful of affected titles.

### ERR-718 — Legacy MMIO alias fold at 0x1E00_0000 vs 0x1F00_0000
**Affected:** Goshawk D1 external HBI/3 bridge decode. **Fixed:** D2.
**Description.** The legacy decode preserves both the MMIO block at `0x1E00_0000` and the nest-RAM alias at `0x1F00_0000`. On D1 the bridge decoder ignores address bit 24 for a narrow sub-range, so a trapped Gen4 access to the top of the MMIO block can alias into the bottom of the nest-RAM window.
**Conditions to reproduce.** Gen4/Gen5 title touching the highest MMIO register offsets under compat.
**Impact.** Trapped legacy register access reads/writes nest-RAM alias instead; compat-only fault.
**Workaround.** Gloaming compat MMIO-HLE intercepts and re-decodes the affected offset range in software before it reaches the bridge, masking the silicon alias. Fixed in D2 decoder.

---

## Section F — Aperture-2 optical & Rookery HDD timing

### ERR-719 — Aperture-2 triple-pickup sled loses Halo-MO recalibration
**Affected:** Aperture-2 drive HMS-D95. **Fixed:** drive firmware bundled in Gloaming v4.1.
**Description.** The Aperture-2 triple-pickup sled reads Halo-BD (25 GB / 36 MB/s), DVD, and Gen5 Halo-MO. Switching the active pickup from the blue-laser to the MO pickup for a Gen5 back-compat disc does not always re-run focus/tracking recalibration, so the first MO seek after a pickup switch uses stale servo coefficients and mis-seeks.
**Conditions to reproduce.** Boot a Gen5 Halo-MO disc immediately after the drive last operated the Halo-BD pickup (e.g., hot disc swap).
**Impact.** First MO seek fails; retry succeeds. Added latency, occasional read error on Gen5 titles.
**Workaround.** Drive firmware (shipped in Gloaming v4.1) forces a full focus/tracking recalibration on any pickup change. Users on v4.0 can eject/reinsert to force recalibration.

### ERR-720 — Rookery HDD write-back cache lost on power-fail
**Affected:** Rookery HDD HMS-H40 (40 GB). **Workaround only.**
**Description.** The internal 40 GB Rookery HDD used for installs, caching, and save data runs with its on-drive write-back cache enabled for throughput. A power interruption between a save-data write acknowledgment and the platter flush loses the cached blocks, and because save metadata is written last, a partial flush can leave the save-file index inconsistent.
**Conditions to reproduce.** Pull power during or immediately after a save operation.
**Impact.** Corrupted / lost save file; index requiring repair.
**Workaround.** Gloaming issues a FLUSH CACHE (force-unit-access) after every save-metadata commit and journals the index so a partial write is rolled back on next boot. Developers must use the HABI-2 save API (which fences correctly), not raw HDD writes. A future D2/slim board adds a supercap flush reserve.

### ERR-721 — Halo-BD streaming underruns under concurrent HDD install
**Affected:** Aperture-2 HMS-D95 + Rookery HMS-H40, all steppings. **Workaround (scheduling) only.**
**Description.** Sustained Halo-BD read is 36 MB/s. When a title streams from the blue-laser disc while a background HDD install/cache write saturates the shared storage DMA path to the on-die memory controller, arbitration can starve the optical DMA below its 36 MB/s floor, underrunning the drive's read buffer and forcing a re-seek.
**Conditions to reproduce.** Foreground Halo-BD streaming (e.g., full-motion video or high-rate asset streaming) concurrent with a background install to Rookery.
**Impact.** Optical re-seek stall; audio/video hitching during background installs.
**Workaround.** Gloaming schedules background HDD installs at a lower storage-DMA priority and throttles install throughput whenever an optical stream is active. Titles should declare streaming intent via the SDK storage-QoS hint so the firmware de-prioritizes installs during playback.

---

## Errata index

| ID | Area | Affected | Fixed in |
|----|------|----------|----------|
| ERR-701 | RBox O→M upgrade drop | Goshawk D0/D1 | D2, FW v4.1 |
| ERR-702 | Aerie stale lock line | Goshawk D0/D1 | workaround |
| ERR-703 | L2 victim vs RBox read | Goshawk D1 | D2, FW v4.1 |
| ERR-704 | Router credit deadlock | Goshawk D0/D1 | D2, FW v4.0 |
| ERR-705 | WC buffer defeats MB | Goshawk D0/D1 | workaround |
| ERR-706 | WMB vs RBox GPU store | Goshawk D1 / KF4 A1 | FW v4.2 |
| ERR-707 | Posted legacy-MMIO reorder | Goshawk D1 | workaround |
| ERR-708 | GX4 FMA denormal flush | Goshawk D0/D1 | D2 |
| ERR-709 | GX4 matrix zero-column −0 | Goshawk D1 | workaround |
| ERR-710 | GX4/GX3 rounding compat | Goshawk D1 | FW v4.1 |
| ERR-711 | FP framebuffer blend NaN | KF4 A0/A1 | B0, FW v4.0 |
| ERR-712 | Shadow-map tile-seam depth | KF4 A1 | workaround |
| ERR-713 | Shader single-lane divergence hang | KF4 A0/A1 | B0, FW v4.0 |
| ERR-714 | KF3 fallback z-fight | KF4 A1 (compat) | FW v4.1 |
| ERR-715 | Sunrise trap vector mis-decode | Gloaming v4.0 | v4.1 |
| ERR-716 | Kingfisher egg wireless miss | Gloaming v4.0 | v4.1 |
| ERR-717 | Gen4 self-mod display list | Goshawk D1 (compat) | workaround |
| ERR-718 | MMIO/nest-RAM alias fold | Goshawk D1 | D2 |
| ERR-719 | Halo-MO pickup recalibration | HMS-D95 | drive FW / v4.1 |
| ERR-720 | Rookery write-back power-fail | HMS-H40 | workaround |
| ERR-721 | Halo-BD underrun vs install | HMS-D95 + HMS-H40 | scheduling |

*End of Manifest #35. Report defects against the Gloaming per-title compatibility database revision current at time of filing.*
