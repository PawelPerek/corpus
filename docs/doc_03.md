# Halcyon Meridian Hardware Architecture Overview

**Document class:** Architecture overview (G6, Meridian / Antares / 2000)
**Silicon baseline:** HMS-6264C-600 "Osprey" @ 600 MHz · KF3 / HMS-V630 · Plover / HMS-A64 · 32 MB unified DDR · Aperture DVD (HMS-D47)
**Firmware baseline:** HSF "Noonlight" v3.x, 2 MB flash (field-updatable)
**Audience:** platform architects, board designers, PALcode and back-compat engineers, SDK toolchain owners

---

## 1. Purpose and framing

Meridian is the sixth-generation Halcyon console and the third clean-sheet system architecture in the line. It is also the pivot point of the entire fifteen-year Alpha program: it is the first Halcyon machine to abandon in-order issue. Where Astra (Vega, 1991) shipped the dual-issue in-order HMS-1064 "Larke" and Corona (Rigel, 1996) shipped the quad-issue in-order HMS-5164 "Sparrow," Meridian ships the out-of-order, register-renamed HMS-6264 "Osprey," a 21264/EV6-class core. That single change — from a statically-scheduled machine the compiler could reason about completely to a dynamically-scheduled machine that reorders the instruction stream at run time — reshapes every block downstream of the CPU: the bus had to go split-transaction, the memory map had to grow a high half, the scratchpad had to become a software-managed cache, and, most consequentially, the back-compat strategy had to change from "swap in an old PALcode and let identical silicon run the old code" to "trap the old world and re-vector it," because the old code no longer runs on identical silicon.

This document is a block-level system description. It is deliberately not a programmer's reference — the microarchitectural contract for Osprey lives in the *HMS-6264 "Osprey" Programmer's Reference Manual*, the register-level MMIO decode lives in the *Meridian Memory Map & MMIO Register Reference*, and the compatibility mechanism is documented exhaustively in the *Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian*. Here we describe how the blocks fit together and why the two load-bearing decisions of this generation — the OoO transition and two-generation back-compat — drove the rest of the box.

The strategic backdrop matters to the framing. Meridian launched in 2000; in 2001 Brightwater Corp. entered the market with a commodity-x86 console and started the margin war that eventually forces the seventh-generation build-vs-buy argument recorded in *ADR-703: Custom Alpha Silicon vs. Commodity x86 for the Seventh Generation*. Meridian is the last generation designed entirely before that pressure, and it shows: it is the most aggressively custom machine in the line, betting that an out-of-order Alpha plus a hardware-T&L GPU would out-execute anything the incumbents (Tsukumo, chiefly) could field on sprite-heritage silicon.

---

## 2. System block topology

The Meridian mainboard is organized around a single coherent-ish split-transaction bus, **HBI/3**, at 128 bits and a 200 MHz DDR memory clock, yielding **6.4 GB/s** of aggregate system bandwidth into one **32 MB unified DDR SDRAM** pool. Four masters share that fabric: the Osprey CPU, the Kingfisher-3 GPU, the Plover audio DSP, and the I/O bridge that fronts HPort/3, the Aperture DVD sled, and the legacy MMIO decode. The full trace-level placement, the DVD sled interface, and the power/thermal tree are the subject of the *Meridian Mainboard Textual Schematic & Board Description*; this section is concerned only with the logical partition.

Two things about the topology are new relative to Corona. First, Corona used a **split** memory architecture — 4 MB of main EDO DRAM for the CPU plus a separate 4 MB of RDRAM-class VRAM behind KF2 in its own 32-bit window. Meridian collapses that back into a **unified** 32 MB DDR pool that both Osprey and KF3 address over HBI/3. This is a partial return to the Astra-era UMA model (Astra had no dedicated VRAM at all — KF1 drew straight into the 2 MB main store) but at two orders of magnitude more bandwidth, and it is the arrangement that lets the seventh-generation RBox coherency window later be described as "emulating older UMA behavior." KF3 additionally carries its own **32 MB DDR VRAM** behind a private **128-bit GPU bus at 5.3 GB/s** for framebuffer and texture working set, so "unified" here means the system pool is shared and coherent for geometry and command traffic, not that the GPU is starved of local store.

Second, the bus is **split-transaction**. On Corona's HBI/2 (32-bit, 66 MHz, 264 MB/s) a read occupied the bus from address phase to data return; a slow responder stalled everyone. HBI/3 decouples the address phase from the data phase and tags outstanding transactions, so Osprey — which, being out-of-order, can have many loads in flight against a deep reorder buffer — can keep issuing memory requests without waiting for earlier ones to retire. This is not a nicety; it is a hard requirement of the OoO transition, and it is the reason the bus-family generation boundary falls exactly where the CPU-scheduling boundary falls. The transaction semantics — address phase, byte-enable encoding, MMIO decode map — are held identical to HBI/1 and HBI/2 so that old code's bus-visible behavior is preserved; only the data path widens and the split-transaction handshake is added. The full protocol across all four generations is the *HBI Bus Family Protocol Reference (HBI/1–HBI/4)*.

