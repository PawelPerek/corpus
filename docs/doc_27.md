# Zenith Developer SDK & Programming Guide

**Halcyon Entertainment Systems — Developer Publications**
Console: Halcyon **Zenith** (codename **Polaris**), 7th generation, launch 2006.
SDK release: Gloaming-track, HABI-2 toolchain. Document class: SDK / programming guide.

---

## 0. Read this first

Zenith is the first Halcyon console you cannot treat as one fast CPU with a GPU bolted on. It ships **two Goshawk cores** (HMS-7364D-1400, EV7-class Alpha at 1.4 GHz) sharing a single 1.75 MB L2, an on-die memory controller feeding 256 MB of GDDR at ~22 GB/s, and an on-die router (HBI/4) whose **RBox coherency window** lets the KF4 GPU read and write memory that is coherent with the CPUs' L2. If you write Zenith code the way you wrote Meridian code — one thread, blocking on the GPU, DMAing scratchpad by hand — you will leave the second core and most of the bus idle and ship a game that looks like a Meridian title running warm.

This guide covers the application-side model: the toolchain, the dual-core threading model, RBox coherency programming, the KF4 shader pipeline as the app sees it, the Rookery HDD install/cache model, GX4 vectorization, and HABI-2 calling conventions. It is deliberately practical. For the authoritative bit-level material see the sibling Zenith volumes, cited by title throughout:

- **HMS-7364 "Goshawk" Programmer's Reference Manual** — the CPU PRM; instruction timings, GX4 encodings, RBox register semantics.
- **Kingfisher-4 (KF4) Graphics Programming Guide** — the full shader ISA, state model, and framebuffer formats.
- **Zenith Memory Map & Router Fabric Reference** — the router address space, coherent-window base addresses, legacy MMIO decode.
- **HABI-1 → HABI-2 ABI Reference & Migration Guide** — the frozen calling convention and syscall gates.
- **HBI Bus Family Protocol Reference (HBI/1–HBI/4)** — transaction phases and byte-enable encoding.
- **Plover / Plover-2 Programmable Audio DSP Manual** — audio microcode.
- **HSF "Gloaming" Menu OS & Firmware Specification** — the menu OS handoff, title launch, and network update.
- **Zenith Errata Sheet (Goshawk/KF4/Gloaming)** — read this before you ship. Every entry below marked *(see Errata)* has a companion workaround there.

If you are porting from Meridian, keep the **Meridian Developer SDK & Programming Guide** open beside this one; the aerie-prefetch idioms, Plover microcode authoring, and DVD streaming patterns carry forward almost verbatim. Older still, the **Corona Developer SDK** GX2 vectorization chapter and the **Astra Developer SDK** display-list and HABI-1 conventions remain the ancestors of everything here — GX4 is additive over GX2/GX3, and HABI-2 is a strict superset of HABI-1.

---

## 1. The toolchain

### 1.1 What's in the box

The Zenith SDK ships the Gloaming-track cross toolchain hosted on Windows and on Halcyon's reference Alpha/Linux workstations:

- **`hcc` / `hc++`** — the Halcyon Alpha compiler, GX4-aware. This is the same compiler family that built Meridian titles, retargeted with the `-mgx4` and `-mdual` flags. It emits Alpha AXP with GX4 SIMD and understands the aerie scratchpad as a named address space.
- **`hkf4c`** — the KF4 shader compiler. Consumes vertex and pixel shaders in the KF4 shading language and emits shader microcode objects plus a reflection blob the runtime binds against. Documented in full in the KF4 guide.
- **`hplc`** — the Plover-2 audio microcode assembler (carried forward from the Meridian `hplc`; Plover-2 is a superset).
- **`hld`** — the linker, which produces HABI-2 title images.
- **`hmaster`** — the disc/HDD mastering tool: lays out the Halo-BD image, marks install segments, and computes the HDD cache manifest (§6).
- **`hdbg`** — dual-core aware debugger with RBox coherency inspection and a KF4 shader single-stepper.
- **`hprof`** — the sampling + counter profiler; reads the Goshawk performance counters and the router fabric counters.

### 1.2 Build model

A Zenith title is a single HABI-2 executable image plus asset archives. The executable is Alpha AXP throughout; there is no second ISA to cross-compile for as there was on some rival boxes — **both cores run the same Goshawk core**, so your engine is one binary and threads are just threads. The KF4 shaders and Plover-2 audio microcode are compiled separately and packaged as data the runtime uploads.

