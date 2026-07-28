# Meridian Memory Map & MMIO Register Reference

**Manifest #16 · Document class:** Memory-map / register reference
**Platform:** Halcyon **Meridian** (codename **Antares**), 6th generation, launched 2000
**Silicon of record:** HMS-6264C-600 "Osprey" · Kingfisher-3 (KF3 / HMS-V630) · Plover DSP (HMS-A64)
**Firmware of record:** HSF "Noonlight" v3.x (2 MB field-updatable flash)
**Revision:** 3.2 · Supersedes 3.1 (corrects `PLV_IRQMASK` reset value; see §11)
**Companion documents:** #3 *Halcyon Meridian Hardware Architecture Overview*; #7 *HMS-6264 "Osprey" Programmer's Reference Manual*; #12 *Kingfisher-3 (KF3) Graphics Programming Guide*; #19 *Plover / Plover-2 Programmable Audio DSP Manual*; #22 *HSF "Noonlight" Field-Updatable Firmware Specification*; #29 *HBI Bus Family Protocol Reference (HBI/1–HBI/4)*; #36 *Gen6 Backward-Compatibility Deep-Dive*.

---

## 1. Scope and addressing model

This reference defines the Meridian physical address space as decoded by the Osprey system port and the HBI/3 fabric. Three concerns dominate and are treated in order of engineering weight:

1. The **native high memory map above `0x8000_0000`**, introduced with the line's first out-of-order core and consumed by HABI-2 software.
2. The **verbatim-preserved legacy windows in `0x0000_0000`–`0x1FFF_FFFF`**, retained byte-for-byte from Astra (G4) and Corona (G5) so that addresses issued by trapped Gen4/Gen5 code decode to the same devices, at the same offsets, they always did. This is the load-bearing invariant of the whole document; §7 is its center.
3. The **HBI/3 split-transaction MMIO decode** and the **Plover/KF3 register banks** reached through it.

