# Corona Memory Map & MMIO Register Reference

**Document:** HES-MAP-5164-002 · Manifest #15
**Document class:** Memory-map / register reference (normative)
**Applies to:** Halcyon **Corona** (codename *Rigel*), 5th generation, launch 1996
**Silicon:** HMS-5164B-200 "Sparrow" · Kingfisher-2 (KF2 / HMS-V520) · Sanderling-2 (HMS-A16)
**Firmware baseline:** HSF "Daybreak" v2.0 and later
**Bus:** HBI/2, 32-bit data phase @ 66 MHz (264 MB/s peak) · HABI-1 ABI
**Author:** R. T. Castellano, Systems/Firmware · reviewed E. Vosburgh, Architecture
**Revision:** 2.1 · 1996-08

---

## 1. Scope and conventions

This reference defines the physical address space visible to a Sparrow core running under Daybreak on the Corona mainboard, and the MMIO register set behind the `0x1E00_0000` decode. It is the Gen5 successor to the **Astra Memory Map & MMIO Register Reference** (Manifest #14) and must be read against it: Corona's entire low half of the address space is a deliberate *superset* of Astra's, sizes grown but base offsets frozen, so that HABI-1 binaries and the "Sunrise-in-a-box" compatibility PALcode see the same world they saw on Vega silicon in 1991. The load-bearing rule of the whole line applies here in full: **legacy MMIO and memory windows keep their original base addresses in every generation's map** (see **HBI Bus Family Protocol Reference**, Manifest #29, §Decode Invariants). Two generations on, the **Gen6 Backward-Compatibility Deep-Dive** (Manifest #36) re-vectors exactly these addresses through the Osprey trap window; the offsets below are therefore not just a Corona convenience but a forward contract.

Conventions used throughout:

- All addresses are 32-bit physical. Corona does not implement the high map above `0x8000_0000` that arrives with Meridian (see **Meridian Memory Map & MMIO Register Reference**, Manifest #16); on Sparrow that region is unmapped and faults through the HBI/2 decoder as a bus error.
- Register width is stated per entry. HBI/2 carries a 32-bit data phase; sub-word MMIO accesses are legal but resolve through byte-enable encoding identical to HBI/1 (§16).
- Access column: **R** read, **W** write, **RW** read/write, **RW1C** write-1-to-clear, **RO** hardwired read-only.
- "Astra offset" columns give the Gen4 register position preserved for compatibility. Where a Corona register has no Astra ancestor the column reads `—`.
- Reset values are the state latched by Daybreak POST after the Kingfisher splash completes, not the raw power-on state.
- Byte order is Alpha little-endian throughout, unchanged from Astra.

---

## 2. Top-level physical address space

The Corona map is organized as a preserved low half (`0x0000_0000`–`0x1FFF_FFFF`, the Astra world, sizes grown) and a new upper-mid region (`0x4000_0000`–`0x4FFF_FFFF`) that carries the windows Astra never had: the KF2 VRAM aperture and the Sanderling-2 ARAM aperture. Everything else is reserved and faults.

| Base | Limit | Size | Window | New in Gen5? | Astra base (Gen4) |
|---|---|---|---|---|---|
| `0x0000_0000` | `0x003F_FFFF` | 4 MB | Main RAM (EDO DRAM) | grown from 2 MB | `0x0000_0000` |
| `0x0040_0000` | `0x07FF_FFFF` | — | Reserved / DRAM shadow-fault | — | (reserved) |
| `0x0800_0000` | `0x08FF_FFFF` | 16 MB win | Talon-2 cart window | preserved | `0x0800_0000` |
| `0x1E00_0000` | `0x1EFF_FFFF` | 16 MB win | MMIO decode (see §10) | preserved, extended | `0x1E00_0000` |
| `0x1F00_0000` | `0x1F00_3FFF` | 16 KB | nest-2 scratchpad alias | grown from 2 KB | `0x1F00_0000` |
| `0x1FC0_0000` | `0x1FC7_FFFF` | 512 KB | Boot ROM (Daybreak) | grown from 128 KB | `0x1FC0_0000` |
| `0x4000_0000` | `0x403F_FFFF` | 4 MB | VRAM aperture (KF2) | **new** | — |
| `0x4800_0000` | `0x4807_FFFF` | 512 KB | ARAM aperture (Sanderling-2) | **new** | — |
| all others | | | Reserved → HBI/2 bus error | | |

Two facts a Gen4 developer should internalize immediately. First, RAM merely grew: the base is still zero, so a Talon title's flat pointer into low memory still lands in DRAM, and only the *ceiling* moved from `0x001F_FFFF` to `0x003F_FFFF`. Second, the Astra UMA assumption — that the GPU draws into main RAM because there is no VRAM — no longer holds. KF2 has its own 4 MB RDRAM-class store, reached through the new `0x4000_0000` aperture, and the KF2 blitter's KF1-fallback path (documented in the **Kingfisher-2 Graphics Programming Guide**, Manifest #11) is what preserves the illusion of UMA for old sprite code. The compatibility layer, not the hardware map, papers over that seam.

---

## 3. Preserved Astra legacy windows (the "familiar world")

The four Astra windows below are reproduced at their original bases so that HABI-1 code and the Gen4 compat PALcode decode correctly without relocation. This is the concrete instance, on Corona, of the cross-gen invariant restated in every map in this manifest.

| Window | Astra (Gen4) base | Astra size | Corona base | Corona size | Growth mechanism |
|---|---|---|---|---|---|
| Main RAM | `0x0000_0000` | 2 MB | `0x0000_0000` | 4 MB | limit raised; base frozen |
| Talon cart | `0x0800_0000` | 1–4 MB | `0x0800_0000` | 1–4 MB (Talon-2 slot) | slot retained on mainboard |
| MMIO | `0x1E00_0000` | GPU/audio/pad | `0x1E00_0000` | + DMA/MO/sys blocks | sub-blocks appended above old offsets |
| nest scratchpad | `0x1F00_0000` | 2 KB | `0x1F00_0000` | 16 KB | array grown; alias base frozen |
| Boot ROM | `0x1FC0_0000` | 128 KB | `0x1FC0_0000` | 512 KB | image grown; base frozen |

A Gen4 title reads its cart at `0x0800_0000`, hits the pad registers at `0x1E00_2xxx`, DMAs its display list out of nest-RAM at `0x1F00_0000`, and jumps through the boot ROM entry at `0x1FC0_0000` — every one of those accesses is byte-for-byte where the Astra map put it. What changed underneath is invisible to the binary: the bus is now 32-bit HBI/2 at 264 MB/s instead of 16-bit HBI/1 at 66 MB/s (a 4× headline lift), and the scratchpad it thinks is 2 KB is really a 16 KB "nest-2" array with GPU DMA it will never use. Daybreak's compat PALcode narrows nest-2's exposed extent back to 2 KB when a Talon cart is detected so that a Gen4 program cannot walk off the end of what it believes it owns.

---

## 4. Main RAM window — `0x0000_0000`

4 MB EDO DRAM, single contiguous bank, no shadow. The reserved gap `0x0040_0000`–`0x07FF_FFFF` is *not* aliased back to DRAM; a stray access there raises a bus-error trap rather than wrapping, which is a deliberate change from some Astra board revisions that silently wrapped a 2 MB part. This tightening is called out in the **Corona Developer SDK & Programming Guide** (Manifest #25) as a porting hazard for Gen4 code that relied on the wrap.

| Region | Range | Notes |
|---|---|---|
| Interrupt/PAL vector page | `0x0000_0000`–`0x0000_1FFF` | Daybreak-owned; write-protected outside PAL mode |
| HABI-1 syscall scratch | `0x0000_2000`–`0x0000_3FFF` | frozen layout, matches Astra |
| General DRAM | `0x0000_4000`–`0x003F_FFFF` | title-owned |

Peak bus rate to this window over HBI/2 is 264 MB/s (32-bit @ 66 MHz), versus Astra's 66 MB/s. Sparrow's on-die 96 KB Scache (the EV5-heritage L2 described in the **HMS-5164 "Sparrow" Programmer's Reference Manual**, Manifest #6) absorbs most of the latency EDO would otherwise impose; uncached MMIO accesses do not benefit and are documented per-block below.

---

## 5. Talon-2 cart window — `0x0800_0000`

The Talon-2 slot is retained on the Corona mainboard for two jobs: save-data storage for Corona titles, and booting Gen4 Talon mask-ROM carts under the compat PALcode. The window base and the 8 MB/s execute-in-place timing are inherited from Astra unchanged; a Gen4 cart runs from here with zero-latency XIP exactly as it did on Vega.

| Offset (from `0x0800_0000`) | Width | Access | Reset | Field |
|---|---|---|---|---|
| `0x000000`–`0x3FFFFF` | — | R (XIP) | cart | Cart mask-ROM / SRAM image (1–4 MB) |
| `0xF0_0000` | 32 | RO | ID | `CART_ID` — Talon header magic + size code |
| `0xF0_0004` | 32 | RW | 0 | `CART_SAVE_CTL` — battery-SRAM write-enable, bit0 |
| `0xF0_0008` | 32 | RO | detect | `CART_PRESENCE` — bit0 present, bit1 = Gen4 (Talon-1) cart |

`CART_PRESENCE.bit1` is the hardware signal Daybreak samples to swap in the Sunrise-in-a-box PALcode image; the mechanism is specified in the **HSF "Daybreak" Boot ROM & System Software Specification** (Manifest #21). Field data on the physical contacts in this slot — corrosion on Gen4 cart edges after long dormancy — is the subject of the **Field-Failure Postmortem: Corona Halo-MO Sled Wear & Gen4-Cart Contact Corrosion** (Manifest #40); firmware reads `CART_ID` twice and votes to mask intermittent contact.

---

## 6. VRAM aperture — `0x4000_0000` (new in Gen5)

KF2's 4 MB dedicated VRAM (RDRAM-class, 32-bit GPU-side window) is presented to the CPU as a linear aperture at `0x4000_0000`. This is one of the two windows Astra had no equivalent for — on Vega the GPU drew into main RAM under UMA, so there was nothing here to map. CPU writes into the aperture are posted through the HBI/2 write buffer and are *not* coherent with KF2's internal framebuffer caches until a `VRAM_FLUSH` (see §11) retires them.

| Offset (from `0x4000_0000`) | Range | Contents |
|---|---|---|
| `0x00_0000`–`0x1F_FFFF` | 2 MB | Framebuffer region (double-buffered, page-flipped) |
| `0x20_0000`–`0x37_FFFF` | 1.5 MB | Texture / pattern store |
| `0x38_0000`–`0x3D_FFFF` | 384 KB | Z-buffer |
| `0x3E_0000`–`0x3F_FFFF` | 128 KB | Command/display-list ring + palette RAM |

The aperture is deliberately CPU-visible so that the Sparrow GX2 geometry-assist path can stage transformed vertices where KF2 will find them; the GX2 unit can also DMA directly into `0x3E_0000` via the nest-2 scratchpad, bypassing the CPU store buffer entirely. That fast path is the reason nest-2 grew to 16 KB with GPU DMA (§8) and is covered end-to-end in the **Kingfisher-2 Graphics Programming Guide** (Manifest #11) and the **Corona Developer SDK** (Manifest #25). Uncached read latency through this aperture is high (RDRAM row-cycle bound); treat it as write-mostly.

---

## 7. ARAM aperture — `0x4800_0000` (new in Gen5, 512 KB)

The Sanderling-2 DSP owns 512 KB of dedicated audio RAM (ARAM). Astra's original Sanderling had only a 2 KB on-die sample cache and streamed nothing; Corona's 24-voice engine needs a real sample pool, so ARAM is new silicon and gets its own aperture at `0x4800_0000`. The CPU stages PCM/ADPCM sample banks here; the DSP streams them over HBI/2 DMA during playback.

| Offset (from `0x4800_0000`) | Range | Contents |
|---|---|---|
| `0x0_0000`–`0x6_FFFF` | 448 KB | Sample banks (16-bit PCM / 4-bit ADPCM) |
| `0x7_0000`–`0x7_9FFF` | 40 KB | Reverb/chorus delay lines |
| `0x7_A000`–`0x7_DFFF` | 16 KB | Per-voice 8-tap FIR coefficient tables (24 voices) |
| `0x7_E000`–`0x7_FFFF` | 8 KB | DSP microcode-free voice-parameter mirror |

Note ARAM is exactly 512 KB per the sealed capacity; the aperture limit is `0x4807_FFFF`. The DSP register set that drives this memory lives in MMIO at `0x1E01_0000` (§12), not here — this window is data only. The Gen4→Gen5 voice-table compatibility path, by which a Sanderling-1 sample table is promoted into a Sanderling-2 bank, is specified in the **Sanderling & Sanderling-2 Audio DSP Manual** (Manifest #18).

---

## 8. nest-2 scratchpad alias — `0x1F00_0000`

Astra's 2 KB "nest RAM" grew to a 16 KB "nest-2" array on Sparrow, gaining bidirectional DMA to KF2. The architectural role — a fixed physical window for tight display-list and audio loops — is preserved, so the alias base stays at `0x1F00_0000` (the thread from nest → nest-2 → aerie is traced in the line's scratchpad lineage). Under the Gen4 compat PALcode only the low 2 KB is exposed.

| Offset (from `0x1F00_0000`) | Range | Access | Notes |
|---|---|---|---|
| `0x0000`–`0x07FF` | 2 KB | RW | Gen4-visible nest region (compat-clamped extent) |
| `0x0800`–`0x3FFF` | 14 KB | RW | Corona-only nest-2 extension |
| `0x3F00`–`0x3FFF` | 256 B | RW | nest-2 DMA descriptor ring (to KF2 `0x4000_3E_0000`) |

nest-2 is single-cycle on-die SRAM from Sparrow's side and is not cached in Scache (it would be pointless double-buffering). GX2 geometry-assist writes land here and are pushed to VRAM by the descriptor ring without a CPU store-buffer round trip.

---

## 9. Boot ROM window — `0x1FC0_0000`

512 KB mask/flash ROM holding the Daybreak runtime plus the two PALcode images (native Sparrow PAL and Sunrise-in-a-box Gen4 compat PAL). Base frozen from Astra's 128 KB ROM; only the ceiling moved.

| Offset (from `0x1FC0_0000`) | Range | Contents |
|---|---|---|
| `0x0_0000` | reset vector | Cold-boot entry; Kingfisher splash |
| `0x0_0100`–`0x1_FFFF` | 128 KB | Daybreak runtime + HABI-1 syscall gate table |
| `0x2_0000`–`0x4_FFFF` | 192 KB | Native Sparrow PALcode image |
| `0x5_0000`–`0x6_FFFF` | 128 KB | Sunrise-in-a-box Gen4 compat PALcode |
| `0x7_0000`–`0x7_FFFF` | 64 KB | Kingfisher-egg asset, founder-initials string, board ID |

The **Kingfisher easter egg** — Down + Select + both secondary buttons at cold boot — is triggered out of this ROM. Under compat it is served from the Sunrise image so a booted Gen4 title still draws the *Astra* kingfisher; service technicians use "does the egg render, and which generation's kingfisher?" as the canonical liveness check for whether the correct compat PALcode is active. That diagnostic use is codified in the back-compat and service manuals downstream.

---

## 10. MMIO decode overview — `0x1E00_0000`

The MMIO base is preserved from Astra. Astra placed GPU, audio, and pad registers here in a flat block; Corona keeps those three sub-blocks at their *original low offsets* and appends new sub-blocks (DMA, Halo-MO, system control) above them. This is why the Astra-offset columns in §11–§13 are populated and §14–§16 are not: the old blocks were frozen in place, the new ones are genuinely new.

| Sub-block base | Peripheral | Astra ancestor? | Detailed in |
|---|---|---|---|
| `0x1E00_0000` | KF2 GPU control | yes (KF1 regs) | §11 |
| `0x1E01_0000` | Sanderling-2 audio | yes (Sanderling regs) | §12 |
| `0x1E02_0000` | HPort/2 controller & pad | yes (HC-1 pad regs) | §13 |
| `0x1E03_0000` | HBI/2 DMA controller | **no** | §14 |
| `0x1E04_0000` | Halo-MO drive (HMS-D54) | **no** | §15 |
| `0x1E05_0000` | System / interrupt / clock | partial | §16 |
| `0x1E06_0000` | Talon-2 cart control mirror | yes | (mirror of §5) |
| `0x1E0F_0000` | KF1/HC-1 compat shim | compat-only | (Daybreak-owned) |

All MMIO is uncached and access-ordered; the HBI/2 write buffer flushes MMIO stores in program order (unlike DRAM/VRAM posted writes).

---

## 11. KF2 GPU register block — `0x1E00_0000`

Offsets `0x0000`–`0x00FF` are the *preserved KF1 register footprint*: a Gen4 title writing sprite-control registers at these Astra offsets hits the KF2 compat shim, which translates them into blitter-fallback operations. Offsets `0x0100`+ are KF2-native.

| Offset | Width | Access | Reset | Register | Astra (KF1) offset |
|---|---|---|---|---|---|
| `0x0000` | 32 | RW | `0x0` | `SPR_CTL` — sprite enable / line count (compat) | `0x0000` |
| `0x0004` | 32 | RW | `0x0` | `SPR_BASE` — sprite table ptr (compat) | `0x0004` |
| `0x0008` | 32 | RW | palette | `PAL_PORT` — 15-bit RGB palette window | `0x0008` |
| `0x0010` | 32 | RW | `0x0` | `BLT_SRC` / `BLT_DST` blitter (KF1 fallback) | `0x0010` |
| `0x0100` | 32 | RW | `0x0` | `KF2_MODE` — 3D pipe enable, filter, fog on | — |
| `0x0104` | 32 | RW | `0x0` | `KF2_FB_BASE` — framebuffer base in VRAM aperture | — |
| `0x0108` | 32 | RW | `0x0` | `KF2_Z_BASE` — Z-buffer base | — |
| `0x010C` | 32 | RW | `0x0` | `KF2_DL_HEAD` — display-list ring head ptr | — |
| `0x0110` | 32 | RW | `0x0` | `KF2_DL_TAIL` — ring tail (write to kick) | — |
| `0x0114` | 32 | RW | `0x01` | `KF2_FOG_COL` — 24-bit fog color + density | — |
| `0x0118` | 32 | RW | `0x0` | `KF2_ALPHA_CTL` — blend func / src-dst factors | — |
| `0x0120` | 32 | RW1C | `0x0` | `KF2_INT_STAT` — vblank/DL-done/fifo-empty | — |
| `0x0124` | 32 | W | — | `VRAM_FLUSH` — retire posted VRAM writes | — |
| `0x0128` | 32 | RO | fill | `KF2_PERF` — fill counter (~150 Mpix/s ceiling) | — |

`KF2_DL_TAIL` is the geometry-assist kick point: GX2-transformed vertices staged in nest-2 (§8) or the VRAM ring (§6) begin rasterizing when the CPU advances the tail. Peak sustained triangle rate with geometry-assist is ~1.2 M tri/s; the GPU falls back to the KF1-derived blit/sprite path automatically when a compat title drives only `0x0000`–`0x00FF`.

---

## 12. Sanderling-2 audio register block — `0x1E01_0000`

Offsets `0x0000`–`0x003F` preserve the Sanderling-1 (Astra) footprint: eight legacy voice slots that a Gen4 title programs directly. KF2-era voices 8–23 and the reverb/FIR engine live above.

| Offset | Width | Access | Reset | Register | Astra (Sanderling) offset |
|---|---|---|---|---|---|
| `0x0000` | 32 | RW | `0x0` | `VOICE0_CTL` — key-on/off, ADSR sel (compat) | `0x0000` |
| `0x0004`+ | 32 | RW | `0x0` | `VOICE0..7_*` legacy voice params | `0x0004`+ |
| `0x0040` | 32 | RW | `0x0` | `S2_VOICE_EN` — 24-voice enable mask | — |
| `0x0044` | 32 | RW | `0x0` | `S2_ARAM_BASE` — sample-bank base in ARAM | — |
| `0x0048` | 32 | RW | `0x0` | `S2_SR_CTL` — sample-rate div (44.1 kHz ref) | — |
| `0x004C` | 32 | RW | `0x0` | `S2_REVERB_CTL` — reverb/chorus enable + mix | — |
| `0x0050` | 32 | RW | `0x0` | `S2_FIR_SEL` — per-voice 8-tap FIR bank select | — |
| `0x0054` | 32 | RW | `0x0` | `S2_DMA_CTL` — ARAM↔bus stream enable | — |
| `0x0058` | 32 | RW1C | `0x0` | `S2_INT_STAT` — voice-done / DMA-underrun | — |
| `0x005C` | 32 | RO | `0x0` | `S2_ACTIVE` — live-voice bitmap |

`S2_SR_CTL`'s reset divisor targets 44.1 kHz; the ADPCM decode and 8-tap FIR run per-voice with coefficients fetched from ARAM `0x7_A000` (§7). The Sanderling-1 compat behavior — clamping to 8 voices, 8-bit samples, 32 kHz — is asserted by the compat PALcode, not by silicon strapping; see **Sanderling & Sanderling-2 Audio DSP Manual** (Manifest #18).

---

## 13. HPort/2 controller & pad block — `0x1E02_0000`

Astra's pad registers are preserved at `0x2000`–`0x201F`; a Gen4 title reads the HC-1 "Merlin pad" button map exactly where it always did. Corona's HC-2 "Kestrel pad" exposes that same map underneath, plus new analog fields above.

| Offset | Width | Access | Reset | Register | Astra (HC-1) offset |
|---|---|---|---|---|---|
| `0x2000` | 32 | RO | idle | `PAD0_BTN` — D-pad + 4 face + 2 secondary + Sel/Start | `0x2000` |
| `0x2004` | 32 | RO | idle | `PAD1_BTN` — port 2 digital map | `0x2004` |
| `0x2010` | 32 | RW | `0x0` | `HPORT2_CTL` — hot-plug enable, poll rate | — |
| `0x2014` | 32 | RO | `0x80` | `PAD0_LTRIG`/`RTRIG` — analog shoulders (8-bit) | — |
| `0x2018` | 32 | RO | `0x8080` | `PAD0_STICK` — analog thumbstick X/Y | — |
| `0x2020` | 32 | RO | `0x0` | `COVEY_MAP` — 4-port "Covey" tap presence/ports | — |
| `0x2024` | 32 | RW1C | `0x0` | `HPORT2_INT` — connect/disconnect events | — |

The Kingfisher-egg trigger (Down + Select + both secondary) is decoded from `PAD0_BTN` at the *preserved* Astra offset, which is what lets the boot ROM sample the combo identically across generations. The "Covey" 4-port tap widens `PAD0/1` into four logical pads through `COVEY_MAP`.

---

## 14. HBI/2 DMA controller — `0x1E03_0000` (new)

Astra had no general DMA engine; Corona adds one to feed VRAM, ARAM, and nest-2 across the 32-bit HBI/2 fabric. Four channels, descriptor-driven.

| Offset | Width | Access | Reset | Register |
|---|---|---|---|---|
| `0x3000` | 32 | RW | `0x0` | `DMA_CHn_SRC` (n=0..3, stride `0x20`) |
| `0x3004` | 32 | RW | `0x0` | `DMA_CHn_DST` |
| `0x3008` | 32 | RW | `0x0` | `DMA_CHn_LEN` — byte count |
| `0x300C` | 32 | RW | `0x0` | `DMA_CHn_CTL` — dir, burst size, start |
| `0x3080` | 32 | RW1C | `0x0` | `DMA_INT_STAT` — per-channel done/error |
| `0x3084` | 32 | RO | `0x0` | `DMA_BUSY` — active-channel bitmap |

Channel 0 is conventionally bound to ARAM streaming, channel 1 to VRAM texture upload, channel 2 to nest-2↔VRAM display-list traffic, channel 3 to Halo-MO block transfer (§15). Burst semantics and byte-enable encoding follow the **HBI Bus Family Protocol Reference** (Manifest #29).

---

## 15. Halo-MO drive block — `0x1E04_0000` (new)

The 540 MB Halo-MO magneto-optical drive (HMS-D54, 1.4 MB/s sustained, ~200 ms seek) is Corona's headline new subsystem and has no Astra ancestor — Vega was cartridge-only.

| Offset | Width | Access | Reset | Register |
|---|---|---|---|---|
| `0x4000` | 32 | RW | `0x0` | `MO_CMD` — seek/read/spin/eject opcode |
| `0x4004` | 32 | RW | `0x0` | `MO_LBA` — target block (512 B sectors) |
| `0x4008` | 32 | RW | `0x0` | `MO_XFER_LEN` — sector count |
| `0x400C` | 32 | RW | `0x0` | `MO_DMA_DST` — destination (DRAM/ARAM/VRAM) |
| `0x4010` | 32 | RO | `0x01` | `MO_STATUS` — ready/seek/error/disc-present |
| `0x4014` | 32 | RW1C | `0x0` | `MO_INT` — seek-done / xfer-done / read-error |
| `0x4018` | 32 | RO | disc | `MO_DISC_ID` — media type (Halo-MO vs blank) |

`MO_CMD` reads route completed data through HBI/2 DMA channel 3 into whichever store `MO_DMA_DST` names, allowing direct disc-to-ARAM sample streaming. Sled-wear behavior and the seek-retry firmware policy are the subject of the **Field-Failure Postmortem** (Manifest #40).

---

## 16. System control, interrupts, clocks — `0x1E05_0000`

| Offset | Width | Access | Reset | Register |
|---|---|---|---|---|
| `0x5000` | 32 | RW | mask | `SYS_INT_MASK` — aggregate interrupt enables |
| `0x5004` | 32 | RW1C | `0x0` | `SYS_INT_PEND` — GPU/audio/DMA/MO/pad sources |
| `0x5008` | 32 | RO | `0xC8` | `SYS_CLK_ID` — Sparrow clock (200 MHz code `0xC8`) |
| `0x500C` | 32 | RW | `0x1` | `HBI2_CFG` — 32-bit @ 66 MHz strap (RO on retail) |
| `0x5010` | 32 | RW | `0x0` | `COMPAT_CTL` — Sunrise-in-a-box PAL select, nest-clamp |
| `0x5014` | 32 | RO | board | `BOARD_REV` — Corona / Corona Duo revision code |

`COMPAT_CTL` is Daybreak-owned and is the software latch that ties the whole compat story together: setting bit0 loads the Gen4 PAL image (§9), bit1 clamps nest-2 to 2 KB (§8), bit2 forces the KF2 blitter into KF1-fallback (§11), and bit3 clamps Sanderling-2 to 8-voice mode (§12). Retail firmware sets these atomically the instant `CART_PRESENCE.bit1` (§5) reports a Gen4 Talon cart, then jumps through the Sunrise reset vector — after which the machine, to the running binary, *is* an Astra with a faster bus.

---

## 17. Byte-enable, endianness, and access ordering

HBI/2 preserves HBI/1 transaction semantics: an address phase, a byte-enable field, and the same MMIO decode map — only the data path widened from 16 to 32 bits. Sub-word MMIO writes assert the corresponding byte-enables; the peripheral decoders honor them identically to Astra, so a Gen4 driver issuing 16-bit register writes still works. Little-endian byte order is unchanged. DRAM and VRAM writes are posted (buffered) and require a `VRAM_FLUSH` or a read-back fence before the GPU is guaranteed to observe them; MMIO writes are strongly ordered and retire in program order. These rules are normative in the **HBI Bus Family Protocol Reference** (Manifest #29) and are the reason trapped Gen4/Gen5 MMIO accesses decode correctly two generations later under the Osprey trap window.

---

## 18. Forward-compatibility note

Everything in §3 and the preserved low offsets in §11–§13 is a forward contract, not a Corona convenience. When Meridian (Manifest #16) opens the high map above `0x8000_0000` for its out-of-order Osprey core, it keeps this entire `0x0000_0000`–`0x1FFF_FFFF` region reproduced verbatim so that the back-compat trap window can land emulated Corona and Astra accesses at the addresses tabulated here. The **Gen6 Backward-Compatibility Deep-Dive** (Manifest #36) references these offsets directly. A register moved in this document is a register broken in two future consoles; treat the Astra-offset columns as immutable.

---

## 19. Cross-references

- **Astra Memory Map & MMIO Register Reference** (Manifest #14) — the Gen4 map this one supersets.
- **Meridian Memory Map & MMIO Register Reference** (Manifest #16) — Gen6 high map + preserved low windows.
- **Halcyon Corona Hardware Architecture Overview** (Manifest #2) — HBI/2, VRAM split, MO subsystem, geometry-assist path.
- **HMS-5164 "Sparrow" Programmer's Reference Manual** (Manifest #6) — Scache, GX2, geometry-assist.
- **Kingfisher-2 Graphics Programming Guide** (Manifest #11) — VRAM aperture usage, KF1 fallback.
- **Sanderling & Sanderling-2 Audio DSP Manual** (Manifest #18) — ARAM, voice engine, Gen4 voice-table compat.
- **HSF "Daybreak" Boot ROM & System Software Specification** (Manifest #21) — PAL images, cart detect, `COMPAT_CTL`.
- **HBI Bus Family Protocol Reference** (Manifest #29) — transaction phases, byte-enables, decode invariants.
- **Gen6 Backward-Compatibility Deep-Dive** (Manifest #36) — how Meridian traps these addresses.
- **Field-Failure Postmortem: Corona Halo-MO Sled Wear & Gen4-Cart Contact Corrosion** (Manifest #40) — MO drive and Talon-2 contact field data.

---

*Revision history:* 2.1 (1996-08) — ARAM aperture limit corrected to `0x4807_FFFF` (512 KB exact); `COMPAT_CTL` bit3 documented. 2.0 (1996-05) — first Daybreak-baseline release. — *RTC / EV.*