---

## 3. The out-of-order transition (Osprey)

The HMS-6264 "Osprey" is a 21264/EV6-class Alpha AXP core: **4-wide out-of-order** superscalar, register-renamed, with an **80-entry reorder buffer**, a 7-stage pipeline, and EV6's signature **local/global tournament branch predictor**. It runs at **600 MHz** on a 0.18 µm process. The on-chip cache hierarchy is **64 KB I + 64 KB D** L1 (2-way, virtually indexed) backed by a **256 KB 8-way on-die L2**. Logic transistor count is **17.5 M**; with the L2 arrays the die is roughly **130 M transistors** at ~185 mm². Part marking is **HMS-6264C-600**.

The jump from Sparrow to Osprey is the largest single-generation microarchitectural step in the line, and it was not taken lightly — the area, power, cost, and dev-effort tradeoffs are argued in full in *Tradeoff Analysis: In-Order vs. Out-of-Order for the Sixth Generation (Sparrow→Osprey)*. The short version of why it won: a games workload is branchy and pointer-chasing in its AI and scene-management code, exactly the profile where static scheduling leaves issue slots empty and dynamic scheduling recovers them. Sparrow's quad-issue in-order pipeline could sustain four instructions per cycle only on straight-line, dependency-clean code; Osprey's tournament predictor plus register renaming plus the 80-entry window let it find independent work across basic-block boundaries and hide the L2 and DRAM latencies that a 600 MHz clock makes expensive in cycle terms.

Three console-specific deviations from stock EV6 define the core for platform purposes:

**(a) GX3 SIMD.** The GX vector lineage — packed integer MAC in Astra's Larke, promoted to the 64-bit GX2 integer unit in Corona's Sparrow — widens here to a **128-bit** datapath (two 64-bit lanes fused) and, critically, adds **packed FP16/FP32 vector operations** for transform-and-lighting. This is the first time the GX unit does floating-point vectors; up to this generation GX was integer-only. Opcodes remain strictly additive, so GX and GX2 code from Astra and Corona titles execute unchanged on the GX3 unit — a property the compatibility layer depends on and which the *Alpha AXP Console Subset & GX SIMD Extension Reference* enumerates opcode by opcode.

**(b) The "aerie" scratchpad.** The fixed-window on-die scratchpad that began as Astra's 2 KB "nest RAM" and grew to Corona's 16 KB "nest-2" becomes, on Osprey, a **32 KB software-managed cache** called the aerie, with **explicit prefetch DMA**. The architectural role is unchanged — a fast, deterministic staging area for tight display-list and audio-mixing loops — but the OoO core needs it managed explicitly rather than as a simple mapped window, because the whole point of the aerie is to give engine code a store whose timing the out-of-order machine will *not* reorder around unpredictably. SDK guidance on driving aerie prefetch under OoO scheduling is in the *Meridian Developer SDK & Programming Guide*.

**(c) The back-compat trap window.** This is the mechanism that makes two-generation compatibility possible, and it lives in Osprey's PALcode. It is described in its own right in section 5.

A word on clock discipline: later Meridian SKUs (the 2002 "revision B" board on the 0.15 µm shrink) carried an HMS-6264C2 part validated to 733 MHz, but that option was kept **off-spec** for base compatibility, and the canonical Meridian baseline every downstream document targets remains **600 MHz**. Title code and timing-sensitive back-compat shims are written against 600 MHz.

---

## 4. Graphics, audio, and media blocks

### 4.1 Kingfisher-3 GPU (KF3 / HMS-V630)

KF3 is a **programmable-ish fixed-function** pixel engine — one generation short of the true shader machine that KF4 becomes in Zenith, but a full generation past Corona's KF2. It fields **4 pixel pipes**, **multitexture at 2 textures per pass**, cube maps, and per-pixel fog, driving **~1.6 Gpixel/s** of fill and **~25 M tri/s** of geometry throughput out of its 32 MB DDR VRAM. The headline block is the hardware **T&L unit, "Talon-TL,"** which moves transform-and-lighting off the CPU and onto the GPU for the first time in the line.

The Talon-TL name is a deliberate lineage hook. "Talon" was Astra's cartridge format; it became Corona's "Talon-2" save/boot slot; here it names the GPU's transform unit. Corona had no hardware T&L at all — KF2 relied on the *CPU* feeding transformed vertices through the GX2 geometry-assist path over HBI/2 (the arrangement documented in the *Kingfisher-2 (KF2) Graphics Programming Guide*). Meridian keeps that CPU-geometry path alive through GX3 but no longer requires it, because Talon-TL can do the transform on-GPU. The programming model for the fixed-function pipeline, multitexture setup, and Talon-TL is the *Kingfisher-3 (KF3) Graphics Programming Guide*.

