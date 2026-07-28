# HSF "Sunrise" Boot ROM & System Software Specification

**Document class:** Boot-ROM / system-software specification
**Applies to:** Halcyon Astra (codename Vega), 4th generation — HMS-1064A-66 "Larke"
**Firmware:** Halcyon System Firmware (HSF) "Sunrise" v1.x
**Image:** 128 KB mask ROM, physical base `0x1FC0_0000`
**Grade:** G4 (foundation firmware — first of the line: Sunrise → Daybreak → Noonlight → Gloaming)
**Maintainer:** Systems/Firmware (R. T. Castellano)

---

## 1. Purpose and standing

Sunrise is the resident boot firmware for every Astra mainboard. It is the first
code the Larke core executes out of reset and the last Halcyon-authored code to
run before a Talon cartridge takes the machine. Everything the firmware line
later becomes is prefigured here: the PALcode dispatch model, the HWRPB handoff
block, the cold-boot stage machine, the cart-detect handshake, and the Kingfisher
easter egg are all introduced by Sunrise and carried forward — widened, never
redefined — by Daybreak, Noonlight, and Gloaming. Read this against the
**Astra Memory Map & MMIO Register Reference** (for exact window bases and
register bit-fields) and the **HMS-1064 "Larke" Programmer's Reference Manual**
(for PALcode privilege semantics and the CALL_PAL gate). The **Astra Developer
SDK & Programming Guide** documents the HABI-1 contract Sunrise establishes at
handoff.

Sunrise is mask ROM, not flash. It is not field-updatable; a Sunrise revision
ships only as a new mainboard mask. Two revisions exist in the field: **v1.0**
(1991 launch boards) and **v1.4** (the 1993 Astra Slim cost-reduced board, which
folds the glue logic into a single ASIC and shortens the DRAM training loop). The
v1.2 and v1.3 designators were internal bring-up steppings and never shipped.
Revision is readable at `HWRPB.fw_rev` after boot; the mask marking `HSF-S-1x`
appears on the ROM die near the etched kingfisher.

---

## 2. ROM image layout

The 128 KB image occupies `0x1FC0_0000`–`0x1FC1_FFFF`, decoded on HBI/1 as a
16-bit, read-only, no-wait-state window (the ROM is slower than DRAM but is only
touched during boot, so the four-cycle access penalty is never on a hot path).
The Larke fetches its reset instruction stream directly from ROM; there is no
shadowing to DRAM until Stage S3 has sized and cleared memory.

| Offset (from `0x1FC0_0000`) | Size | Contents |
|---|---|---|
| `0x0_0000` | 256 B | Reset dispatch stub + PAL_BASE landing pad |
| `0x0_0100` | 30 KB | PALcode image (privileged architecture library) |
| `0x0_7900` | 6 KB | POST / cold-boot stage machine |
| `0x0_9100` | 4 KB | HBI/1 device init tables (KF1, Sanderling, HPort/1) |
| `0x0_A100` | 2 KB | HWRPB template + build stamp |
| `0x0_A900` | 5.5 KB | 4×6 boot font + string table (POST codes, error text) |
| `0x0_C100` | 18 KB | Splash asset (kingfisher logo, 256×192, 4 bpp) |
| `0x1_0800` | 14 KB | Kingfisher-egg asset (animated bird + founder-initials scroll) |
| `0x1_4000` | 46 KB | Reserved / pad (`0xFF`), region-fill for mask uniformity |
| `0x1_FFE0` | 32 B | Image trailer: CRC-32, size, rev, `"SUNRISE"` magic |

The trailer CRC-32 (seed `0xACED_A771`, over `0x0000`–`0x1FFDF`) is verified by
POST Stage S1; a mismatch halts at code **E01** and is the only condition under
which Sunrise refuses to continue, since a corrupt ROM cannot be trusted to
report anything else honestly. The reserved region is `0xFF`-filled rather than
zero so a stuck data line reads as all-ones garbage that trips the CRC rather
than masquerading as valid pad.

---

## 3. PALcode image and entry points

The Larke is a stock-EV4-class dual-issue in-order Alpha; like every Alpha it is
inert without PALcode. Sunrise carries the **console-specific, boot-locked**
PALcode image DEC's covenant requires HMS to author itself. At reset the core
begins executing at `PAL_BASE`, which the reset stub programs to
`0x1FC0_0100`. All privileged events — exceptions, interrupts, and explicit
`CALL_PAL` gate instructions from HABI-1 code — vector to fixed offsets from
`PAL_BASE`.

Architecturally-defined entry offsets (from `PAL_BASE`):