Recommended baseline flags:

```
hc++ -O2 -mgx4 -mdual -maerie=explicit -fno-omit-frame-pointer game.cpp
```

- `-mgx4` enables GX4 intrinsics and lets the auto-vectorizer target the FMA and matrix ops.
- `-mdual` makes the compiler assume an SMP-coherent two-core world and emit the correct memory-barrier primitives around HABI-2 atomics (it is otherwise conservative and heavier).
- `-maerie=explicit` keeps the compiler from auto-spilling into aerie; you manage the 64 KB scratchpad yourself (§7). Use `-maerie=auto` only for leaf math kernels you have profiled.

Keep `-fno-omit-frame-pointer` on for retail-debug builds; `hprof` and `hdbg` unwind far more reliably with it, and the cost on an OoO Goshawk is negligible.

### 1.3 Two build configurations, always

Ship discipline from Astra onward: build **debug**, **retail-debug** (optimized, assertions live, symbols retained), and **retail**. The Gloaming menu OS launches all three identically; the difference is only which trap handlers the PALcode leaves armed. Do all performance work in retail-debug — a pure debug build serializes enough that dual-core scaling numbers are meaningless.

---

## 2. The dual-core threading model

### 2.1 The hardware you are scheduling onto

Two Goshawk cores, each a 4-wide out-of-order EV7-class Alpha with its own 64 KB I-cache and 64 KB D-cache, **sharing** a 1.75 MB 7-way L2 over the on-die router. The shared L2 is the single most important fact about Zenith threading: cross-core communication that stays resident in L2 is cheap, and false sharing that ping-pongs a line between the two L1s is expensive but not catastrophic — the router keeps it on-die. There is no off-chip snoop cost as on multi-socket boxes, because there is no second socket.

Call the cores **Core 0** and **Core 1**. Gloaming reserves a sliver of Core 0 for the system (menu overlay, HPort/4 controller polling, network update daemon, disc/HDD I/O completion). You get essentially all of Core 1 and the large majority of Core 0. Do not hard-assume 100% of Core 0; query the reservation through the HABI-2 `sys_core_budget` gate at boot and size your pools from what it returns.

### 2.2 Threads, affinity, and the syscall gate

Threading is exposed through HABI-2 syscall gates (the ABI guide enumerates the gate numbers; they are frozen and back-compatible with the HABI-1 thread subset that Meridian titles used single-core). The primitives:

- `sys_thread_spawn(entry, arg, stack, affinity)` — create a thread pinned to a core mask.
- `sys_thread_yield`, `sys_thread_join`.
- `sys_mutex_*`, `sys_cond_*` — futex-style, resolved in user space when uncontended.
- `sys_atomic_barrier` — the full memory fence; maps to the Alpha `MB` instruction plus the router-visible ordering the RBox needs (§4).

**Recommended topology: a job system, not a thread-per-subsystem soup.** Spawn exactly two worker threads, one pinned to each core, plus the tiny handful of long-lived service threads the runtime needs (audio tick, I/O completion). Feed the two workers from a lock-light job queue. This is the pattern that scales on a shared-L2 two-core part: work stays hot in L2, and you never oversubscribe two physical cores with twenty software threads fighting the scheduler.

```cpp
// One worker per core; jobs carry their own data pointers.
Worker g_core0, g_core1;

void init_workers() {
    core_budget_t b; sys_core_budget(&b);
    sys_thread_spawn(worker_main, &g_core0, stack0, AFFINITY_CORE0);
    sys_thread_spawn(worker_main, &g_core1, stack1, AFFINITY_CORE1);
}
```

### 2.3 The frame pipeline

The idiomatic Zenith frame is **two frames deep and split by phase, not by subsystem**:

- **Frame N simulation** runs across both workers as parallel jobs (AI, physics islands, animation blends, particle updates). These jobs write into a per-frame *build buffer*.
- **Frame N-1 render submission** walks the previous frame's build buffer and hands command buffers to KF4. Because KF4 pulls its geometry and constants from RBox-coherent memory, submission is mostly building command buffers, not copying data (§4, §5).

Double-buffer everything that crosses the frame boundary: the build buffer, the visible-object lists, the skinning matrix palettes. This is the Meridian aerie-prefetch discipline widened to two cores — you are trading a frame of latency for the freedom to run simulation and submission without a lock between them.