For back-compat, KF3 is important because it retains, **in silicon**, KF2's textured-triangle 2D/blit path and KF1's sprite fallback. This is not emulation — the older rendering pipelines are physically present as sub-modes of KF3, so a trapped Corona or Astra title renders through native hardware rather than a software rasterizer. That two-generations-back silicon fallback is the graphics half of the compatibility story in section 5.

### 4.2 Plover programmable audio (HMS-A64)

Meridian introduces the first **user-programmable audio DSP** in the line. The Plover DSP is a **64-voice**, 48 kHz engine with **programmable microcode**, Dolby-style **5.1 downmix**, **hardware AC-3 decode**, and **2 MB ARAM**. Where Astra's 8-voice Sanderling and Corona's 24-voice Sanderling-2 were fixed-function wavetable engines, Plover exposes its mixing pipeline to developer microcode — a step that mirrors, in audio, the CPU's move from static to dynamic scheduling, in the sense that both hand more control to code at run time.

Crucially, Plover runs the **Sanderling-2 voice tables in a compatibility microcode bank**: when a Corona title is running under back-compat, Plover loads a fixed microcode image that reproduces the Sanderling-2 24-voice behavior bit-for-bit, so old audio banks play correctly. The programmable model, the 5.1 path, AC-3 decode, and the compat bank are all in the *Plover / Plover-2 Programmable Audio DSP Manual*, which spans this generation and Zenith's Plover-2.

### 4.3 Aperture DVD and storage

Meridian's optical drive is the **Aperture** unit (HMS-D47): **DVD-ROM**, **4.7 GB** per disc, **11 MB/s** (8×), region-coded. This is a large step from Corona's 540 MB Halo-MO magneto-optical disc and an enormous one from Astra's 1–4 MB Talon mask-ROM cartridge. The capacity jump — roughly 8.7× over a Halo-MO disc — is what the 32 MB memory pool and the DVD-streaming idioms in the SDK are built to exploit.

The Aperture drive uses a **dual-pickup sled** so it can also read Corona's Halo-MO discs for back-compat; the two pickups let one physical drive service both media geometries. It does **not** read Astra media — Astra shipped cartridges, not discs — so Astra back-compat is handled through the retained cart-reader path and the trap window rather than the optical sled. Removable storage is the **8 MB flash "Acorn" memory card** on HPort, replacing Corona's battery-backed cart SRAM save model.

---

## 5. Two-generation backward compatibility

This is the defining system-level feature of Meridian and the reason the generation exists as a coherent design rather than a faster box. Meridian is the first Halcyon console to run **two** prior generations — both Corona (Gen5) and Astra (Gen4) — and it does so through a mechanism fundamentally different from how Corona ran Astra.

### 5.1 Why the old mechanism no longer worked

Corona ran Astra titles by the simplest possible method: it retained a Talon cart slot, detected the cart at boot, and swapped in a **"Sunrise-in-a-box" compat PALcode** — a copy of Astra's Sunrise PALcode image — while KF2 fell back to its KF1-derived sprite path. This worked because Sparrow, though quad-issue where Larke was dual-issue, was still an **in-order** Alpha. The two machines shared issue semantics closely enough that running Astra's actual PALcode on Sparrow silicon reproduced Astra's behavior. The compatibility layer was, in effect, "be the old machine."

Osprey cannot be the old machine. It is out-of-order and register-renamed; it reorders loads and stores, speculates past branches, and retires instructions in a different pattern than either Larke or Sparrow. An Astra or Corona title that depended — even implicitly, through timing — on in-order behavior would not reproduce correctly if you simply loaded its old PALcode and let it run. So Meridian's approach inverts: instead of *becoming* the old machine, it **traps** the old machine's interface and re-vectors it to handlers running natively on Osprey.

### 5.2 The back-compat trap window

The mechanism lives in Noonlight PALcode as the **back-compat trap window**. It catches two classes of event and re-vectors both:

1. **HABI-1 syscall gates.** Astra and Corona titles call the system through HABI-1 (the Gen4/5 ABI). HABI-1 is a strict frozen subset of the Gen6/7 HABI-2, so its syscall gate numbers, register conventions, and struct layouts are known and never reused. The trap window intercepts every HABI-1 gate and re-vectors it to a native HABI-2 handler that implements the old semantics — often via high-level emulation (HLE) rather than instruction-accurate interpretation. The frozen ABI contract that makes this safe is documented in the *HABI-1 → HABI-2 ABI Reference & Migration Guide*.

