# Plover / Plover-2 Programmable Audio DSP Manual

**Manifest #19 · Audio-DSP Manual · Cross-Generational (⇄) · Generations G6 / G7**
**Devices:** Plover — HMS-A64 (Meridian / Antares, G6) · Plover-2 — HMS-A96 (Zenith / Polaris, G7)
**Lineage:** Sanderling (HMS-A08, G4) → Sanderling-2 (HMS-A16, G5) → **Plover (HMS-A64, G6)** → **Plover-2 (HMS-A96, G7)**
**Applies to firmware:** HSF "Noonlight" v3.x (G6), HSF "Gloaming" v4.x (G7)

---

## 1. Overview and lineage

Plover is the first user-programmable audio DSP in the Halcyon line. Where its ancestors were fixed-function wavetable engines with a menu of switches, Plover exposes a small microcoded signal processor whose per-sample behavior is defined by a program the title loads at boot. The two parts covered here are cross-generational siblings: **Plover (HMS-A64)** ships in the sixth-generation Meridian (codename Antares, 2000) with 64 voices, a 48 kHz output rate, Dolby-style 5.1 downmix, hardware AC-3 decode, and 2 MB of dedicated audio RAM (ARAM). **Plover-2 (HMS-A96)** ships in the seventh-generation Zenith (codename Polaris, 2006) with 128 voices, a 96 kHz rate, 7.1 output, real-time convolution reverb, hardware AC-3 **and** DTS decode, and 4 MB ARAM.

The audio silicon inherits the New England-bird codename discipline (Sanderling and Plover are both shorebirds; the CPU/GPU families use larks, sparrows, ospreys, goshawks, kingfishers). More important than the name is the continuity of the *voice model*. Sanderling (G4) offered 8 voices of 8-bit PCM/ADPCM at up to 32 kHz with a hardware ADSR envelope, a 2 KB sample cache, stereo out, and no FM. Sanderling-2 (G5) grew that to 24 voices of 16-bit PCM/ADPCM at 44.1 kHz, added hardware reverb/chorus and an 8-tap FIR per voice, moved to 512 KB of dedicated ARAM, and began streaming samples over HBI/2 DMA. Plover keeps every one of those primitives — ADPCM decode, ADSR, per-voice FIR, ARAM streaming — as *microcode-callable operators* rather than fixed hardware stages, and it can replay the older engines' voice tables verbatim through compatibility microcode banks (Section 10). That is the load-bearing promise of this manual: the same voice-table bytes a 1996 Corona title wrote for Sanderling-2 still make sound on a 2006 Zenith, three generations later, because Plover-2 carries a Plover bank which in turn carries a Sanderling-2 bank.

Both parts sit on the audio MMIO window inherited from the Gen4 memory map. The audio register aperture lives inside the legacy `0x1E00_0000` MMIO region (the same base the Astra map assigned to GPU/audio/pad registers), preserved verbatim across HBI/2, HBI/3, and HBI/4 so that trapped older-console accesses decode correctly. ARAM is a private store reached over DMA: on Meridian, Plover masters HBI/3 split-transaction reads against the 32 MB unified DDR pool; on Zenith, Plover-2 masters HBI/4 through the on-die router and can additionally read L2-coherent host memory through the RBox coherency window when a title opts in.

---

## 2. The microcode programming model

### 2.1 Machine shape

Plover is a fixed-point VLIW-ish microengine clocked to produce one output frame per DAC tick. Internally it is a **40-bit fixed-point** datapath (Q9.31 accumulator, saturating) with a 24-bit sample lane; Plover-2 widens the accumulator to **48-bit** (Q17.31) and adds a second multiply lane so it can retire two MACs per micro-cycle. Both machines are *frame-synchronous*: the microcode program is a loop invoked once per output frame, and it must complete within the frame budget (Section 8) or the mixer underruns and repeats the previous frame (a "stall frame," flagged in `AUD_STAT`).

Registers seen by microcode:

| Class | Plover (A64) | Plover-2 (A96) | Purpose |
|---|---|---|---|
| Voice-state slots | 64 | 128 | one per hardware voice, DMA-backed (Section 4) |
| General accum (`A0..`) | 8 × 40-bit | 16 × 48-bit | MAC targets |
| Address regs (`P0..`) | 8 | 16 | ARAM pointers / fractional phase |
| Coefficient RAM | 1 K × 24-bit | 4 K × 24-bit | FIR/biquad/convolution taps |
| Scratch (`S0..`) | 32 × 24-bit | 64 × 24-bit | temporaries |
| Bus/effect ports | 8 | 16 | mix buses feeding downmix |

Microcode is loaded into an on-chip **micro-store**: 2 K instructions on Plover, 8 K on Plover-2. A program is a header (`ucHDR`: version, entry offset, coefficient-image length, bank id) followed by the instruction image and an initial coefficient image, DMA'd from ARAM at `AUD_UC_LOAD` time. The firmware ships a stock mixer microcode (`stdmix`) that most titles use unmodified; audio-heavy titles author their own via the Meridian/Zenith SDK's microcode assembler.

### 2.2 Instruction classes

The ISA is deliberately small and additive across generations (mirroring the GX SIMD lineage on the CPU side, where GX→GX2→GX3→GX4 opcodes are strictly additive). Plover-2 is a superset of Plover; every Plover opcode executes unchanged.

- **Fetch/decode ops** — `SFETCH` (pull next sample from a voice's ARAM stream, honoring the loop registers), `ADPCM` (decode one 4-bit ADPCM nibble using the voice's predictor/step state), `LERP` (fractional-phase linear interpolation between the two fetched samples). Plover-2 adds `CUBIC` (4-point cubic interpolation) for high-rate voices.
- **Envelope ops** — `ADSR` (advance the four-phase envelope one frame and return gain), `RAMP` (linear gain segment), `LFO` (triangle/sine low-frequency oscillator for tremolo/vibrato).
- **Filter ops** — `FIR8` (the Sanderling-2-compatible 8-tap FIR), `BIQUAD` (one direct-form-II section), and on Plover-2 `CONV` (block convolution against a coefficient-RAM impulse; the primitive behind real-time convolution reverb, Section 6.3).
- **Mix/route ops** — `MAC` (multiply-accumulate into an accumulator), `PAN` (constant-power pan into bus pairs), `SEND` (post a bus level to an effect port), `MIX` (sum a bus into the master).
- **Control ops** — `LOOP`, `PRED` (predicated skip on a voice flag such as key-off), `HALT` (end of frame), and `BANKCALL` (invoke a compatibility bank as a subroutine, Section 10).

A canonical per-voice inner loop is: `SFETCH → ADPCM/LERP → ADSR → FIR8/BIQUAD → PAN → SEND`. The stock mixer runs this for each active voice, sums the buses, applies the master effect chain, and downmixes to the configured speaker layout.

### 2.3 Numeric model and determinism