### 2.4 Threading pitfalls specific to Zenith

- **False sharing across the two L1s.** Two hot counters in the same 64-byte line, one written per core, will ping-pong. Pad per-core mutable state to a cache line. `hprof` reports the router's line-transfer counter; watch it.
- **Oversubscription.** More runnable threads than cores costs you context-switch and cache pollution with zero throughput gain. Two cores means two hot working sets — keep it that way.
- **Assuming sequential consistency.** Goshawk is an OoO Alpha with a genuinely relaxed memory model. Lock-free code that "worked" on single-core Meridian because there was only one core to reorder against will break here. Every publish/consume handoff needs an explicit `sys_atomic_barrier` (or the `-mdual` compiler intrinsics). *(see Errata for the store-buffer drain corner case on producer/consumer rings.)*
- **Spinning.** A tight spin-wait on one core starves nothing on the other core but wastes the whole core and heats the die. Use `sys_cond_*`; spin only for sub-microsecond waits and back off to a yield.

---

## 3. Memory budgeting

You have **256 MB of unified GDDR**. It is all one pool behind the on-die controller — there is no separate VRAM aperture as there was on Corona and Meridian. CPU code, GPU resources, audio ARAM staging, and the HDD cache all draw from the same 256 MB. Budget it explicitly at project start; the number that kills Zenith titles is not framerate, it is running out of the 256 MB and thrashing the HDD.

A representative retail budget:

| Consumer | Typical | Notes |
|---|---|---|
| Title code + static data | 12–20 MB | HABI-2 image, resident. |
| Simulation / game state | 24–40 MB | Doubled across the frame pipeline. |
| KF4 render resources | 90–140 MB | Textures, geometry, shadow maps, FP framebuffer. |
| RBox-shared working set | (overlaps above) | Not separate memory — a coherency attribute (§4). |
| Audio (staged to 4 MB ARAM) | 8–24 MB | Plover-2 pulls from GDDR into its 4 MB ARAM. |
| HDD stream buffers | 8–16 MB | Landing zone for Rookery reads (§6). |
| System reserve (Gloaming) | ~16 MB | Menu overlay, network daemon, I/O. Non-negotiable. |

The FP framebuffer is the surprise line item. KF4's floating-point framebuffer at high resolution with a shadow map and a depth buffer can claim tens of megabytes on its own — the KF4 guide has the exact per-format sizing. Decide framebuffer format and shadow-map resolution *first*, then budget the rest around what remains.

The full address space, the coherent-window base, and the legacy MMIO decode ranges live in the **Zenith Memory Map & Router Fabric Reference**. Note especially that the legacy low windows (the old `0x0000_0000`–`0x1FFF_FFFF` region) are still decoded through the retained HBI/3 bridge for back-compat; do not allocate title memory there.

---

## 4. RBox cache-coherency programming

This is the feature that separates a Zenith engine from a fast Meridian port, and the one most likely to bite you.

### 4.1 What RBox is

The on-die router exposes an **RBox coherency window**: a range of GDDR that the KF4 GPU accesses *coherently* with the two Goshawk cores' shared L2. When you write a vertex buffer or a constant block into RBox-coherent memory and the CPU's store retires, KF4 will observe that store without a manual cache flush and without a DMA copy. Conversely, when KF4 writes a surface you intend the CPU to read (a rendered target you sample back, an occlusion result), the coherence runs the other way.

This is a genuine departure. On Astra the CPU and GPU shared main RAM but with no coherence — you managed it by convention. On Corona and Meridian the GPU had its own VRAM and you DMA'd across HBI. On Zenith, for memory tagged RBox-coherent, **the copy disappears** and the hardware keeps the views consistent.

### 4.2 The programming model

Memory is allocated with a coherency attribute:

```cpp
void* verts = gpu_alloc(size, RBOX_COHERENT);   // CPU+GPU coherent via RBox
void* tex   = gpu_alloc(size, GPU_PRIVATE);     // GPU-only; upload once, CPU stops touching
void* cpuwk = mem_alloc(size);                  // ordinary cached CPU memory
```

- **`RBOX_COHERENT`** — CPU writes are visible to KF4 and vice versa, at the cost that these lines participate in the coherency traffic. Use it for data the CPU produces every frame that the GPU consumes: dynamic vertex streams, skinning palettes, per-draw constants, particles.
- **`GPU_PRIVATE`** — not held coherent. Upload once (or rarely), and the CPU must not read or write it afterward without an explicit synchronization. Use it for the bulk: static textures, static meshes, the framebuffer. There is no reason to pay coherency traffic for a texture the CPU never touches after load.