2. **Legacy MMIO addresses.** Astra and Corona code touches device registers at the low memory windows those generations defined — GPU/audio/pad MMIO at fixed base offsets in the `0x0000_0000`–`0x1FFF_FFFF` range that Astra established and Corona preserved. Meridian's memory map **preserves those legacy low windows verbatim** and opens a **new high memory map above `0x8000_0000`** for the OoO core and native titles. When a trapped old title accesses a legacy MMIO window, the trap window catches the address and HLE-emulates the old device — routing an Astra sprite-register write, say, to KF3's silicon KF1 fallback, or a Sanderling-2 voice command to Plover's compat microcode bank. The exact low-window preservation and the high-half layout are the subject of the *Meridian Memory Map & MMIO Register Reference*.

The complete flow — trap window, MMIO HLE, dual-pickup sled, and the KF fallback pipelines working together to boot and run a specific Astra or Corona title — is walked end to end in the *Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian*. Noonlight carries both the **Daybreak-compat** and **Sunrise-compat** PALcode images so the right compatibility environment can be selected per detected title.

### 5.3 The Kingfisher diagnostic

The back-compat layer preserves the line's oldest easter egg as a functional diagnostic. Holding **Down + Select + both secondary buttons** at cold boot draws the kingfisher and scrolls the seven founders' initials — present on all four consoles since Astra. Because the trap window preserves the trigger combo even when Meridian is booting a Gen4 title, service technicians use the egg as the canonical "is the compat PALcode live?" test: if a booted Astra title still produces the *Astra* kingfisher through the trap window, the Sunrise-compat image is correctly resident. The service use of the egg is standardized across the line's repair documentation.

---

## 6. I/O, controllers, and firmware

**HPort/3** is the Meridian peripheral bus: a **USB-derived 12 Mb/s serial** interface that still speaks HPort/2 framing so Corona-era pads enumerate on it. The controller is the **HC-3 "Harrier pad"** — dual analog sticks, analog face buttons, and rumble — and Meridian integrates **4 controller ports** on the chassis, retiring Corona's external "Covey" tap. The Harrier's analog face buttons and second stick are new; underneath, it continues to expose the button map inherited from the HC-2 Kestrel and HC-1 Merlin pads, which is what lets the Kingfisher egg's fixed combo remain reachable on every generation of controller.

The system software is **HSF "Noonlight" v3.x**, held in **2 MB of flash** — and the flash is the point: Noonlight is the **first field-updatable** firmware in the line. Astra's Sunrise and Corona's Daybreak lived in mask ROM (Sunrise 128 KB, Daybreak 512 KB) and were fixed at manufacture. Noonlight can be reflashed, which is what lets Meridian carry an evolving compat image loader and, from 2003, the "Halcyon Net" online stack that launched mid-life. The flash update protocol, the compat image loader, and the network stack are specified in the *HSF "Noonlight" Field-Updatable Firmware Specification*. Field-updatability also changes the errata posture of the whole machine: bugs that on Astra or Corona would have been permanent silicon-plus-ROM errata can, on Meridian, be worked around in a firmware push — the boundary between the *Meridian Errata Sheet (Osprey/KF3/Noonlight)* and a firmware revision is now negotiable in a way it never was before.

---

## 7. Position in the line

Meridian is the hinge of the Alpha console program. Behind it, Astra and Corona are statically-scheduled in-order machines whose compatibility model was "run the old code on compatible silicon." Ahead of it, Zenith (Polaris, 2006) takes Osprey's out-of-order core, duplicates it into a **dual-core** HMS-7364 "Goshawk" with an on-die memory controller and router, and extends the trap-window idea into a **three-image compat stack** running Meridian, Corona, and Astra titles — an evolution documented in the *Halcyon Zenith Hardware Architecture Overview* and the *Gen7 Backward-Compatibility Deep-Dive: Three Generations on Zenith*. Every load-bearing Meridian decision points forward: the unified DDR pool prefigures Zenith's RBox-coherent GPU memory; the split-transaction HBI/3 becomes the external legacy bridge that Zenith's on-die HBI/4 router keeps around specifically to decode trapped Gen4/5 addresses; the field-updatable Noonlight becomes Zenith's network-updatable Gloaming menu OS.

The through-line, then, is the one the whole platform was built to defend: an Alpha AXP user-mode binary from Astra in 1991 remains legal on Osprey silicon in 2000, because the ISA spine is frozen and only microarchitecture, I/O, and timing change. Meridian is where that promise stopped being free — where identical-silicon compatibility gave way to trap-and-emulate — and the fact that the promise held anyway, across the largest microarchitectural discontinuity in the line, is what this generation is remembered for. The broader accounting of what carried forward and what was abandoned across all four machines is the subject of the *Engineering Retrospective: Fifteen Years on Alpha, 1991–2006*.