All arithmetic is fixed-point and saturating; there is no floating-point in the audio engine (unlike the CPU's GX3/GX4 FP vector units). Rounding is round-to-nearest-even on accumulator readout. Because the machine is frame-synchronous and integer-deterministic, a given microcode program plus a given voice-state stream produces bit-identical output on every unit of the same part — a property the compat banks rely on to reproduce older titles' mixes exactly.

---

## 3. Voice / channel engine

### 3.1 Voice count and rates

Plover provides **64 hardware voices** at a **48 kHz** master rate; Plover-2 provides **128 voices** at **96 kHz** (and can run in a 48 kHz mode for Plover-bank compatibility). Each voice is an independent sample-playback lane with its own ARAM stream pointer, pitch (fractional phase increment), envelope state, per-voice FIR, and pan/send levels. Voices are allocated by the host: the title writes a voice-state block, sets the voice's `KEYON` bit, and the microcode begins servicing it on the next frame.

### 3.2 Sample formats

Supported per-voice sample encodings:

- **PCM16** — 16-bit signed linear (native since Sanderling-2).
- **ADPCM4** — 4-bit Halcyon ADPCM, ~3.5:1 compression, decoded by the `ADPCM` op using a 16-entry step table and per-voice predictor state. This is the format most streamed samples use because it quadruples effective ARAM capacity.
- **PCM8** — 8-bit signed, retained for Sanderling(-1) compatibility; up-converted on fetch.
- **PCM24** (Plover-2 only) — 24-bit signed, for mastered music stems at 96 kHz.

Pitch is set as a 16.16 fixed-point phase increment; `LERP`/`CUBIC` interpolate between adjacent decoded samples so any playback rate is available regardless of the source sample rate.

### 3.3 Looping and streaming

Each voice carries `LOOP_START`, `LOOP_END`, and a `LOOP_MODE` (one-shot, forward loop, ping-pong). When the fetch pointer crosses `LOOP_END` the microcode wraps it to `LOOP_START` (or reverses direction in ping-pong mode). For samples too large to resident in ARAM, a voice runs in **stream mode**: a double-buffered ARAM window is refilled by DMA from host DDR (Meridian) or coherent host memory via RBox (Zenith); the microcode fetches from the resident half while the DMA engine fills the other. Stream underrun sets the voice's `UNDERRUN` flag and inserts silence rather than glitching.

### 3.4 Envelopes and modulation

The `ADSR` op implements a four-phase envelope (attack, decay, sustain, release) with per-phase rates and a sustain level, identical in shape to Sanderling's hardware ADSR but now advanced by microcode so a title can substitute a custom envelope program if it wishes. `LFO` provides tremolo (gain modulation) and vibrato (phase modulation); Plover-2 doubles the LFO count per voice and adds tempo-sync.

---

## 4. Voice-state registers and ARAM layout

### 4.1 Voice-state block

Each voice's state is a fixed-size block, DMA-backed so the host writes it in DDR/coherent memory and the engine pulls it. On Plover the block is **64 bytes**; on Plover-2 it is **128 bytes** (the extra room holds the second LFO, the cubic-interpolation history, and 24-bit sample fields). Field layout (offsets in bytes, Plover baseline; Plover-2 is a superset with the same low offsets):

| Offset | Field | Notes |
|---|---|---|
| `0x00` | `SRC_BASE` | ARAM byte address of sample data |
| `0x04` | `LOOP_START` | fractional-aware loop point |
| `0x08` | `LOOP_END` | |
| `0x0C` | `PHASE` | 16.16 current fractional phase |
| `0x10` | `PITCH` | 16.16 phase increment |
| `0x14` | `FMT / MODE` | sample format, loop mode, stream bit |
| `0x18` | `ADSR_STATE` | phase + current level (Q0.24) |
| `0x1C` | `ADSR_RATES` | packed A/D/S/R rates |
| `0x20` | `FIR_SEL` | coefficient-RAM index for the per-voice FIR |
| `0x24` | `PAN_L / PAN_R` | front pair levels |
| `0x28` | `SEND_A / SEND_B` | effect-bus send levels |
| `0x2C` | `ADPCM_PRED` | predictor + step index |
| `0x30` | `FLAGS` | KEYON/KEYOFF/UNDERRUN/ACTIVE |
| `0x34..0x3F` | reserved (Plover) | used by Plover-2 for LFO2 / cubic history |

The host toggles a voice by writing `FLAGS.KEYON`; the engine clears it and sets `ACTIVE` once the voice is servicing. `KEYOFF` initiates the release phase; the voice frees itself when the envelope reaches zero.

### 4.2 ARAM map

ARAM is a private linear store: **2 MB** on Plover, **4 MB** on Plover-2. The firmware partitions it, but the canonical layout is:

```
Plover (2 MB)                  Plover-2 (4 MB)
0x000000  micro-store image    0x000000  micro-store image
0x008000  coefficient images   0x010000  coefficient images
0x010000  voice-state mirror   0x020000  voice-state mirror
0x018000  effect scratch       0x030000  effect scratch + IR store
0x040000  sample heap  ------>  0x080000  sample heap  ------>
          (resident + stream            (resident + stream
           double-buffers)               double-buffers; larger
                                         convolution IR region)
```

Sample data reaches ARAM by DMA. The **ARAM DMA engine** has descriptor-driven scatter/gather: the host queues `(host_addr, aram_addr, length, flags)` descriptors in a ring, kicks `AUD_DMA_GO`, and the engine copies over the bus (HBI/3 split-transaction burst on Meridian; HBI/4 router transaction on Zenith). Stream-mode voices are fed by auto-refill descriptors the microcode re-arms as buffers drain.

---

## 5. Register interface (host-side MMIO)

The host CPU (Osprey on Meridian, dual-core Goshawk on Zenith) programs the DSP through MMIO registers in the preserved `0x1E00_0000` audio aperture. The core registers:

| Register | Function |
|---|---|
| `AUD_CTRL` | global enable, output rate select, speaker-layout select (stereo/5.1/7.1) |
| `AUD_STAT` | running/idle, stall-frame flag, underrun summary, decode-block status |
| `AUD_UC_LOAD` | pointer + length to DMA a microcode image into the micro-store |
| `AUD_UC_BANK` | active bank id (native / Plover-compat / Sanderling-2-compat) |
| `AUD_DMA_RING` | base of the DMA descriptor ring |
| `AUD_DMA_GO` | kick DMA / query completion |
| `AUD_IRQ_MASK` / `AUD_IRQ_STAT` | frame-tick, DMA-done, decode-done, underrun interrupts |
| `AUD_DEC_CTRL` | compressed-stream decoder: codec select, bitstream source, output bus |
| `AUD_MIX_MASTER` | master gain, mute, dynamic-range-compression profile |
| `AUD_DMX_CFG` | downmix coefficients / mode (Section 7) |

The audio engine raises a **frame-tick interrupt** each output frame (or each *N* frames, programmable) so the host can refill sample streams and update voice-state blocks in lockstep. All of these registers live at fixed offsets preserved across HBI generations; the Gen6/Gen7 back-compat trap windows re-vector an old title's writes to the legacy audio offsets here, which is part of how older games' sound "just works."

---

## 6. Effects and effect chains

### 6.1 Per-voice effects

Every voice can run one `FIR8` (the Sanderling-2-compatible 8-tap filter) and, on both parts, one `BIQUAD` section for per-voice EQ/formant shaping. Coefficients come from coefficient RAM indexed by the voice's `FIR_SEL`, so many voices can share a filter or each carry its own.

### 6.2 Bus effects

Voices `SEND` to effect buses (8 on Plover, 16 on Plover-2). Each bus feeds a chain the microcode assembles from operators:

- **Reverb** — Sanderling-2-style comb/allpass network on Plover (a bank of delay lines in effect scratch); on Plover-2 this can be replaced by true convolution reverb (below).
- **Chorus / flanger / delay** — modulated delay taps.
- **Parametric EQ** — cascaded biquads.
- **Dynamic-range compression** — on the master bus, driven by `AUD_MIX_MASTER`.

A typical master chain: `voices → bus mix → EQ → reverb send/return → compressor → downmix → DAC`.

### 6.3 Real-time convolution reverb (Plover-2 only)

Plover-2's headline effect is **real-time convolution reverb**: the `CONV` op convolves a bus signal against a stored impulse response (IR) held in the ARAM IR region and streamed into coefficient RAM in blocks. Using block (overlap-add) convolution, Plover-2 sustains IRs of several thousand taps within the frame budget by amortizing the MACs across its dual multiply lanes and 48-bit accumulator. Titles ship measured or designed IRs (cathedrals, stairwells, cabinets) and can crossfade between them for space transitions. Plover has no `CONV` op; a Plover-bank title running on Plover-2 keeps its algorithmic reverb unless it explicitly opts into a native convolution chain.

---

## 7. Multichannel output and downmix

### 7.1 Speaker layouts

Plover outputs **stereo** or **Dolby-style 5.1** (L, R, C, LFE, Ls, Rs). Plover-2 adds **7.1** (L, R, C, LFE, Ls, Rs, Lb, Rb). The layout is selected in `AUD_CTRL`; the mixer's final `MIX`/`PAN` stages target the active bus set. Voices are panned into the surround field with constant-power `PAN` across the front pair and discrete `SEND` levels to center and surround buses; the LFE is fed from a low-passed sum of bass-managed content.

### 7.2 Downmix matrix

When the connected sink has fewer channels than the mix, the engine folds down using the `AUD_DMX_CFG` coefficient matrix. Canonical fold coefficients (attenuated center and surrounds summed into L/R) follow the standard Dolby fold; titles may override the matrix for creative mixes. On Plover-2, a 7.1 mix folds first to 5.1 (rear pair into surrounds) and then, if needed, to stereo, so a single mix serves every output configuration. Because downmix is the *last* stage, a title authors one 5.1/7.1 mix and trusts the hardware to serve stereo TVs correctly.

### 7.3 Compressed passthrough

The engine can pass an encoded bitstream straight to a receiver instead of decoding it locally: `AUD_DEC_CTRL` set to passthrough routes AC-3 (both parts) or DTS (Plover-2) frames to the digital output for an external decoder, bypassing the internal mixer for that stream. This coexists with locally-mixed game audio only when the title reserves the digital port for passthrough; otherwise the internal decoder path (Section 9) is used.

---

## 8. Timing, latency, and the frame budget

The engine is frame-synchronous. At 48 kHz, Plover produces one output frame per 20.83 µs; the microcode loop plus all DMA servicing must fit that window across all active voices. At 96 kHz, Plover-2's frame is 10.42 µs, but its dual multiply lanes and higher clock roughly double per-frame throughput, so it services 128 voices in the shorter window. Typical end-to-end latency (host voice-state write → sound at the DAC) is on the order of a few output frames of mixer pipeline plus the DAC's own group delay; titles that need tight sync (rhythm games) run the frame-tick interrupt at 1× and refill just-in-time.

Budget accounting matters because both parts *stall rather than glitch*: if the microcode does not `HALT` within the frame, the mixer repeats the previous frame and sets the stall flag in `AUD_STAT`. The SDK's microcode profiler reports per-op cycle costs so authors can keep the per-voice inner loop within `frame_cycles / active_voices`. DMA is decoupled — the split-transaction (G6) / routed (G7) bus lets sample refills overlap compute — but a title that oversubscribes ARAM bandwidth will see stream underruns before it sees compute stalls.

---

## 9. Hardware compressed-audio decode

### 9.1 AC-3 (both parts)

Plover and Plover-2 both carry a **hardware AC-3 decoder** block, separate from the voice mixer. The host points `AUD_DEC_CTRL` at an AC-3 elementary stream (typically demuxed from DVD on Meridian or Halo-BD/DVD on Zenith), selects an output bus, and the decoder emits decoded 5.1 (or downmixed) PCM into that bus where it mixes with game voices. This offloads cutscene and streamed-music decode from the CPU.

### 9.2 DTS (Plover-2 only)

Plover-2 adds a **hardware DTS decoder** alongside AC-3, reflecting Zenith's higher-bandwidth Halo-BD media. Codec selection is a field in `AUD_DEC_CTRL`; the rest of the path (bus routing, mix, downmix, or passthrough) is identical to AC-3. A Meridian title's AC-3 usage runs unchanged on Zenith; DTS is simply a new capability available to native Zenith titles.

---

## 10. Compatibility microcode banks

The single most important cross-generational feature of these parts is that older audio content runs unmodified, and it does so through **compatibility microcode banks** rather than separate silicon.

### 10.1 What a bank is

A bank is a microcode image plus a voice-state *shim* that makes the newer engine behave, cycle-equivalently at the audible level, like an older one. The active bank is selected in `AUD_UC_BANK`; `BANKCALL` lets native microcode also invoke a bank as a subroutine (e.g., to mix a legacy stinger into a modern scene). Banks the firmware ships:

- **Native** — the full modern ISA (64/128 voices, native effects, `CONV` on Plover-2).
- **Plover-compat** (Plover-2 only) — replays Plover (HMS-A64) microcode and voice tables: 64 voices, 48 kHz, 5.1, AC-3, algorithmic reverb. A Meridian title's audio image loads into Plover-2's larger micro-store and runs bit-faithfully.
- **Sanderling-2-compat** (both parts) — replays Sanderling-2 (HMS-A16) voice tables: 24 voices, 44.1 kHz, 16-bit PCM/ADPCM, hardware reverb/chorus, the 8-tap FIR per voice. This is the bank a back-compat Corona (G5) title uses.

Because Plover-2 carries both a Plover bank and a Sanderling-2 bank, and Plover carries a Sanderling-2 bank, the chain is transitive: **Sanderling-2 → Plover → Plover-2**. A 1996 Corona game's sound plays on a 2000 Meridian (Plover running the Sanderling-2 bank) and on a 2006 Zenith (Plover-2 running the Sanderling-2 bank, or running the Plover bank if the title was a Meridian title).

### 10.2 How the bank replays an old voice table

Older engines described voices with a fixed hardware register block, not microcode. The compat bank's shim reads those legacy blocks (delivered to their original MMIO offsets by the console's back-compat trap window) and maps each field onto a modern voice-state block: the Sanderling-2 sample pointer becomes `SRC_BASE`, its ADPCM predictor state becomes `ADPCM_PRED`, its ADSR settings become `ADSR_RATES/STATE`, its 8-tap FIR selects a coefficient-RAM image loaded from the bank, and its reverb/chorus switches enable the corresponding bank effect chain. The bank clamps voice count and output rate to the emulated part (24 voices / 44.1 kHz for Sanderling-2; 64 / 48 kHz for Plover) so timing and mix balance match the original hardware. Because the modern datapath is wider and deterministic, the reproduced mix is at least as accurate as the original — the extra bits are discarded on readout to match.