| Offset | Entry | Role in Sunrise |
|---|---|---|
| `0x0000` | RESET | Cold-boot entry; enters Stage S0 |
| `0x0080` | MCHK | Machine-check; latches HBI/1 fault, halts at E04 |
| `0x0100` | ARITH | Arithmetic trap (IEEE + GX MAC overflow) |
| `0x0180` | INTERRUPT | Device/timer interrupt demux |
| `0x0200` | D_FAULT | D-stream MMU / access fault |
| `0x0280` | ITB_MISS | I-stream TB miss fill |
| `0x0300` | DTB_MISS | D-stream TB miss fill |
| `0x0380` | UNALIGN | Unaligned load/store fixup |
| `0x0400` | OPCDEC | Illegal/reserved opcode |
| `0x0480` | FEN | FP-disabled fault (used to lazily enable the FP pipe) |
| `0x2000` | CALL_PAL base | HABI-1 syscall gate dispatch table |

The CALL_PAL table beginning at `PAL_BASE+0x2000` is the frozen HABI-1 syscall
gate. Gate numbers `0x00`–`0x3F` are privileged (memory-management, cache-flush,
`halt`, `draina`, `swpctx`); `0x80`–`0xBF` are the unprivileged HABI-1 calls a
cartridge is permitted to issue (console I/O stubs, `rd_ps`/`wr_ps`, the pad-read
fast path, and the display-list `kick` primitive that fires a KF1 job). These
numbers are law from this point on: the **HABI-1 → HABI-2 ABI Reference &
Migration Guide** freezes them, and the Gen6 back-compat trap window and the
Gen7 three-image compat stack honor them verbatim so a 1991 Astra binary's
`CALL_PAL 0x82` still means the same thing on Zenith silicon fifteen years later.

PALcode runs in PAL mode with I-stream mapping disabled, the D-cache addressed
physically, and interrupts masked below IPL 7; it uses the eight shadow registers
(`R8`–`R14`, `R25`) EV4 reserves for PAL. The **2 KB nest RAM** at the
`0x1F00_0000` alias is used as PALcode's scratch stack during boot, before DRAM
is proven — this is the origin of the nest/aerie scratchpad thread that runs the
length of the line.

---

## 4. Cold-boot sequence

Cold boot is a deterministic seven-stage machine. Each stage writes its code to
the POST latch at MMIO `0x1E00_0F00` (readable by service equipment on the HPort
diagnostic tap; see the **Astra Mainboard Textual Schematic & Board Description**)
before it begins, so a hang localizes to the stage that failed to advance. On a
healthy board the whole sequence completes in roughly **340 ms** at 66 MHz,
splash included; the DRAM training loop dominates.

**Stage S0 — Core bring-up (code `S0`).** Entry at `PAL_BASE+0x0000`. The core
comes up with caches disabled and TB invalid. S0 loads `PAL_BASE`, establishes
the PAL stack in nest RAM, invalidates both 8 KB direct-mapped L1 arrays
(I and D; write-through, so no dirty-line writeback is needed — a deliberate
simplification that survives because there is no L2 to reconcile against), sets
IPL to 7, and clears the GX MAC accumulators. No external bus cycle has occurred
yet.

**Stage S1 — ROM self-test (code `S1`).** CRC-32 over the image body per §2. On
mismatch: latch **E01**, drive the KF1 error color (solid amber via the border
register at `0x1E00_0400`) if the GPU is alive enough to accept it, and halt.
This is the one unrecoverable stop.

**Stage S2 — Memory sizing and training (code `S2`).** The HBI/1 DRAM controller
at `0x1E00_0200` is programmed for fast-page mode, 16-bit, `CAS`-before-`RAS`
refresh at the 33 MHz bus clock. S2 walks the `0x0000_0000` window with a
marching `0x5A5A/0xA5A5` pattern to find the top of physical RAM. On a stock
board this returns exactly **2 MB** (`0x0000_0000`–`0x001F_FFFF`) — the baseline
set in the **Astra RAM-Size Debate (2 MB vs. 4 MB, 1990)** and inherited,
unchanged in base offset, by every later memory map. A short read/write/verify
loop tunes the page-mode timing (the v1.4 Slim ROM shortens this from 96 to 48
passes because the single-ASIC glue has tighter, characterized skew). Failure to
find ≥2 MB or a verify mismatch latches **E02**. On success the low 64 KB is
zeroed to host the HWRPB and the initial HABI-1 stack.