The rule of thumb: **coherent for per-frame CPU→GPU dataflow, private for everything static.** Making all memory coherent "to be safe" is the classic Zenith performance mistake — you flood the router with coherency traffic for data that never changes.

### 4.3 Ordering: coherent is not the same as ordered

Coherence guarantees the GPU *will eventually* see the correct value of a line. It does **not** guarantee that KF4's read of your vertex buffer happens after your last write to it. You still need a producer/consumer ordering point:

```cpp
// Core 1 builds this frame's dynamic verts into RBOX_COHERENT memory.
build_dynamic_geometry(verts);
sys_atomic_barrier();          // drain CPU stores to the coherency point
kf4_submit(cmd, verts, count); // command buffer references verts; KF4 now safe to read
```

The barrier ensures the stores have reached the coherency point the router serializes against before the command buffer that references them is made visible to KF4. Skipping it produces the nastiest class of Zenith bug: intermittent one-frame-stale or half-updated geometry that only appears under load, because most frames the store buffer happened to drain in time. *(see Errata: the RBox producer-barrier note and the store-buffer drain corner case.)*

For GPU→CPU readback (reading an occlusion query result, sampling a target the GPU just rendered), you insert a KF4 fence and wait on it before the CPU read; the mechanism is in the KF4 guide. Do not busy-poll a coherent surface hoping to "see" the GPU's write land — that is undefined ordering and it will not do what you want.

### 4.4 Legacy UMA emulation note

The RBox window is also what Gloaming's compat stack uses to emulate the old unified-memory behavior of Astra and Corona titles running under back-compat (the Gen7 back-compat deep-dive covers this). You will not touch that path directly, but it explains why the coherent window's base address is where the memory-map reference puts it — it has to overlap the legacy UMA emulation region.

---

## 5. The KF4 shader pipeline from the app side

Full shader authoring is the KF4 guide's job. Here is what the engine programmer must know to feed it well.

### 5.1 What changed from KF3

KF3 (Meridian) was a fixed-function pixel pipeline with a hardware T&L unit ("Talon-TL"). KF4 replaces that with **unified-ish programmable shaders** — programmable vertex and pixel stages across 8 shader pipes — plus a **floating-point framebuffer** and **hardware shadow maps**. Peak is roughly 6 Gpixel/s fill and ~120 M tri/s. If you are porting a KF3 renderer, your fixed-function T&L and register-combiner setup must be rewritten as vertex and pixel shaders. (The KF3/KF2/KF1 fixed-function pipes still exist in KF4 silicon, but only for back-compat rendering of older titles — you do not target them from a native Zenith game.)

### 5.2 The submission model

The app builds **command buffers** — sequences of state changes and draw calls — and submits them to KF4 through the runtime. A command buffer references:

- **Shader objects** compiled offline by `hkf4c` and uploaded once.
- **Resources**: textures and static geometry in `GPU_PRIVATE` memory, dynamic geometry and constants in `RBOX_COHERENT` memory.
- **State**: render target, depth/shadow config, blend, and the shader constant bindings.

Because dynamic geometry and constants live in coherent memory, submission is cheap: you are writing small command buffers that *point at* data the CPU already produced, not copying vertex arrays across a bus. This is the payoff of §4 — the KF3-era "lock the vertex buffer, memcpy, unlock, DMA" dance is gone.

### 5.3 Shaders and constants

Compile shaders offline; never at runtime in the frame loop. `hkf4c` emits a reflection blob so you can bind constants by name at load time and by index at draw time. Group constants by update frequency:

- **Per-frame** (view/projection matrices, time, light setup) — set once per frame.
- **Per-material** — set when the material changes; sort your draws by material to minimize these.
- **Per-draw** (world matrix, skinning palette pointer) — the only ones that change per object.

Put per-draw constants in `RBOX_COHERENT` memory and let the CPU write them as part of render submission. Put the skinning matrix palettes there too — you compute them on the CPU (GX4 matrix ops, §6) and KF4 reads them coherently.

### 5.4 Shadow maps and the FP framebuffer