### 10.3 Interaction with the console back-compat stack

The audio banks are one layer of the console-wide back-compat machinery. On Meridian the **back-compat trap window** in Noonlight PALcode catches an old title's audio MMIO writes at the legacy `0x1E00_0000` offsets and hands them to the Plover compat bank; Meridian therefore covers two generations (Sanderling-2 for Corona titles, and Sanderling(-1) for the oldest content via the Sanderling-2 bank's PCM8 path). On Zenith the **three-image compat stack** in Gloaming PALcode selects the right bank per booted title: a Meridian title gets Plover-compat, a Corona title gets Sanderling-2-compat, and the RBox coherency window lets the DSP read legacy sample memory the way the old UMA machines exposed it. As with the Kingfisher boot easter egg, service manuals use "does the legacy title make correct sound?" as a canonical check that the compat stack is live.

### 10.4 What does not carry
The one clean break is programmability itself. Sanderling and Sanderling-2 were fixed-function, so there is no "old microcode" to port — the compat banks emulate their *behavior*, not their (nonexistent) programs. Native Plover microcode, by contrast, *is* a program, and the Plover bank on Plover-2 runs it directly. Titles that want Plover-2's new capabilities (128 voices, 96 kHz, 7.1, convolution reverb, DTS) must author native microcode; nothing about the compat banks exposes those features to an older image, by design, so that a legacy mix sounds exactly as it did on its original console rather than "enhanced" and wrong.

---

## 11. Practical authoring notes

A title's audio bring-up is: allocate ARAM and lay out the sample heap; DMA the chosen microcode image (usually `stdmix`) via `AUD_UC_LOAD`; set the speaker layout and downmix matrix; queue sample DMA descriptors; then, per frame-tick interrupt, update voice-state blocks and re-arm stream buffers. Audio-heavy titles replace `stdmix` with custom microcode — a per-scene reverb, a bespoke synthesis voice, a sidechained duck on the music bus — and profile it against the frame budget before shipping. On Plover-2, the additional micro-store, coefficient RAM, and the `CONV`/`CUBIC`/DTS operators are the levers worth reaching for; on Plover, the discipline is fitting a rich 5.1 mix of up to 64 voices, with AC-3 cutscene decode running in parallel on the decoder block, inside the 48 kHz frame.

Everything above is additive and backward-safe: an author who targets only the Sanderling-2-era feature set gets a mix that runs identically on Corona, Meridian (via Plover's Sanderling-2 bank), and Zenith (via Plover-2's), while an author who targets native Plover-2 gets 128 voices of 96 kHz 7.1 with convolution reverb and DTS — the two ends of a single, deliberately continuous audio platform.