Osprey implements a **40-bit physical address space** (1 TiB), a superset of the EV6-class port it derives from. The console platform, however, decodes only a canonical **32-bit platform window** (`PA[31:0]`), with `PA[39:32]` required to be zero for any access that is not a coherent cache probe; a non-zero high field raises a `MCHK` platform machine-check (Osprey PRM #7 §9.4). Every address in this document is a 32-bit platform physical address (PPA). Alpha virtual translation, the KSEG/KSEG0 mapping, and PALcode-mode addressing are the province of the Osprey PRM (#7) and are not repeated here.

All MMIO is **big-endian byte-lane ordered** on HBI, consistent with HBI/1 and HBI/2 (see #29 §2). Registers are little-endian in their bitfield numbering below (bit 0 = LSB) but are transported over HBI in the frozen byte-enable encoding inherited from Gen4; the trap window relies on this identity, which is why it was never "cleaned up."

---

## 2. Top-level physical map

| PPA range | Size | Region | Populated | Attr |
|---|---|---|---|---|
| `0x0000_0000`–`0x1FFF_FFFF` | 512 MiB | **Legacy compat window** (G4/G5 verbatim) | sparse | see §7 |
| `0x2000_0000`–`0x7FFF_FFFF` | 1.5 GiB | Reserved — decode abort (`MCHK`) | — | — |
| `0x8000_0000`–`0x83FF_FFFF` | 64 MiB | **Native system DDR aperture** (32 MiB populated + 32 MiB alias) | yes | WB, coherent |
| `0x8400_0000`–`0x87FF_FFFF` | 64 MiB | Aerie scratchpad + prefetch-DMA window | yes | WT, non-coh |
| `0x8800_0000`–`0x8FFF_FFFF` | 128 MiB | Reserved (future DDR expansion; asserts on rev-B 733 MHz SKUs) | no | — |
| `0x9000_0000`–`0x97FF_FFFF` | 128 MiB | **KF3 VRAM aperture** (32 MiB DDR VRAM + mirrors) | yes | WC, non-coh |
| `0x9800_0000`–`0x9BFF_FFFF` | 64 MiB | KF3 command FIFO + push-buffer window | yes | WC, non-coh |
| `0xA000_0000`–`0xAFFF_FFFF` | 256 MiB | **HBI/3 MMIO super-region** (device banks, §4) | sparse | UC |
| `0xB000_0000`–`0xBFFF_FFFF` | 256 MiB | Plover ARAM aperture (2 MiB + mirrors) | yes | WC, non-coh |
| `0xC000_0000`–`0xFDFF_FFFF` | ~992 MiB | Reserved — decode abort | — | — |
| `0xFE00_0000`–`0xFE1F_FFFF` | 2 MiB | **Noonlight flash** (boot ROM, high alias) | yes | UC, RO |
| `0xFE20_0000`–`0xFFFF_FFFF` | ~30 MiB | Platform CSR / HBI/3 config / reset block | sparse | UC |

Attr key: WB write-back, WT write-through, WC write-combining, UC uncached, RO read-only, non-coh not snooped by the Osprey L2.

The 32 MiB of unified **DDR SDRAM @ 200 MHz** (128-bit, **6.4 GB/s**, HBI/3) is physically single-ported into the fabric; it appears once at `0x8000_0000` and again as a non-cacheable alias at `0x8200_0000` for uncached descriptor rings. Software must never assume the alias is coherent with the L2. VRAM is a **separate 32 MiB DDR array on the 128-bit / 5.3 GB/s KF3 bus** and is *not* part of the unified pool; the two are bridged only by KF3 DMA and the HBI/3 split-transaction path (§4).

---

## 3. Native high memory (above `0x8000_0000`)

### 3.1 System DDR aperture

The OoO core reaches main memory through `0x8000_0000`. Because Osprey is the line's first renamed, speculative machine (80-entry ROB, tournament predictor — #7 §3), the platform enforces a strong-ordering fence class on the *aliased* uncached view at `0x8200_0000`: an `MB` (memory barrier) drains the store buffer to the HBI/3 request queue before any uncached load is allowed to retire. Cached traffic through `0x8000_0000` uses the normal EV6 coherence rules.

### 3.2 Aerie scratchpad window

| Offset from `0x8400_0000` | Size | Name | Access | Notes |
|---|---|---|---|---|
| `+0x00_0000` | 32 KiB | `AERIE_RAM` | R/W | The 32 KiB software-managed scratchpad. Physically SRAM on the Osprey die. |
| `+0x00_8000` | 96 KiB | (mirror) | R/W | Aliases of the 32 KiB array; wrap on `PA[16:15]`. |
| `+0x01_0000` | — | `AERIE_PFCTL` | R/W | Prefetch-DMA control (see below) |
| `+0x01_0008` | — | `AERIE_PFSRC` | R/W | DMA source PPA (must lie in DDR aperture) |
| `+0x01_0010` | — | `AERIE_PFLEN` | R/W | Byte count, 32-byte granular |
| `+0x01_0018` | — | `AERIE_PFSTAT` | RO | bit0 BUSY, bit1 ERR, bit2 DONE (W1C via PFCTL) |

The aerie is the direct architectural descendant of the Astra 2 KB "nest RAM" and Corona's 16 KB "nest-2" (see the lineage note in #3 §1.4 and #44). Its role is unchanged — tight display-list and audio-mix loops — but Osprey adds **explicit prefetch DMA**: writing a source PPA to `AERIE_PFSRC`, a length to `AERIE_PFLEN`, then `GO` (bit0) to `AERIE_PFCTL` streams from DDR into scratch without polluting L1/L2. The window is write-through and *not* snooped; engine code that DMAs a vertex block into the aerie must issue an `MB` before consuming it, exactly as documented for Corona's nest-2-to-GPU DMA, so that porting from G5 requires no algorithmic change.

`AERIE_PFCTL` (32-bit, reset `0x0000_0000`):

| Bits | Field | Reset | Meaning |
|---|---|---|---|
| 0 | GO | 0 | Launch DMA using SRC/LEN; self-clears on completion |
| 1 | DIR | 0 | 0 = DDR→aerie, 1 = aerie→DDR (write-back of computed data) |
| 2 | IRQEN | 0 | Raise `HBI3_IRQ[6]` on DONE |
| 3 | CLR | 0 | Write-1 clears PFSTAT.DONE and PFSTAT.ERR |
| 15:8 | CHAN | 0 | Channel tag echoed into the HBI/3 transaction ID (§4) |
| 31:16 | — | 0 | Reserved, must-be-zero |

---

## 4. HBI/3 split-transaction MMIO decode

HBI/3 is the first **split-transaction** member of the bus family: the address/request phase and the data/response phase are decoupled and matched by an 8-bit **transaction ID (TID)**. This preserves the HBI/1 transaction *semantics* — same address-phase layout, same byte-enable encoding (#29 §2.3) — while letting the OoO core keep up to **16 requests in flight** to slow MMIO targets without stalling the core port. The decode map below is what the platform address decoder (`PADEC`) matches on the request phase.

MMIO super-region `0xA000_0000` device banks:

| Bank base | Size | Device | TID class |
|---|---|---|---|
| `0xA000_0000` | 64 KiB | **KF3 control** (HMS-V630) — §5 | 0x0–0x3 |
| `0xA001_0000` | 64 KiB | **Plover** (HMS-A64) — §6 | 0x4–0x5 |
| `0xA002_0000` | 4 KiB | HBI/3 fabric CSR (`HBI3_*`) | 0x6 |
| `0xA003_0000` | 4 KiB | HPort/3 host controller (USB-derived 12 Mb/s) | 0x7 |
| `0xA004_0000` | 4 KiB | Aperture DVD drive (HMS-D47) register file | 0x8 |
| `0xA005_0000` | 1 KiB | Acorn flash memory-card slot (8 MB) | 0x9 |
| `0xA006_0000` | 1 KiB | Interrupt distributor (`INTD_*`) | — |
| `0xA007_0000` | 256 B | Real-time clock / power (`RTC_*`) | — |
| `0xA008_0000`–`0xA00F_FFFF` | — | Reserved | — |

### 4.1 Transaction-ID and split-response registers

`HBI3_CFG` (`0xA002_0000`, 32-bit, reset `0x0000_0031`):

| Bits | Field | Reset | Meaning |
|---|---|---|---|
| 3:0 | MAXREQ | 0x1 | Outstanding-request ceiling minus 1 (0x1→2 … 0xF→16) |
| 5:4 | SPLIT | 0x3 | 0 = force in-order (G5 compat), 3 = full split |
| 6 | BEMODE | 0 | Byte-enable encoding: 0 = HBI/1-frozen, 1 = compact (never used on Meridian) |
| 7 | — | 0 | Reserved |
| 15:8 | RETRYTMO | 0x00 | Split-response timeout in 1024-cycle ticks; 0 = disabled |
| 31:16 | — | 0 | Reserved |

Setting `SPLIT = 0` demotes the fabric to strict request/response ordering; the **back-compat trap window uses exactly this mode** (§7, §8) while replaying a trapped Gen4/Gen5 MMIO burst, because Astra/Corona software was written against a non-split bus and can observe ordering that full HBI/3 would otherwise reorder. This is the single most important compatibility knob on the machine and is toggled per-trap by Noonlight's compat PALcode, not left to the title.

`HBI3_TIDSTAT` (`0xA002_0010`, RO): bit *n* set = TID *n* outstanding. `HBI3_ERR` (`0xA002_0018`): captures the PPA and TID of the first split-response timeout or decode-abort since last clear; W1C on bit31.

---

## 5. KF3 register bank (HMS-V630)

KF3 occupies `0xA000_0000`–`0xA000_FFFF`. It is a 4-pixel-pipe, 2-texture-per-pass, per-pixel-fog part with a hardware T&L unit named **Talon-TL** — the third recurrence of the "Talon" name in the line (Gen4 cartridge → Gen5 "Talon-2" save slot → Gen6 Talon-TL transform unit; see #12 §1 and the lineage essay #41). Pixel and geometry programming lives in #12; only the memory-mapped control surface is defined here.

| Offset | Name | Access | Reset | Function |
|---|---|---|---|---|
| `0x0000` | `KF3_ID` | RO | `0x630_0002` | Device ID / rev (V630, silicon rev 2) |
| `0x0004` | `KF3_CTL` | R/W | `0x0000_0000` | Master control (below) |
| `0x0008` | `KF3_STAT` | RO | `0x0000_0001` | bit0 IDLE, bit1 FIFO_FULL, bit2 VBLANK, bit3 TLBUSY |
| `0x0010` | `KF3_FIFO_BASE` | R/W | `0x9800_0000` | Push-buffer base PPA (must be in FIFO window) |
| `0x0014` | `KF3_FIFO_PUT` | R/W | `0x0000_0000` | Producer offset (ring, 4-byte units) |
| `0x0018` | `KF3_FIFO_GET` | RO | `0x0000_0000` | Consumer offset |
| `0x0020` | `KF3_VRAM_CFG` | R/W | `0x0000_0002` | VRAM timing / 32 MiB size code |
| `0x0028` | `KF3_TL_CTL` | R/W | `0x0000_0000` | Talon-TL enable, clip mode, GX3-feed select |
| `0x0030` | `KF3_DISP_BASE` | R/W | `0x9000_0000` | Scanout framebuffer base (VRAM PPA) |
| `0x0034` | `KF3_DISP_CFG` | R/W | `0x0000_0143` | Resolution/pixel-format/interlace |
| `0x0040` | `KF3_FOG_CTL` | R/W | `0x0000_0000` | Per-pixel fog table select + density |
| `0x0080` | `KF3_COMPAT` | R/W | `0x0000_0000` | **KF2/KF1 fallback pipe enable** (below) |
| `0x00C0` | `KF3_IRQ` | R/W1C | `0x0000_0000` | Interrupt status/clear |
| `0x00C4` | `KF3_IRQEN` | R/W | `0x0000_0000` | Interrupt enable mask |

`KF3_CTL` (reset `0x0000_0000`):

| Bits | Field | Meaning |
|---|---|---|
| 0 | EN | Master enable |
| 1 | RST | Soft reset (self-clears) |
| 2 | MTEX | Multitexture (2 tex/pass) enable |
| 3 | CUBE | Cube-map addressing enable |
| 6:4 | PIPES | Active pixel pipes minus 1 (reset config = 4 pipes → `0b011`) |
| 8 | PPFOG | Per-pixel fog enable |
| 31:16 | — | Reserved |

`KF3_COMPAT` is where two-generations-back rendering lives. KF3 retains, in silicon, KF2's textured-triangle/Z path and KF1's sprite/blit engine (#12 §9). When Noonlight's compat PALcode boots a Corona (KF2) or Astra (KF1) title, it writes:

| Bits | Field | Meaning |
|---|---|---|
| 1:0 | FALLBACK | 0 = native KF3, 1 = KF2 triangle path, 2 = KF1 sprite/blit path |
| 2 | SPRITE_LB | Route sprite writes through the 4 KB KF1-emulated line buffer |
| 3 | ZLEGACY | Use KF2 16-bit Z semantics (disables KF3 24-bit Z) |
| 7:4 | PALSEL | Legacy 4096-color palette bank (KF1 mode) |

Selecting FALLBACK ≠ 0 also forces `HBI3_CFG.SPLIT = 0` for VRAM traffic, so that the legacy blitter's ordering assumptions hold. This is the graphics half of the same preservation contract §7 describes for main memory.

---

## 6. Plover register bank (HMS-A64)

Plover is the line's **first user-programmable audio DSP** — 64 voices, 48 kHz, microcode-driven, with hardware AC-3 decode and a Dolby-style 5.1 downmix, backed by **2 MB ARAM** at `0xB000_0000` (see #19 for the microcode model). It runs Sanderling-2 (Corona) voice tables from a compatibility microcode bank, which is the audio leg of back-compat.

| Offset (from `0xA001_0000`) | Name | Access | Reset | Function |
|---|---|---|---|---|
| `0x0000` | `PLV_ID` | RO | `0xA64_0003` | Device / rev |
| `0x0004` | `PLV_CTL` | R/W | `0x0000_0000` | Run/halt, microcode-bank select |
| `0x0008` | `PLV_STAT` | RO | `0x0000_0001` | bit0 HALTED, bit1 UCODE_OK, bit2 AC3_LOCK |
| `0x0010` | `PLV_UCODE_BASE` | R/W | `0x0000_0000` | ARAM PPA of microcode image |
| `0x0014` | `PLV_UCODE_GO` | W | — | Load + verify microcode; result in STAT.UCODE_OK |
| `0x0020` | `PLV_VOICE_EN` | R/W | `0x0000_0000` | 64-bit voice-enable, low word |
| `0x0024` | `PLV_VOICE_EN_HI` | R/W | `0x0000_0000` | high word (voices 32–63) |
| `0x0030` | `PLV_MIXCFG` | R/W | `0x0000_0005` | Output topology (5.1 / stereo / compat 2ch) |
| `0x0038` | `PLV_AC3_CTL` | R/W | `0x0000_0000` | Hardware AC-3 decode enable + stream base |
| `0x0040` | `PLV_DMA_CTL` | R/W | `0x0000_0000` | ARAM↔DDR streaming DMA over HBI/3 |
| `0x0080` | `PLV_COMPAT` | R/W | `0x0000_0000` | Sanderling-2 compat bank select |
| `0x00C0` | `PLV_IRQ` | R/W1C | `0x0000_0000` | Interrupt status/clear |
| `0x00C4` | `PLV_IRQMASK` | R/W | `0x0000_00FF` | Interrupt mask (all 8 sources masked at reset) |

**Erratum reference:** revision 3.1 of this document listed `PLV_IRQMASK` reset as `0x0000_0000` (all sources *un*masked). Silicon masks all eight at reset (`0x0000_00FF`); firmware must explicitly clear the mask bits it wants live. Corrected here; cross-listed in #34 *Meridian Errata Sheet* as OSP-KF3-PLV-017.

Writing `PLV_COMPAT.BANK = 1` swaps in the Sanderling-2 microcode personality: voice-table fetch reverts to the Corona 512 KB ARAM addressing stride, and the 8-tap FIR per voice is emulated on the programmable pipe. Astra ("Sanderling-1") 8-voice ADPCM is served through the *same* compat bank with a further stride/format shim loaded by PALcode; there is no dedicated Sanderling-1 personality in HMS-A64 silicon.

---

## 7. Legacy low windows — the preserved compat map (`0x0000_0000`–`0x1FFF_FFFF`)

This is the section every other section defers to. The entire lower **512 MiB** of the platform physical space is reserved for, and decodes exactly as, the Astra (G4) and Corona (G5) maps did. Nothing native to Meridian is placed here. The reason is mechanical, not sentimental: the **back-compat trap window** in Osprey PALcode (#7 §11; #36 §3) catches HABI-1 syscalls *and raw Gen4/Gen5 MMIO physical addresses* and re-vectors them. For the MMIO leg to work, a Gen4 title that stores to the GPU control port at its original address must land on decode logic that recognizes that address. Had Meridian relocated the legacy devices, every one of those thousands of hard-coded addresses would have had to be rewritten at trap time; instead the address *is* the routing key.

The preserved base offsets, carried verbatim from the Astra map (#14) and grown-but-rebased Corona map (#15):

| PPA | Size (G4 / G5 view) | Legacy device | Preserved from |
|---|---|---|---|
| `0x0000_0000` | 2 MiB (G4) / 4 MiB (G5) | Legacy system RAM image | #14, #15 |
| `0x0800_0000` | 1–4 MiB | **Talon cart window** (mask-ROM XIP) | #14 |
| `0x1E00_0000` | 1 MiB | **Legacy MMIO** (KF1/KF2 GPU, Sanderling audio, HPort pad regs) | #14, #15 |
| `0x1F00_0000` | 2 KiB (G4) / 16 KiB (G5) | **Nest-RAM alias** (nest / nest-2) | #14, #15 |
| `0x1FC0_0000` | 128 KiB (G4) / 512 KiB (G5) | **Legacy boot ROM** (Sunrise / Daybreak image) | #14, #15 |

Key preservation invariants — none of these may be changed by any Meridian document (they are frozen by the canon bible and by #29 §3):

- **Base offsets are identical.** `0x1E00_0000` is the legacy MMIO base on Astra, on Corona, and here. Corona grew each window's *size* but never moved a *base*; Meridian inherits that discipline. See #15 §2 for the Corona side of this contract.
- **The RAM image at `0x0000_0000` is not the native pool.** Trapped code sees a 2 MiB (Astra) or 4 MiB (Corona) view that PALcode backs with a carve-out of native DDR, mapped so that low-address wrap and mirror behavior match the original silicon. The trap window installs the size (2 vs 4 MiB) from the detected title generation.
- **Talon cart XIP still decodes at `0x0800_0000`.** Meridian has no cartridge connector, but the address is preserved so that the Gen4/Gen5 HLE cart-image loader (#36 §4) can serve a mounted cart image at the address the title expects. The 8 MB/s zero-seek execute-in-place timing is *emulated*, not physical.
- **Legacy MMIO byte-enable encoding is the HBI/1-frozen form.** This is why `HBI3_CFG.BEMODE` exists and is pinned to 0; the trapped store's byte lanes must be interpreted the way Gen4 hardware did.
- **The nest/nest-2 alias at `0x1F00_0000` is honored** so that display-list loops written against the fixed nest window run unmodified. On Meridian these accesses are re-vectored into a reserved slice of the aerie (§3.2); the alias makes the redirection invisible to the title.

The `0x2000_0000`–`0x7FFF_FFFF` gap above the legacy window is a hard decode-abort. Any native (HABI-2) access there is a bug and raises `MCHK`; any *trapped* access there means a Gen4/Gen5 title touched an address outside the preserved set, which #36 §7 treats as an unemulated-MMIO fault and logs to the compat trace ring.

---

## 8. Back-compat trap window interaction

The trap window is a PALcode facility, fully specified in the Osprey PRM (#7 §11) and exercised in the Gen6 back-compat deep-dive (#36). From the memory map's perspective, three CSRs steer it:

| PPA | Name | Function |
|---|---|---|
| `0xFE20_0100` | `CMPT_MODE` | 0 = native, 1 = Corona (Daybreak) compat, 2 = Astra (Sunrise) compat |
| `0xFE20_0108` | `CMPT_TRAPBASE` | PPA of the HLE handler dispatch table |
| `0xFE20_0110` | `CMPT_MMIO_MASK` | Which legacy MMIO sub-ranges trap to HLE vs. pass to fallback silicon |

When `CMPT_MODE ≠ 0`, PADEC arms a shadow decoder over `0x0000_0000`–`0x1FFF_FFFF`: reads and writes in the preserved windows either (a) hit KF3/Plover **fallback personalities** directly (fast path — sprite blits, Sanderling-2 voices), or (b) trap to a Noonlight HLE handler whose PPA comes from `CMPT_TRAPBASE`, per the bit set in `CMPT_MMIO_MASK`. The mode also forces `HBI3_CFG.SPLIT = 0` globally so that the non-split ordering Gen4/Gen5 software assumes is restored (see §4.1). The canonical "is compat live?" check is the **Kingfisher easter egg** — Down + Select + both secondary buttons at cold boot must still draw the *Gen4* kingfisher and scroll the seven founders' initials when an Astra title is mounted; #36 §8 and the service manual (#45) use this as the definitive compat-PALcode liveness diagnostic.

---

## 9. Boot ROM, firmware, and platform CSRs

**Noonlight** (HSF v3.x) lives in **2 MB field-updatable flash** — the line's first updatable boot ROM — aliased at `0xFE00_0000` and reset-vectored per Osprey PALcode. It carries both **Daybreak-compat** and **Sunrise-compat** PALcode images (the two prior firmwares, whose original ROMs decoded at `0x1FC0_0000` in their own eras). The flash-update protocol, image layout, and the Halcyon Net stack are specified in #22; the map only exposes the programming window.

| PPA | Name | Access | Function |
|---|---|---|---|
| `0xFE00_0000` | Noonlight image | RO (UC) | Boot ROM, 2 MiB |
| `0xFE20_0000` | `FLASH_CTL` | R/W | Erase/program state machine, write-enable key |
| `0xFE20_0008` | `FLASH_STAT` | RO | bit0 BUSY, bit1 WERR, bit2 LOCKED |
| `0xFE20_0200` | `RESET_CAUSE` | RO | Power-on / watchdog / soft / compat-fault cause |
| `0xFE20_0208` | `WDOG_CTL` | R/W | Watchdog reload / enable |
| `0xFE30_0000` | `PLL_CTL` | R/W | Osprey 600 MHz core PLL, HBI/3 200 MHz divider |

`FLASH_CTL` requires the write-enable key `0x_A64_C0DE` (a Cass-Castellano signature constant — the "C0DE" tail recurs across the line's lock registers) in bits [31:8] before any erase bit is honored; a mismatched key leaves `FLASH_STAT.LOCKED` set. This guards against a runaway OoO store speculatively bricking the firmware — an early Osprey bring-up hazard recorded in #34.

---

## 10. Peripheral banks: HPort/3, Aperture, Acorn

These are summarized here for decode completeness; full programming models are in the Meridian SDK (#26) and the architecture overview (#3).

**HPort/3** (`0xA003_0000`) is USB-derived 12 Mb/s serial that still speaks HPort/2 framing for old pads (#3 §5). The register file exposes four root ports for the four built-in HC-3 "Harrier" controller connectors (dual analog sticks, analog face buttons, rumble). `HP3_PORTSTAT` (`0xA003_0010`) reports per-port attach/speed; `HP3_RUMBLE[0..3]` (`0xA003_0040`+) drive the Harrier actuators.

**Aperture DVD** (`0xA004_0000`, drive HMS-D47) — 4.7 GB, 11 MB/s (8×), region-coded, dual-pickup sled that also reads Corona **Halo-MO** discs for back-compat. `APR_CMD`/`APR_STAT` present an ATAPI-like packet interface; `APR_SLED` selects the DVD or MO pickup. When `CMPT_MODE = 1` and a Halo-MO disc is mounted, the trap window points the Gen5 optical HLE at this bank.

**Acorn** memory card (`0xA005_0000`) — 8 MB removable flash on HPort. `ACN_STAT` reports presence/write-protect; `ACN_WIN` maps a 64 KiB paging window into the card for save-data I/O.

**Interrupt distributor** (`0xA006_0000`) aggregates KF3, Plover, HPort/3, Aperture, aerie-DMA, HBI/3-error, watchdog, and RTC sources into the Osprey `IRQ`/`MCHK` lines. `INTD_PENDING` / `INTD_MASK` / `INTD_EOI` follow the frozen HBI interrupt-acknowledge protocol of #29 §4 so that the Gen4/Gen5 interrupt shims map cleanly.

---

## 11. Reset state, ordering rules, and revision notes

At cold reset the platform comes up with: `CMPT_MODE = 0` (native), `HBI3_CFG = 0x0000_0031` (2 outstanding, full split), `KF3_CTL = 0`, `PLV_CTL` halted with `PLV_IRQMASK = 0x0000_00FF`, flash `LOCKED`. Noonlight PALcode then (a) sizes DDR, (b) programs `PLL_CTL` to 600 MHz core / 200 MHz HBI/3, (c) draws the boot splash and arms the Kingfisher egg, and (d) if a legacy title is detected, sets `CMPT_MODE`, loads the matching compat PALcode image, and pins `HBI3_CFG.SPLIT = 0`.

**Ordering summary for driver authors:**

1. Uncached MMIO stores through `0xA000_0000` are posted; read back the same register or issue `MB` before assuming completion.
2. Aerie prefetch-DMA and Plover/KF3 DMA are non-coherent; fence with `MB` between DMA completion and CPU consumption.
3. Never place native HABI-2 data below `0x2000_0000`; that space belongs to the preserved compat map and its decode is shadowed whenever compat mode is armed.
4. Do not rely on split reordering for legacy-window traffic; the platform forces in-order there, and future silicon (the Zenith HBI/3 legacy bridge, #17) preserves this same guarantee.

**Forward note.** The Zenith (G7, Polaris) platform moves native memory onto an on-die controller and the HBI/4 router fabric, but **retains an external HBI/3 bridge specifically to keep this legacy peripheral MMIO decode alive** for three-generation back-compat; the `0x0000_0000`–`0x1FFF_FFFF` preservation contract defined here is inherited unchanged by #17 *Zenith Memory Map & Router Fabric Reference*. The map you are reading is, in that sense, load-bearing two generations forward.

**Revision history.** 3.0 (2000) initial. 3.1 (2001) added `HBI3_ERR` capture fields. 3.2 (2002) corrected `PLV_IRQMASK` reset (OSP-KF3-PLV-017, #34) and documented the rev-B 733 MHz-SKU reservation at `0x8800_0000` (kept off canonical spec; base Meridian remains 600 MHz).