Hardware shadow maps mean a depth-only pass into a shadow target followed by a shadow lookup in your lighting pixel shader — the KF4 guide gives the exact state. Budget the shadow target in your 256 MB plan (§3); at high resolution it is not free. The floating-point framebuffer enables HDR lighting but costs bandwidth and memory versus an integer target — measure both on the 22 GB/s budget before committing. A common shipping choice is an FP framebuffer for the main scene and integer targets for UI and post.

### 5.5 Feeding 8 pipes

The GPU stalls if you starve it. Keep draws batched (sort by shader, then material, then target), avoid tiny draw calls, and keep state changes off the per-object path. The frame pipeline in §2.3 exists partly for this: by submitting frame N-1 while the CPU simulates frame N, you keep the command stream ahead of KF4 so the 8 pipes never wait on the CPU.

---

## 6. GX4 vectorization

GX4 is the seventh-generation member of the GX SIMD lineage: GX (Astra, integer MAC) → GX2 (Corona, 64-bit packed integer) → GX3 (Meridian, 128-bit packed FP) → **GX4 (Zenith)**, which adds **fused multiply-add (FMA)** and a **4×4 matrix-transform op**. Opcodes are additive: your GX2/GX3 code runs unchanged on GX4; you rewrite hot kernels to pick up FMA and the matrix op. The exact encodings and latencies are in the Goshawk PRM and the cross-gen **Alpha AXP Console Subset & GX SIMD Extension Reference**.

### 6.1 Where GX4 pays

- **Transform-heavy math**: skinning, particle integration, frustum culling, camera and bone matrix composition. The 4×4 matrix-transform op turns a vertex-times-matrix from a stream of packed multiplies-and-adds into a single op; skinning palettes and culling loops are the headline wins.
- **FMA** roughly halves the op count of any `a*b+c` inner loop — vector normalization, lighting math, physics integration.

```cpp
// Compose a skinning palette: 4x4 world matrices per bone, GX4 matrix op.
for (int i = 0; i < bone_count; ++i) {
    gx4_mat4 m = gx4_mat4_mul(world[i], bind_inv[i]); // matrix-transform op
    gx4_store_mat4(&palette[i], m);                   // palette in RBOX_COHERENT mem
}
sys_atomic_barrier(); // publish to KF4
```

### 6.2 Practical vectorization advice

- **Structure-of-arrays.** As on Corona and Meridian, GX4 wants SoA layouts (`x[]`, `y[]`, `z[]`) not arrays-of-structs. This has not changed since GX2; the Corona SDK vectorization chapter still applies.
- **Let the compiler try, then check.** `hcc -mgx4` auto-vectorizes clean counted loops and forms FMAs. Verify with `-mgx4-report`; hand-write intrinsics only where the report shows it gave up.
- **Keep GX4 kernels' working sets in aerie or L1.** A perfectly vectorized kernel that misses to GDDR is bandwidth-bound, not compute-bound. Stage into the 64 KB aerie scratchpad (§7) for tight inner loops.
- **Both cores run GX4.** Vectorization and threading multiply: a skinning pass split across the two workers, each running GX4 matrix ops, is the canonical Zenith character-animation path.

---

## 7. The aerie scratchpad

Each Goshawk core carries a **64 KB software-managed "aerie" scratchpad**, the seventh-generation point on the nest/aerie thread that runs back through Meridian's 32 KB aerie, Corona's 16 KB "nest-2," and Astra's original 2 KB nest RAM. Its architectural role is unchanged: a fixed-window, explicitly-managed on-die memory for tight loops, with prefetch DMA to stage data in and out.

Programming it is the Meridian idiom, doubled in size and now *per core*:

```cpp
aerie_ptr work = aerie_reserve(48 * 1024);   // stay under 64 KB; leave headroom
aerie_dma_in(work, src_gddr, len);           // async stage-in
aerie_dma_wait();
process_gx4(work, len);                       // GX4 kernel runs against on-die mem
aerie_dma_out(dst_gddr, work, len);
```

Key points for Zenith:

- **It is per core.** Aerie on Core 0 and aerie on Core 1 are separate 64 KB regions. A job that migrates cores loses its aerie contents — pin aerie-using jobs to a core.
- **Double-buffer the DMA.** Stage the next tile in while processing the current one, exactly as on Meridian. The prefetch DMA is the whole point.
- **Use it for streaming math, not persistence.** Skinning tiles, particle blocks, audio pre-mix buffers, culling batches. Do not treat it as a heap.
- **`-maerie=explicit`** keeps the compiler out of aerie so your reservations are the only occupant; `-maerie=auto` on a profiled leaf kernel lets `hcc` stage automatically.