**Stage S3 — Bus and device init (code `S3`).** With DRAM proven, Sunrise copies
the PALcode image from ROM into a locked DRAM region (`0x0001_0000`, 30 KB) and
re-points `PAL_BASE` there, because ROM-resident PALcode would impose the 4-cycle
window penalty on every trap once titles run. It then walks the HBI/1 device init
tables at ROM `0x0_9100`:
- **KF1 (Kingfisher-1, HMS-V210)** at MMIO `0x1E00_0400`: set NTSC 256×224
  (PAL boards select 256×256 by the region strap at `0x1E00_0F04`), clear the
  4 KB line buffer, load the 15-bit-RGB palette RAM, blank to border color. UMA
  framebuffer base is planted at `0x0018_0000` in main RAM.
- **Sanderling DSP (HMS-A08)** at MMIO `0x1E00_0600`: reset the 8 voices, clear
  the 2 KB sample cache, set the ADSR engine idle, master-mute. The audio init
  handshake documented here is the one the **Sanderling & Sanderling-2 Audio DSP
  Manual** treats as canonical.
- **HPort/1** at MMIO `0x1E00_0800`: bring up the synchronous-serial controller,
  enumerate the 2 controller ports, and arm the pad-scan shift clock.

**Stage S4 — Input scan and egg latch (code `S4`).** A full pad snapshot is read
from both HPort/1 ports (see §6 for the egg check performed here). The snapshot is
also stashed in the HWRPB so the launched title can see the boot-time button
state without re-polling.

**Stage S5 — Cart detect (code `S5`).** See §5. On no-cart, Sunrise stays
resident and paints the "insert cartridge" screen rather than halting.

**Stage S6 — Splash and handoff (code `S6`).** Paint the splash (§7), unmute
Sanderling for the two-note boot chime, populate the HWRPB, and jump to the
cartridge entry vector. Control does not return to Sunrise except through the
CALL_PAL gate.

---

## 5. Cartridge detection

The **Talon** cart is mask-ROM, 1–4 MB, memory-mapped at `0x0800_0000` and read
over HBI/1 at **8 MB/s** with zero seek — it executes in place, so "loading" an
Astra title is a jump, not a copy. Detection is a four-step handshake at Stage S5:

1. **Presence.** Read the cart-detect line in the HPort status register
   (`0x1E00_0804`, bit 0), a physical pin grounded by an inserted cart's edge
   connector. Deasserted → no cart → paint the resident "insert cartridge"
   screen and idle, re-polling every VBLANK. Never halt: a coverless Astra on a
   store shelf must sit on the splash indefinitely.

2. **Header read.** Fetch the 256-byte Talon header at `0x0800_0000`. Its layout
   (frozen by the **Astra Developer SDK & Programming Guide**, cart-mastering
   chapter): magic `"TALON1\0\0"`, ROM size code (1/2/4 MB), region byte,
   HABI-1 minimum-revision byte, entry vector (word at `+0x20`), title/vendor
   strings, save-SRAM present flag, and a header checksum at `+0xFC`.

3. **Validate.** Verify magic and header checksum; confirm the size code matches
   the address-line aliasing seen when reading `0x0800_0000 + size` (a 1 MB cart
   aliases back to its base — Sunrise uses that fold to reject a mismatched size
   byte). A bad magic or checksum latches **E05** and paints a "cartridge
   unreadable — reseat" message; a region mismatch latches **E06**. Neither is a
   hard halt: eject-and-retry re-enters S5.

4. **Save-SRAM arm.** If the header's save flag is set, Sunrise probes the
   optional on-cart battery-backed SRAM at `0x0800` within the cart's high
   window, reads its own 8-byte signature, and if absent formats it. The result
   is reported to the title via `HWRPB.save_present`.

The presence line and the header-magic convention established here are exactly
what the Gen5 **Daybreak** firmware's back-compat path keys on: when Daybreak
sees a Talon cart in the retained **Talon-2** slot, it swaps in the
"Sunrise-in-a-box" compatibility PALcode and hands the machine to a KF1-fallback
render path — the mechanism the **HSF "Daybreak" Boot ROM & System Software
Specification** documents. So this handshake is not merely Gen4 plumbing; it is
the seam every later back-compat layer cuts along.

---

## 6. The Kingfisher easter egg

Sunrise is the origin of the line's recurring boot egg. During Stage S4, before
cart detect, Sunrise reads both HC-1 "Merlin pad" ports and tests port 1 for the
canonical combination:

> **Down + Select + both secondary buttons** held at cold boot.

The Merlin pad exposes a D-pad, four face buttons, two secondary buttons, and
Select/Start over HPort/1; the egg mask is therefore
`PAD_DOWN | PAD_SELECT | PAD_SEC1 | PAD_SEC2` (`0x0231` in the HPort snapshot
bit-order defined in the **Astra Memory Map & MMIO Register Reference**). The
test is an exact-match on those four bits with all face buttons and Start
released, debounced across two consecutive VBLANK reads (~33 ms) to reject a
transient during power-on contact bounce.

