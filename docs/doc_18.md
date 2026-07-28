# Sanderling & Sanderling-2 Audio DSP Manual

**Manifest #18 · Audio-DSP Manual · Gen4 (Astra / HMS-A08) ⇄ Gen5 (Corona / HMS-A16)**
**Halcyon Microsystems — Halcyon Entertainment Systems division · Internal Engineering Documentation**
**Applies to:** Sanderling silicon rev A2–A4 (Astra, Astra Slim); Sanderling-2 rev B1–B3 (Corona, Corona Duo)

This manual documents the two first-family Halcyon wavetable audio processors — **Sanderling (HMS-A08)** shipped in Astra (Vega, 1991) and **Sanderling-2 (HMS-A16)** shipped in Corona (Rigel, 1996) — and the voice-table compatibility contract that lets Corona's Daybreak firmware play back Astra Talon-cart audio unmodified. Both parts are fixed-function wavetable engines; neither is user-microcode-programmable. That break comes one generation later with **Plover (HMS-A64)**, covered in *Manifest #19: "Plover / Plover-2 Programmable Audio DSP Manual."* Read this alongside *Manifest #14: "Astra Memory Map & MMIO Register Reference"* and *Manifest #15: "Corona Memory Map & MMIO Register Reference"* for the authoritative MMIO decode; register offsets quoted here are relative to the audio blocks those documents place.

---

## 1. Sanderling (HMS-A08) — The Astra Voice Engine

### 1.1 Overview and system placement

Sanderling is a single-die 8-voice PCM/ADPCM wavetable mixer with a hardware ADSR envelope generator per voice, a 2 KB on-chip sample cache, and a stereo output stage. It carries no FM operator hardware and no programmable coefficient path — the entire signal chain is fixed pitch-shift → envelope → pan → accumulate. There is no dedicated audio RAM on Astra: Sanderling is a UMA client that reads sample data directly out of the 2 MB main DRAM across **HBI/1** (16-bit @ 33 MHz, 66 MB/s peak), sharing that bus with the HMS-1064 "Larke" CPU and the Kingfisher-1 GPU. Because Sanderling competes with the display fetch for the same 66 MB/s, its cache-refill traffic is the dominant tuning constraint on Astra audio, not voice count — eight voices at 32 kHz is comfortably inside the DSP's mixing budget but can starve on refills if a title lets the sample working set exceed 2 KB. See *Manifest #1: "Halcyon Astra Hardware Architecture Overview"* for the UMA arbitration priorities.

The part marking is **HMS-A08**; it sits in the Astra MMIO aperture at base `0x1E00_0000` alongside the GPU and pad registers. The audio sub-block occupies `0x1E01_0000`–`0x1E01_01FF`.

### 1.2 Register interface