---

## 8. HDD install / cache model

Zenith is the first Halcyon console with a hard disc: the internal **40 GB "Rookery" HDD (HMS-H40)**, alongside the **Aperture-2** optical drive reading 25 GB **Halo-BD** blue-laser discs at 36 MB/s. The HDD exists for installs, caching, and save data. Using it well is what turns Halo-BD's respectable-but-seeky optical throughput into fast, hitch-free streaming.

### 8.1 The three ways to use Rookery

1. **Full install.** `hmaster` marks disc segments installable; at first boot (or on demand) Gloaming copies them to Rookery. Thereafter the title streams from HDD, not optical. Fastest, but it spends the user's 40 GB — budget your install footprint and declare it in the title manifest. Note the mid-life "Slim + 120 GB Rookery" revision is planned, but **target the 40 GB baseline**; do not assume more.

2. **Cache-on-demand (recommended default).** The title streams from Halo-BD but Gloaming keeps a title-scoped **HDD cache**: blocks read from optical are retained on Rookery, so the second and later reads of the same asset (revisited levels, common assets) come from HDD at HDD latency. You get most of the win of a full install without committing 40 GB, and the cache manifest that `hmaster` computes tells Gloaming how large a cache to keep and what to prioritize.

3. **Save data.** Ordinary versioned save files on Rookery, plus **Acorn-2** flash cards over HPort/4 (USB) for portability. Save through the Gloaming save API; never write raw sectors.

### 8.2 Streaming patterns

The DVD streaming discipline from the Meridian SDK carries straight forward — asynchronous reads into ring buffers, never a blocking read on the frame thread — with the HDD added as a faster tier:

```cpp
// Two-tier async stream: prefer HDD cache, fall back to optical.
stream_req r;
r.asset   = asset_id;
r.dst     = ring_slot();          // in an 8-16 MB HDD stream buffer (see §3)
r.tier    = STREAM_HDD_THEN_BD;   // Gloaming picks HDD if cached, else Aperture-2
stream_submit(&r);                // async; completion runs on the I/O service thread
// ... continue simulating; consume the slot when completion fires ...
```

Design rules:

- **Never block the frame thread on I/O.** Submit async, consume on completion. This is the oldest rule in the line (Corona MO, Meridian DVD) and it matters more here because Halo-BD seeks are slow relative to the CPU.
- **Lay assets out for locality.** `hmaster` places assets on the Halo-BD image; group what loads together so a level's data is one long sequential read, not a seek storm. The cache-on-demand tier hides repeat seeks but not first-visit ones.
- **Warm the cache during loading screens.** Pull the assets the next area will need onto Rookery while the player reads the loading screen, so gameplay streams from HDD.
- **Size stream buffers in the 256 MB budget.** 8–16 MB of GDDR landing zone is typical (§3). Reads land there; you then move or reference the data.

### 8.3 Install/cache pitfalls

- **Do not assume the HDD is present in your correctness path.** It always is on retail Zenith, but a corrupt or full Rookery must degrade to streaming from Halo-BD, not crash. Test with a full HDD.
- **Respect the system reserve on Rookery.** Gloaming keeps space for firmware, the menu OS, and network updates. Query free space; do not fill the disc.
- **Version your save format.** Network updates can ship after launch (Gloaming is network-updatable); old saves must still load.

---

## 9. Audio, briefly

Audio is **Plover-2 (HMS-A96)** — 128 voices, programmable microcode, 96 kHz, 7.1, real-time convolution reverb, and hardware AC-3 + DTS decode, with 4 MB ARAM. It runs Plover and Sanderling-2 compatibility banks for back-compat. From the SDK side you author microcode with `hplc` exactly as on Meridian (Plover-2 is a superset of Plover), stage sample data from GDDR into the 4 MB ARAM, and drive voices from a lightweight audio tick thread — one of the few long-lived service threads that is *not* one of your two job workers. Keep the audio tick off the critical path of the frame; it has hard real-time deadlines the renderer does not. Full detail is in the **Plover / Plover-2 Programmable Audio DSP Manual**.

---

## 10. HABI-2 calling conventions

HABI-2 is the Gen6/Gen7 Application Binary Interface, and it is a **strict superset of HABI-1** (Gen4/Gen5). Everything the Astra and Corona SDKs documented about HABI-1 register conventions, syscall gate numbers, and struct layouts is frozen and still true; HABI-2 only *adds*. The authoritative document is the **HABI-1 → HABI-2 ABI Reference & Migration Guide**; this section is the working summary.