On match, Sunrise diverts Stage S6: instead of the plain splash it decodes the
14 KB egg asset at ROM `0x1_0800` and runs the sequence — the common kingfisher
(*Alcedo atthis*, the "halcyon" bird that is the company mascot and is etched on
the Larke die) unfolds its wings across the KF1 framebuffer while the seven
founders' initials scroll beneath: the ex-DEC core out of Hudson and Maynard,
led by architecture (E.V.) and systems/firmware (R.T.C.), the "Cass" whose habits
recur through the whole line. Sanderling plays a four-voice arpeggio from the
2 KB sample cache. The sequence runs ~4 s, then falls through to normal cart
handoff — the egg delays boot, it never blocks it.

The trigger is deliberately identical on all four consoles, and the compat layers
preserve it: booting an Astra Talon title on a Meridian or Zenith still yields the
**Gen4** kingfisher, because the Sunrise-derived compat PALcode is what's live.
This makes the egg the canonical field diagnostic — "is the compat PALcode
actually running?" — that the Gen6 and Gen7 back-compat deep-dives and the
**Service & Repair Manual: Zenith** all lean on. If the egg draws in the old
console's exact style, the right image is resident; if it draws in the host
console's style or not at all, the compat stack failed to load. Sunrise is where
that contract is born.

---

## 7. Splash, HWRPB, and handoff

The default splash (no egg) is the 18 KB, 256×192, 4-bpp kingfisher logo at ROM
`0x0_C100`, blitted by KF1 into the UMA framebuffer at `0x0018_0000` and held for
~1.2 s under the two-note Sanderling chime. PAL boards center the same asset in
the taller 256×256 field. The border register is set to Halcyon dusk-blue
(`0x1F` in the 15-bit palette's blue channel) unless an error color has overridden
it.

Immediately before handoff Sunrise finalizes the **HWRPB** (Hardware Restart
Parameter Block) at `0x0000_2000` in low RAM — the Alpha console handoff block,
here in its first and smallest form. The Sunrise HWRPB carries: firmware magic and
`fw_rev` (`1.0`/`1.4`); CPU type/variation (Larke, 66 MHz); the sized memory
descriptor (2 MB base region); the relocated `PAL_BASE` (`0x0001_0000`); the KF1
framebuffer base and mode; the HPort port map and the Stage-S4 pad snapshot; the
cart descriptor (base `0x0800_0000`, size, region, `save_present`); and the
HABI-1 entry contract. The launched title reads exactly one structure to learn
the whole machine. Later firmwares grow the HWRPB (Daybreak adds the MO/cart
selector, Noonlight adds the flash-image table and Halcyon Net descriptor,
Gloaming adds the three-image compat selector and HDD map), but every field
Sunrise defines keeps its offset and meaning — the block is append-only for the
life of the line.

Handoff is a `CALL_PAL swpctx` into the cartridge context followed by a jump to
the header's entry vector at IPL 0, FP disabled (lazily enabled on first FEN
fault), caches enabled, and the GX MAC group live. From this instant the machine
belongs to the title; Sunrise persists only as PALcode behind the CALL_PAL gate
and as the trap handlers at `PAL_BASE`.

---

## 8. Error codes and forward notes

POST codes are latched at `0x1E00_0F00` and, where the GPU is alive, rendered as
text from the boot font: **E01** ROM CRC fail (hard halt); **E02** memory sizing/
verify fail; **E04** machine-check / HBI/1 fault; **E05** cart header unreadable;
**E06** cart region mismatch. E05/E06 are recoverable by reseat/eject; only E01
and a persistent E02 are terminal. The **Astra & Corona Consolidated Errata
Sheet** records the two known Sunrise silicon-interaction bugs: the v1.0 DRAM
training loop's sensitivity to a marginal refresh strap on early boards (fixed by
the v1.4 shortened-and-recharacterized loop) and a GX-MAC accumulator that S0
must explicitly clear because EV4's reset leaves it undefined — omitted in the
first mask, caught in bring-up, and the reason S0 zeroes it to this day.

Sunrise sets the pattern the rest of the firmware line elaborates rather than
replaces: PAL-first boot, a deterministic staged POST with a latched code per
stage, an append-only HWRPB handoff, a header-magic cart handshake that doubles
as the back-compat seam, and the Kingfisher egg as both signature and diagnostic.
Daybreak carries it in a box; Noonlight makes it field-updatable; Gloaming wraps
it in a menu OS. None of them move the ROM window off `0x1FC0_0000`.