The register file is organized as eight per-voice blocks of 32 bytes followed by a global block. All registers are 32-bit, big-endian, longword-aligned; byte and 16-bit accesses are undefined and will trip the HBI/1 byte-enable check (see *Manifest #29: "HBI Bus Family Protocol Reference"*).

Per-voice block, voice *n* at `0x1E01_0000 + (n << 5)`:

| Offset | Name        | Function                                                             |
|--------|-------------|---------------------------------------------------------------------|
| 0x00   | `V_START`   | Sample start address (main-RAM byte address, 4-byte aligned)         |
| 0x04   | `V_LOOP`    | Loop-point address; used when `V_CTRL.LOOP` set                       |
| 0x08   | `V_END`     | End address; voice keys off or loops on reaching it                  |
| 0x0C   | `V_PITCH`   | 16.16 fixed-point phase increment; `0x0001_0000` = 1.0× (native rate) |
| 0x10   | `V_VOL`     | Packed 8-bit left/right volume, `[15:8]=L`, `[7:0]=R`, unsigned      |
| 0x14   | `V_ADSR1`   | Attack rate `[31:24]`, decay rate `[23:16]`, sustain level `[15:8]`  |
| 0x18   | `V_ADSR2`   | Sustain rate `[31:24]`, release rate `[23:16]`, mode bits `[7:0]`    |
| 0x1C   | `V_CTRL`    | Format/loop/key state (below)                                        |

`V_CTRL` bits: `[0]` KEY (write-1 key-on, write via global `KEY_ON`), `[1]` LOOP, `[2]` FMT (0 = 8-bit signed PCM, 1 = 4-bit Halcyon ADPCM), `[3]` INTERP (0 = zero-order hold, 1 = 2-tap linear), `[8]` BUSY (read-only, voice active), `[9]` ENVPHASE `[10:9]` (0 attack, 1 decay, 2 sustain, 3 release).

Global block at `0x1E01_0100`:

| Offset | Name        | Function                                                       |
|--------|-------------|----------------------------------------------------------------|
| 0x100  | `KEY_ON`    | Write bitmask; a 1 in bit *n* keys voice *n* (atomic across all 8) |
| 0x104  | `KEY_OFF`   | Write bitmask; forces the addressed voices into release phase   |
| 0x108  | `MVOL`      | Master stereo volume, packed L/R 8-bit                          |
| 0x10C  | `ENDX`      | Read/write-1-clear; bit *n* latches when voice *n* hit `V_END`  |
| 0x110  | `IRQ_EN`    | Enable end-of-voice IRQ per voice; raises Larke interrupt 6     |
| 0x114  | `CACHE_CTL` | Cache line-lock mask and invalidate-all strobe                 |
| 0x118  | `MIXRATE`   | Global output sample rate select: 0 = 32 kHz, 1 = 24 kHz, 2 = 16 kHz, 3 = 11.025 kHz |

The engine mixes all eight voices every output frame at the `MIXRATE` clock and DMA-drops a 16-bit stereo pair into the CPU-visible output FIFO; there is no separate output DMA channel on Astra — the FIFO is drained by the display-blank audio DAC strobe.

### 1.3 8-bit PCM and Halcyon ADPCM

Native samples are 8-bit signed two's-complement, played at up to 32 kHz. The `V_PITCH` phase accumulator resamples: the integer part of the 16.16 phase indexes the sample; the fractional part drives the optional 2-tap linear interpolator when `V_CTRL.INTERP` is set. Zero-order hold is the default because interpolation doubles the cache-fetch rate for that voice.

**Halcyon 4-bit ADPCM** ("HADP") is the compressed format. Data is stored in 16-byte blocks: byte 0 is a header (`[7:4]` predictor-coefficient index selecting one of four ×gain/×feedback pairs, `[3:0]` right-shift range 0–12), byte 1 is a flag byte (`[0]` LOOP-START marker, `[1]` END marker), and bytes 2–15 carry 28 four-bit nibble deltas. Each block therefore decodes to 28 samples at a 3.5:1 storage ratio versus 8-bit PCM. The decoder is a first-order ADPCM: `s[k] = clamp(delta[k] << shift) + (c0·s[k-1] - c1·s[k-2]) >> 6`. The four coefficient pairs are fixed in silicon; titles cannot supply their own (this is the concrete limitation that motivated Plover's programmable predictors two gens later). Loop points inside ADPCM streams must land on a 16-byte block boundary; `V_LOOP` low four bits are ignored, and a known rev-A2 erratum (documented in *Manifest #33: "Astra & Corona Consolidated Errata Sheet"*) mis-decodes the first block after a mid-stream loop if the predictor state is not re-primed — the SDK works around it by prepending a silent priming block.

### 1.4 ADSR envelope generator

Each voice has a dedicated four-phase envelope generator running at the `MIXRATE` frame clock. Attack, decay, sustain, and release rates are 8-bit indices into a 256-entry rate ROM; the ROM maps index → per-frame level step, exponential in the decay/sustain/release phases and linear in attack. Envelope resolution is 15-bit internal, truncated to the 8-bit `V_VOL` multiply at the pan stage. At 32 kHz, rate index `0xFF` gives the fastest attack (~0.4 ms 0→full) and index `0x08` the slowest (~8 s); the sustain level field is a 4-bit-significant threshold (top nibble of the byte) at which decay hands off to the sustain-rate ramp. `KEY_OFF` forces release from whatever the current level is; a voice self-clears `V_CTRL.BUSY` and latches its `ENDX` bit when the release ramp reaches zero.

### 1.5 The 2 KB sample cache

The cache is eight 256-byte lines, one hard-bound per voice — there is no associativity and no cross-voice sharing. Each line is refilled from main RAM on demand as its voice's phase accumulator advances; a line lock (`CACHE_CTL`) pins short percussion one-shots so they never refill. This is the entire reason Astra audio design is a working-set exercise: a voice whose sample stride plus interpolation footprint stays inside 256 bytes never issues a mid-note HBI/1 fetch, so eight such voices are free; a single voice streaming a long loop that overruns its line issues a refill burst every few frames and, under display-fetch contention, can miss its frame deadline and click. The recommended idiom — carried into the *Manifest #24: "Astra Developer SDK & Programming Guide"* display-list audio callback — is to stage looped instruments in the 2 KB **nest-RAM** scratchpad at `0x1F00_0000` (the Larke on-die scratchpad) via a GX-assisted copy during vertical blank, then point `V_START` at the nest-RAM alias so the voice fetches from on-die storage at zero HBI/1 cost.

---

## 2. Sanderling-2 (HMS-A16) — The Corona Voice Engine

### 2.1 Overview and what grew

Sanderling-2 is the direct descendant part, marked **HMS-A16**, shipped in Corona (Rigel, 1996). It is a 24-voice, 16-bit engine at a fixed 44.1 kHz internal rate, with hardware reverb and chorus effect units, an 8-tap FIR filter per voice, and — the headline architectural change — **512 KB of dedicated ARAM** so that audio no longer competes with the CPU and Kingfisher-2 GPU for main-memory bandwidth. Sample and effect-buffer traffic is confined to ARAM; the CPU stages sound banks into ARAM via an HBI/2 DMA engine (32-bit @ 66 MHz, 264 MB/s peak) and thereafter the DSP runs autonomously. This is the single biggest quality lever versus Sanderling: on Astra the audio budget was bandwidth; on Corona it is voice-count and effect-tail memory, both of which are generous. See *Manifest #2: "Halcyon Corona Hardware Architecture Overview"* for the HBI/2 arbitration model and *Manifest #15* for the ARAM aperture decode.

Corona preserves the Gen4 low memory map verbatim so HABI-1 code sees a familiar world. Sanderling-2's native register block lives at `0x1E02_0000`; the **legacy Sanderling block at `0x1E01_0000` is decoded and aliased** for back-compat (Section 3). The 512 KB ARAM is windowed at `0x1D80_0000`–`0x1DFF_FFFF` as a CPU-visible aperture for DMA staging; the DSP addresses ARAM internally by 19-bit byte address.

### 2.2 Voice register interface

The register file is 24 per-voice blocks of 64 bytes at `0x1E02_0000 + (n << 6)`, followed by a global block at `0x1E02_0600` and an effect block at `0x1E02_0700`. Per-voice layout is a superset of Sanderling's 32-byte block — the first 32 bytes retain identical offsets and semantics (with widths grown where noted) precisely so the voice-table translator can memcpy old tables into the low half:

| Offset | Name        | Function                                                            |
|--------|-------------|---------------------------------------------------------------------|
| 0x00   | `V_START`   | ARAM sample start (19-bit byte address)                             |
| 0x04   | `V_LOOP`    | ARAM loop address                                                   |
| 0x08   | `V_END`     | ARAM end address                                                    |
| 0x0C   | `V_PITCH`   | 16.16 phase increment relative to 44.1 kHz                         |
| 0x10   | `V_VOL`     | Packed 16-bit L/R volume `[31:16]=L`, `[15:0]=R` (was 8-bit)        |
| 0x14   | `V_ADSR1`   | Attack/decay/sustain-level (same field packing as HMS-A08)          |
| 0x18   | `V_ADSR2`   | Sustain/release/mode                                                 |
| 0x1C   | `V_CTRL`    | Format/loop/key/interp (superset; FMT now selects 16-bit PCM too)   |
| 0x20   | `V_FIR0..3` | Four longwords = eight signed 16-bit FIR tap coefficients           |
| 0x30   | `V_FXSEND`  | Reverb send `[31:16]`, chorus send `[15:0]` (16-bit each)           |
| 0x34   | `V_XPITCH`  | Pitch-modulation depth + LFO select (vibrato)                       |
| 0x38   | `V_XVOL`    | Amplitude-modulation depth + LFO select (tremolo)                   |
| 0x3C   | `V_CTRL2`   | Extended state: noise-mode, ADPCM-16 select, per-voice mute         |

`V_CTRL.FMT` now encodes: 0 = 8-bit PCM (legacy), 1 = 4-bit HADP (legacy, bit-identical decoder), 2 = 16-bit signed PCM, 3 = Halcyon 16-bit ADPCM ("HADP16", 4-bit-per-nibble but 16-bit predictor state). Formats 0 and 1 decode through the exact same coefficient ROM as HMS-A08, which is what makes Gen4 sample data byte-compatible.

Global block at `0x1E02_0600` extends the Astra set: `KEY_ON`/`KEY_OFF` are now 24-bit masks (`KEY_ON_HI` at 0x0610 for voices 16–23), `MVOL` is 16-bit L/R, `ENDX` is 24-bit, and a new `DMA_*` group (0x0620–0x063C) drives ARAM ← main-RAM staging: `DMA_SRC`, `DMA_DST`, `DMA_LEN`, `DMA_CTL` (start, direction, IRQ-on-done). The DMA engine moves a longword per HBI/2 beat and will sustain ~240 MB/s into ARAM when the bus is otherwise idle — a full 512 KB ARAM refill in ~2.1 ms.

### 2.3 16-bit sample path, FIR, and interpolation

Native playback is 16-bit signed at 44.1 kHz. The per-voice **8-tap FIR** sits between the phase-resampler and the envelope multiply and serves two roles: as a polyphase interpolation kernel when a voice is pitched down (the eight taps are the FIR representation of the fractional-phase reconstruction filter, indexed by the top three bits of the phase fraction), and as a fixed per-voice tone filter when a title loads a custom `V_FIR0..3` bank (e.g. a one-pole lowpass on a bright sample). Taps are signed Q1.15; the accumulator is 40-bit and saturates to 16-bit at the FIR output. When `V_FIR` is left at the reset identity kernel (`0x7FFF` in tap 0, zero elsewhere) the filter is a bypass. The HADP16 decoder feeds the FIR the same way as PCM, so ADPCM voices also get free polyphase interpolation — a marked audible improvement over the Sanderling zero-order-hold default.

### 2.4 Reverb and chorus effect engine

The effect block at `0x1E02_0700` drives two shared send-effect units fed by every voice's `V_FXSEND`. **Reverb** is a fixed-topology Schroeder-style network: four parallel comb filters (delays 0x0C24, 0x0E1F, 0x0F3B, 0x1053 ARAM samples at reset) into two series all-pass sections (delays 0x0225, 0x00A9), with a shared feedback register `RV_FB` (Q1.15, ~0.0–0.97) and a one-pole damping coefficient `RV_DAMP`. **Chorus** is a dual-tap modulated delay: two delay lines (base delay `CH_DLY`, ~20 ms) modulated by a shared triangle LFO at `CH_RATE` (0.1–8 Hz) and `CH_DEPTH`. Both units allocate their delay memory out of the top of ARAM — the effect block's `FX_ARAM_TOP` register (0x0740) sets the boundary between the sample bank and the effect-tail region, and titles trade sample-bank capacity against reverb tail length here. A common Corona budget is 448 KB samples + 64 KB effect tails. The effect returns are summed into the master mix at `FX_RET` (0x0744, 16-bit L/R per unit).

The reverb/chorus coefficient banks and the FIR presets are what the **1997 Sanderling-2 Audio SDK** exposes — note this is effect *parameterization* and preset selection, not user microcode. Sanderling-2 has no instruction memory; it cannot run a title's own DSP program. Titles that need arbitrary DSP wait for Plover. The SDK's preset library and the `V_FIR`/reverb tuning idioms are documented in *Manifest #25: "Corona Developer SDK & Programming Guide"*, which also covers streaming long ARAM banks off Halo-MO during play.

### 2.5 ARAM layout and DMA

ARAM is a flat 512 KB (0x0–0x7FFFF, 19-bit) space owned by the DSP. Convention, enforced by the SDK loader but not by hardware:

- `0x00000–0x6FFFF` (448 KB) — sample bank: PCM and ADPCM waveforms, DMA-staged from main EDO RAM or streamed off the Halo-MO disc.
- `0x70000–0x7BFFF` (48 KB) — reverb comb/all-pass delay lines.
- `0x7C000–0x7DFFF` (8 KB) — chorus delay lines.
- `0x7E000–0x7FFFF` (8 KB) — DSP scratch/mix accumulators and the voice-table shadow.

The DMA engine is descriptor-light: single-shot `DMA_SRC/DST/LEN/CTL`. For streamed titles the idiom is double-buffering a ping/pong region inside the sample bank and re-issuing DMA on the `DMA_CTL` done IRQ, timed against the Halo-MO 1.4 MB/s sustained read. Because ARAM decouples the DSP from HBI/2, a streaming title can hold audio glitch-free through a GPU-heavy frame that would have starved Sanderling's UMA fetch on Astra — the clearest generational win in the audio subsystem.

---

## 3. Gen4 → Gen5 Voice-Table Compatibility (⇄)

### 3.1 The compatibility contract

When Corona detects an Astra Talon cart in the retained Talon-2 slot, Daybreak firmware swaps in the "Sunrise-in-a-box" compatibility PALcode (see *Manifest #21: "HSF 'Daybreak' Boot ROM & System Software Specification"*). Part of that image is the **audio compat shim**, which puts Sanderling-2 into a mode where it faithfully impersonates HMS-A08. Three mechanisms make this exact:

**(1) MMIO alias.** Daybreak enables the legacy audio decode at `0x1E01_0000`. Gen4 code writing the old 32-byte voice blocks and global registers hits Sanderling-2's compat register window unchanged. The HBI address-phase and byte-enable semantics are identical across HBI/1 and HBI/2 (this is a load-bearing guarantee of the *Manifest #29* bus family), so an Astra title's longword audio stores decode bit-for-bit on Corona.

**(2) Voice-table translation.** A Sanderling "voice table" is the eight 32-byte per-voice blocks a title keeps in RAM and copies to the register file each audio frame. Sanderling-2's per-voice block is a 64-byte superset whose first 32 bytes are field-identical, so the shim maps legacy voices 0–7 onto Sanderling-2 voices 0–7 and, per frame, mirrors each 32-byte legacy write into the corresponding native block, then fills the extended half with compat-safe defaults: `V_FIR` = identity kernel (interpolation-only), `V_FXSEND` = 0 (dry, no reverb — Astra had none), `V_XPITCH`/`V_XVOL` = 0. Voices 8–23 are held muted. The result is that an 8-voice Astra mix plays through Sanderling-2's front eight voices with the ADSR and pan behaving exactly as HMS-A08 did.

**(3) Format and rate matching.** The 8-bit-PCM and 4-bit-HADP decoders in Sanderling-2 are the same coefficient ROM as Sanderling — formats 0 and 1 are bit-identical, including the four fixed ADPCM predictor pairs and the mid-loop priming quirk (the rev-A2 erratum workaround is preserved, not fixed, so Astra titles that relied on the silent priming block still behave). Astra sample data lives in the Talon cart mask-ROM and is DMA-staged into ARAM by the shim rather than fetched over UMA; the shim also emulates the 2 KB per-voice cache line behavior only where a title reads back `CACHE_CTL` state (rare). Playback rate is reconciled by running the compat voices' `V_PITCH` through a 32 kHz → 44.1 kHz ratio constant (`0xB9A2` in 16.16, ≈ 0.7256) so a voice a Gen4 title pitched for the 32 kHz Sanderling output plays at the correct musical pitch on the 44.1 kHz Sanderling-2 clock. The `MIXRATE` register the Astra title writes is captured and folded into that ratio.

### 3.2 What does not carry and what to verify

Reverb and chorus are unreachable in compat mode — Astra titles never sent to them and the shim keeps sends zero to preserve the original dry mix; a title's audio must sound identical to Astra hardware, not "enhanced." The 8-voice ceiling is real in compat mode: voices 8–23 stay muted, so nothing gains polyphony. The **Kingfisher boot easter egg** doubles as the audio compat diagnostic — booting an Astra title on Corona and triggering Down + Select + both secondary buttons draws the Gen4 kingfisher *and* plays the Sunrise-era chime through the compat audio path; a correct chime timbre confirms the ADPCM ROM, the 32→44.1 kHz ratio, and the voice-table mirror are all live. Service procedures use exactly this check (referenced from *Manifest #45's* compat fault trees, and originally specified for Corona in *Manifest #21*).

Two field cautions carry from *Manifest #40: "Field-Failure Postmortem: Corona Halo-MO Sled Wear & Gen4-Cart Contact Corrosion."* First, corroded Talon-2 edge contacts produce intermittent high-address bit drops that the audio shim sees as garbage `V_START` values — symptom is voices playing from the wrong ARAM offset (screech or silence) while video stays clean, because the DSP DMA reads the cart through the same connector. Second, the revision-B Corona Duo board re-timed the Talon-2 DMA strobe; pre-rev-B boards staging a large Astra sample bank at the same time as a Halo-MO seek could under-run the compat DMA and drop the first ADSR attack of a keyed voice. Rev-B firmware serializes cart-DMA against sled seeks.

---

## 4. Cross-Generational Lineage Notes

Sanderling → Sanderling-2 is the first two steps of the audio silicon thread the Halcyon codename discipline names for New England birds (audio: Sanderling → Plover). The through-lines a downstream engineer should hold in mind:

- **The voice-table format is the durable interface.** The 32-byte per-voice block defined for Sanderling in 1991 is a strict prefix of every later voice block: Sanderling-2's 64-byte block extends it, and Plover's compatibility microcode bank re-implements the same 32-byte semantics in software so Sanderling-2 voice tables run on Meridian's HMS-A64. A title's instrument definitions therefore survive three generations of hardware. This is the audio expression of the same "freeze the low-order interface, extend above it" rule that HABI-1 → HABI-2 and the HBI bus family follow across the whole line.

- **The GX SIMD family is the software-audio partner.** Astra titles that needed more than eight hardware voices used Larke's **GX** packed 16-bit multiply-accumulate ops to sum extra software voices in the 2 KB nest scratchpad before handing a premix to Sanderling. On Corona the promotion to **GX2** (64-bit SIMD, 4×16 MAC) made software submixing and real-time ADPCM re-encoding cheap in the 16 KB nest-2 scratchpad. The audio and CPU threads are deliberately co-designed: see the GX opcode maps in *Manifest #9: "Alpha AXP Console Subset & GX SIMD Extension Reference."*

- **Bandwidth vs. dedicated memory is the generational lesson.** Sanderling's constraint was UMA bandwidth (66 MB/s shared, 2 KB cache); Sanderling-2 answered it with 512 KB private ARAM and a DMA engine, decoupling audio from HBI/2 contention entirely. Plover carries the same private-memory principle forward to 2 MB ARAM and adds programmability. An engineer porting audio content forward should expect the working-set discipline that was mandatory on Astra to become optional on Corona and irrelevant on Meridian.

For the programmable-DSP successors — microcode model, 5.1/7.1 downmix, hardware AC-3/DTS, and the Sanderling-2 compatibility bank that closes this lineage — continue to *Manifest #19: "Plover / Plover-2 Programmable Audio DSP Manual."*

---

*Halcyon Microsystems, Inc. — Internal. The errata sheet is the product.*