### 10.1 Registers and calls

The convention is the console-subset Alpha AXP convention carried forward from Astra: integer argument registers, a defined set of caller- and callee-saved registers, a stack pointer and return-address register per Alpha norms, and separate FP argument registers. Because Goshawk is ISA-accurate Alpha, a user-mode integer/FP function compiled for HABI-1 is a legal HABI-2 function — the migration guide's whole point is that you rarely rewrite calling code, you recompile.

What HABI-2 adds over HABI-1 that matters on Zenith:

- **GX4 vector registers** in the call convention (as GX3 added the 128-bit vector state on Meridian). Vector arguments and returns have defined registers; the ABI guide's table is authoritative. Passing GX4 vectors by register instead of memory is the difference between a fast and a slow math API boundary.
- **Thread-and-coherency syscall gates** — the `sys_thread_*`, `sys_mutex_*`, `sys_atomic_barrier`, and `gpu_alloc`/RBox gates used throughout this guide. These are new gate numbers in the HABI-2 range; the HABI-1 gates below them are untouched and still trap correctly.

### 10.2 The back-compat guarantee, and why you don't fight it

Gloaming's PALcode hosts the **full three-generation back-compat stack** (Noonlight/Daybreak/Sunrise images, selectable at boot). HABI-1 syscall gates and legacy MMIO addresses from Astra, Corona, and Meridian titles are trapped and re-vectored so old games run. As a *native Zenith* developer you never invoke the HABI-1 legacy gates directly and you never touch the legacy MMIO windows — you use the HABI-2 gates. But the guarantee is why the ABI is additive and why your syscall numbers will not move under you in a firmware update: the low ranges are load-bearing for back-compat and are frozen forever. Build against HABI-2, and if you ever see a trap into a Sunrise/Daybreak/Noonlight handler from your native title, you have a bug — you have hit a legacy address. *(see Errata for the compat-stack address ranges to keep clear of.)*

### 10.3 Syscall discipline

Syscalls trap into PALcode; they are not free function calls. Batch where the API allows it, keep them off the innermost loops, and prefer the user-space fast paths (uncontended `sys_mutex_*` resolves without a trap). The HBI transaction semantics behind MMIO-backed gates are documented in the **HBI Bus Family Protocol Reference**; you rarely need them at the SDK level, but the errata for the on-die-router transaction ordering are worth a read before you ship lock-free code.

---

## 11. A word on the Kingfisher

Every Halcyon console since Astra hides the same easter egg, and Zenith is no exception: hold **Down + Select + both secondary/shoulder buttons** at cold boot and Gloaming draws the kingfisher and scrolls the seven founders' initials — a nod to Dr. Elaine Vosburgh, Cass Castellano, and the rest of the DEC-alumni founding core. The back-compat layer preserves the exact combo, so a Gen4 Astra title booted on Zenith still yields the *Gen4* kingfisher. Service and QA use the egg as the canonical "is the compat PALcode live?" check; it is documented as a diagnostic in the service manual. Leave the combo alone in your own input handling — the PALcode owns it at cold boot, before your title runs.

---

## 12. Ship checklist

- Built retail-debug with `-mgx4 -mdual`; dual-core scaling measured in `hprof`, not assumed.
- Two job workers, one per core; no thread oversubscription; per-core mutable state cache-line padded.
- `RBOX_COHERENT` only for per-frame CPU→GPU data; `GPU_PRIVATE` for everything static; a `sys_atomic_barrier` on every producer/consumer handoff.
- 256 MB budget written down, framebuffer/shadow format chosen first, system reserve honored.
- Shaders and audio microcode compiled offline; constants grouped by update frequency; draws sorted.
- HDD cache manifest computed by `hmaster`; async streaming, never a blocking frame-thread read; tested with a full and a corrupt Rookery.
- Built against HABI-2 gates only; no native traps into the Sunrise/Daybreak/Noonlight compat handlers.
- Zenith Errata Sheet read end to end.

The line has always been one evolving platform — Alpha ISA spine, additive GX SIMD, carried-forward HABI, the nest/aerie scratchpad, the Kingfisher egg. Zenith's new muscles are the second core and the RBox coherency window. Master those two and the rest is the Halcyon engine craft you already know.
