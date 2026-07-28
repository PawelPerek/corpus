# Manifest #28 — HABI-1 → HABI-2 ABI Reference & Migration Guide

**Document class:** ABI / register reference (cross-generational, G4–G7). **Applies to:** Astra (Vega, HMS-1064 "Larke"), Corona (Rigel, HMS-5164 "Sparrow"), Meridian (Antares, HMS-6264 "Osprey"), Zenith (Polaris, HMS-7364 "Goshawk"). **Supersedes:** none — this is the anchor spec. **Normative for:** all four HSF PALcode images (Sunrise/Daybreak/Noonlight/Gloaming) and all four SDK toolchains.

**Reading note.** HABI-1 is the ABI that shipped with Astra in 1991 and was frozen at Corona in 1996. HABI-2 is the Gen6/7 superset. **Everything in §2–§6 is HABI-1 and is a strict subset of HABI-2; §7 is the HABI-2-only delta.** A conforming HABI-1 object is, by construction, a conforming HABI-2 object. The reverse is false, and §8 lists exactly the traps that make it false. This document assumes the Alpha AXP base ISA and PALcode privilege model documented in **"Alpha AXP Console Subset & GX SIMD Extension Reference"** (Manifest #9); only the console ABI layered on top is normative here.

---

## 1. Terms and invariants

HABI = *Halcyon Application Binary Interface*: the calling convention, the syscall gate scheme, and the fixed struct layouts by which a user-mode object talks to PALcode and to sibling objects. It is not the ISA (that is frozen Alpha AXP, additive GX only) and it is not the bus (that is HBI, see **"HBI Bus Family Protocol Reference, HBI/1–HBI/4"**, Manifest #29).

Three invariants hold across all four generations and are the reason a 1991 Astra binary links and runs against 2006 Gloaming PALcode:

- **I1 — Register roles are frozen.** The integer/FP register partition in §2 is identical on Larke, Sparrow, Osprey, and Goshawk. Later cores added microarchitecture (renaming on Osprey, dual-core on Goshawk) but never renumbered or repurposed an ABI register.
- **I2 — Gate numbers are append-only.** A HABI gate number, once assigned, is never reused for a different service and never retired. HABI-2 adds gates above the HABI-1 ceiling; it does not perturb `0x00–0x4F`.
- **I3 — Struct layouts are size-and-offset stable within a family, and grown only by tail-append.** A HABI-1 `hc_ctx` is a byte-identical prefix of a HABI-2 `hc_ctx2`. Field offsets never move; new fields land past the old `sizeof`.

---

## 2. Register conventions (HABI-1, frozen)

Alpha AXP exposes 32 integer registers (R0–R31, R31 hardwired zero) and 32 FP registers (F0–F31, F31 hardwired zero), all 64-bit. HABI-1 assigns roles as follows. This table is identical on all four consoles.

| Reg | ABI name | Role | Saved by |
|-----|----------|------|----------|
| R0 | v0 | Integer return value; syscall selector on gate entry | caller |
| R1–R8 | t0–t7 | Temporaries | caller |
| R9–R14 | s0–s5 | Saved | callee |
| R15 | s6 / fp | Frame pointer (optional) | callee |
| R16–R21 | a0–a5 | Integer args 0–5 | caller |
| R22–R25 | t8–t11 | Temporaries | caller |
| R26 | ra | Return address | caller |
| R27 | pv / t12 | Procedure value (entry: address of callee) | caller |
| R28 | at | Assembler/PAL scratch — **volatile across gate calls** | caller |
| R29 | gp | Global pointer (per-object GOT base) | caller |
| R30 | sp | Stack pointer (16-byte aligned at call) | callee |
| R31 | zero | Reads 0, writes discarded | — |
| F0, F1 | — | FP return value (F0 real, F1 imag/high) | caller |
| F2–F9 | — | Saved FP | callee |
| F10–F15 | — | Temporaries | caller |
| F16–F21 | — | FP args 0–5 | caller |
| F22–F30 | — | Temporaries | caller |
| F31 | fzero | Reads 0.0 | — |

**Argument passing.** The first six integer-class arguments go in a0–a5; the first six FP-class in F16–F21. Slots are *positional, not packed*: argument N consumes integer slot N or FP slot N by its type, and the other file's slot N is left undefined (this mirrors stock Alpha and lets a mixed prototype be dispatched without a classifier). Arguments 7+ spill to the stack at `0(sp), 8(sp), …`, each occupying 8 bytes regardless of width. Structs larger than 16 bytes are passed by hidden reference (caller-allocated, callee-owned copy); a struct return larger than 16 bytes uses a hidden pointer in a0, shifting real args to a1.

**GX registers.** The GX MAC group on Larke (packed 16-bit MAC on the integer datapath) aliases t8–t11 as its accumulator set and is **entirely caller-saved**; no HABI-1 callee preserves GX state across a call. GX2 on Sparrow promotes this to a real 64-bit SIMD file that aliases F22–F30 for its packed lanes — still caller-saved. This "GX is volatile" rule is load-bearing for forward compat: because no HABI-1 code ever expected GX/GX2 state to survive a call, GX3 (128-bit, Osprey) and GX4 (FMA + 4×4 matrix, Goshawk) could widen the lanes without an ABI break. See **"HMS-5164 'Sparrow' Programmer's Reference Manual"** (Manifest #6) for the GX2 lane map and Manifest #9 for the additive opcode table.

---

## 3. Stack frame and unwind

The stack grows down. At the point of a `bsr`/`jsr` call, sp is 16-byte aligned and points at the caller's outgoing-argument area (arg spill slots 7+). A callee that uses the stack builds a **fixed-frame** or a **register-frame** prologue:

- **Fixed frame:** `lda sp, -F(sp)` where F is a 16-byte multiple; ra saved at `0(sp)` if the callee is non-leaf; saved registers (s0–s6, F2–F9 as used) below that. This is the only frame kind HABI-1 defines and the only kind the Sunrise/Daybreak unwinder understands.

Each procedure carries a 16-byte **HABI procedure descriptor** (`hc_pdsc`) in a parallel `.pdata`-equivalent section named `.hpd`, keyed by code address:

```
struct hc_pdsc {          // 16 bytes, 8-byte aligned
    uint32 begin_off;     // +0  code start, offset from .hpd base
    uint32 frame_size;    // +4  bytes of fixed frame (F)
    uint16 ireg_mask;     // +8  saved integer regs (bit n = Rn)
    uint16 freg_mask;     // +10 saved FP regs (bit n = Fn)
    uint8  ra_slot;       // +12 ra save offset / 8, or 0xFF if leaf
    uint8  flags;         // +13 bit0 uses_gp, bit1 has_handler, bit2 gx_live
    uint16 handler_off;   // +14 exception handler offset / 4, else 0
};
```

The unwinder walks `.hpd` by binary search on `begin_off`; this is the same structure Osprey's PALcode reads when it needs to synthesize a stack trace during a `gentrap`, and the same one the Gen6 back-compat trap window consults to unwind a trapped Corona binary (see **"Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian"**, Manifest #36). HABI-2 does not change `hc_pdsc`; it reserves `flags` bit3 (`vext_live`, §7) which HABI-1 tools always emit as 0.

---

## 4. The syscall gate (HABI-1)

User code enters PALcode via the Alpha `CALL_PAL` instruction. HABI-1 defines a single unprivileged entry, **`CALL_PAL callsys` (PAL function `0x0083`)**, with the *service selector* in v0 and up to six arguments in a0–a5, exactly as an ordinary call. On return, v0 holds the result or a negated errno (`-1…-4095` is an error; the caller does `if (v0 <u 0xFFFF_F001) ok`). ra, gp, and sp are preserved by PALcode across the gate; t0–t11, a0–a5, and all GX lanes are clobbered.

Selectors are grouped by high nibble. The HABI-1 range is `0x0000–0x004F`; everything at or above `0x0050` is reserved and traps `SIGSYS` on Sunrise/Daybreak. The frozen HABI-1 gate map:

| Gate | Name | a0..a5 | Returns | Notes |
|------|------|--------|---------|-------|
| 0x00 | `sys_null` | — | 0 | ABI probe; also the Kingfisher-egg keepalive poll |
| 0x01 | `sys_exit` | a0=code | — | Terminates title; hands control to HSF |
| 0x02 | `sys_yield` | — | 0 | Cooperative yield to HSF vblank task |
| 0x04 | `sys_gettime` | a0=*hc_time | 0/-err | 60 Hz tick + RTC; see `hc_time` §6 |
| 0x05 | `sys_imb` | — | 0 | I-stream barrier (thin wrapper over `CALL_PAL imb`) |
| 0x08 | `sys_dl_submit` | a0=*hc_dlist,a1=len | 0/-err | Post GPU display list to KF (UMA path) |
| 0x09 | `sys_dl_wait` | a0=fence | 0/-err | Block until GPU fence retires |
| 0x0C | `sys_aud_voice` | a0=*hc_voice | 0/-err | Program a Sanderling/Sanderling-2 voice |
| 0x10 | `sys_pad_read` | a0=port,a1=*hc_pad | 0/-err | Read controller state |
| 0x11 | `sys_pad_rumble` | a0=port,a1=lvl | 0/-err | No-op on HC-1/HC-2 (returns 0) |
| 0x14 | `sys_cart_id` | a0=*hc_cart | 0/-err | Talon cart header (Astra/Corona save) |
| 0x15 | `sys_mo_read` | a0=lba,a1=n,a2=buf | 0/-err | Halo-MO block read (Corona; ENODEV on Astra) |
| 0x18 | `sys_map` | a0=va,a1=len,a2=prot | va/-err | Map fixed-window or ROM region |
| 0x19 | `sys_unmap` | a0=va,a1=len | 0/-err | — |
| 0x1A | `sys_nest_lock` | a0=slot | base/-err | Pin nest-RAM scratchpad window |
| 0x20 | `sys_sig` | a0=sig,a1=*handler | old/-err | Install trap handler (bpt/bugchk/gentrap) |
| 0x21 | `sys_sigret` | a0=*hc_ctx | — | Return from handler; restores `hc_ctx` |
| 0x28 | `sys_uniq` | a0=val (or -1 rd) | uniq | Thread-unique value (`rduniq`/`wruniq`) |
| 0x2C | `sys_hsf_call` | a0=fn,a1..=args | var | Escape into HSF runtime services |
| 0x30 | `sys_cache_op` | a0=op,a1=va,a2=len | 0/-err | Flush/invalidate (harmless no-op on Larke WT L1) |

Gates `0x03, 0x06, 0x07, 0x0A, 0x0B, 0x0D–0x0F, 0x12, 0x13, 0x16, 0x17, 0x1B–0x1F, 0x22–0x27, 0x29–0x2B, 0x2D–0x2F, 0x31–0x4F` are **reserved-in-HABI-1**: they trap `SIGSYS` on Gen4/5 but are the pool HABI-2 draws from (§7), so HABI-1 code must never call them.

**Why `CALL_PAL` and not a trap gate.** Alpha's PAL model lets Halcyon put the whole gate dispatcher in the boot-locked, console-specific PALcode image (Manifest #20, "Sunrise Boot ROM & System Software Specification"). That is the hook the entire back-compat story hangs on: on Meridian and Zenith the *same* `CALL_PAL callsys` with selector `0x0000–0x004F` is caught by the trap window and re-vectored to an HLE handler instead of native PALcode (§8).

---

## 5. Object and image format (HABI-1)

A HABI-1 executable is an **HCX** container (`0x7F 'H' 'C' 'X'`, big-endian Alpha, ELF-class layout with Halcyon section names). Load segments are `.text` (RX), `.rodata` (R), `.data`/`.bss` (RW), plus the ABI-mandated metadata sections:

- `.hpd` — procedure descriptors (§3).
- `.hgot` — global offset table; gp points 32 KB into it (`gp = .hgot + 0x8000`) so a signed 16-bit displacement reaches ±32 KB, the classic Alpha small-model window. Astra's 2 MB budget made the single-GOT small model mandatory; it was never relaxed (**"Design-Review Transcript: The Astra RAM-Size Debate"**, Manifest #43, is where that budget was set).
- `.hfix` — relocation/fixup table, entry format `{uint32 off; uint8 kind; uint8 sym_hi; uint16 sym_lo}`.
- `.hnote.abi` — a 12-byte note: `{uint16 habi_major; uint16 habi_minor; uint32 gx_level; uint32 min_gate}`. `habi_major=1` for HABI-1; `gx_level ∈ {0,1}` (GX or GX2); `min_gate` is the highest gate number the object calls, which the loader checks against the running PALcode's gate ceiling.

The loader rejects an image whose `min_gate` exceeds the ceiling — this is how a hypothetical HABI-2 binary is refused on Corona rather than crashing. Toolchain details are in **"Astra Developer SDK & Programming Guide"** (Manifest #24) and **"Corona Developer SDK & Programming Guide"** (Manifest #25).

---

## 6. Struct layouts (HABI-1, frozen prefixes)

All structs are big-endian, naturally aligned, no implicit tail padding beyond alignment. Offsets are frozen; HABI-2 tail-appends only.

```
struct hc_time {          // gate 0x04
    uint32 frame;         // +0  60 Hz frame counter since boot
    uint32 sub;           // +4  1/65536-of-frame fraction
    uint64 rtc_sec;       // +8  seconds since 1990-01-01 00:00 UTC (epoch: Astra launch year)
};                        // sizeof 16

struct hc_ctx {           // gate 0x21 signal context — the frozen prefix
    uint64 r[32];         // +0    R0..R31 (R31 present, always 0)
    uint64 f[32];         // +256  F0..F31
    uint64 pc;            // +512
    uint64 ps;            // +520  processor status
    uint64 gx_lo, gx_hi;  // +528  GX/GX2 accumulator snapshot (0 if !gx_live)
};                        // sizeof 544  — HABI-1 hc_ctx ends here

struct hc_pad {           // gate 0x10
    uint16 buttons;       // +0  bit0 A .. Kingfisher combo = Down|Select|Sec1|Sec2
    int8   stick_x;       // +2  HC-2+ analog (0 on HC-1)
    int8   stick_y;       // +3
    uint8  ltrig, rtrig;  // +4  HC-2+ analog shoulders
    uint16 pad_flags;     // +6  bit0 connected, bit1 analog_present
};                        // sizeof 8

struct hc_dlist {         // gate 0x08 header; command words follow
    uint32 magic;         // +0  'K''F''D''L'
    uint16 kf_target;     // +4  1=KF1 2=KF2 (fallback path selects here)
    uint16 n_cmds;        // +6
    uint64 fence;         // +8  retire fence, written back by GPU
};                        // sizeof 16
```

`hc_pad.buttons` deserves a note: bit assignments 0–7 (A, B, C, D face buttons; Sec1, Sec2; Select; Start) are the HC-1 "Merlin pad" map, and every later pad (Kestrel, Harrier, Peregrine) exposes that low byte unchanged beneath its extended controls. The **Kingfisher easter-egg combo — Down + Select + both secondary buttons — is `buttons & 0x00C6 | (dpad_down)`**, and PALcode's egg detector reads exactly these bits; the back-compat layers preserve the mapping so the egg fires identically on a Gen4 title booted on Zenith (Manifest #37, "Gen7 Backward-Compatibility Deep-Dive: Three Generations on Zenith," uses this as its canonical compat-live probe).

---

## 7. HABI-2 delta (Gen6/7 only)

HABI-2 is HABI-1 plus four additive facilities. Nothing below changes any §2–§6 definition; a HABI-1 object never touches any of it.

**7.1 Extended gate range `0x0050–0x00FF`.** HABI-2 raises the gate ceiling and populates the reserved pool. Selected additions:

| Gate | Name | Purpose |
|------|------|---------|
| 0x50 | `sys2_thread_create` | Second Goshawk core / HSF fiber (ENOSYS on Osprey single-core) |
| 0x51 | `sys2_thread_join` | — |
| 0x54 | `sys2_futex` | Cross-core wait/wake over the RBox coherency window |
| 0x58 | `sys2_dvd_read` | Aperture DVD block read (Meridian) |
| 0x59 | `sys2_bd_read` | Halo-BD block read (Zenith; ENODEV on Meridian) |
| 0x5A | `sys2_hdd_io` | Rookery HDD install/cache I/O (Zenith) |
| 0x60 | `sys2_aud_ucode` | Load Plover/Plover-2 microcode bank |
| 0x64 | `sys2_kf_shader` | Submit KF3/KF4 shader program |
| 0x68 | `sys2_rbox_map` | Map an L2-coherent CPU/GPU shared region (Goshawk RBox) |
| 0x70 | `sys2_fw_update` | Field-update entry (Noonlight/Gloaming flash) |
| 0x7C | `sys2_hle_query` | Ask PALcode which compat images are resident |

Gate `0x5A`/`0x59`/`0x68` return `-ENOSYS` on Meridian and are live on Zenith; a HABI-2 object is expected to feature-probe with `sys2_hle_query` (0x7C) rather than assume, because the same HABI-2 binary is meant to run on both Gen6 and Gen7. The `.hnote.abi` note carries `habi_major=2`, and `min_gate` now legitimately reaches into `0x50+`, which is exactly why the Corona loader's ceiling check (§5) refuses it.

**7.2 Extended context `hc_ctx2`.** HABI-2 tail-appends to `hc_ctx`:

```
struct hc_ctx2 {          // superset of hc_ctx (§6)
    struct hc_ctx base;   // +0   byte-identical 544-byte HABI-1 prefix
    uint64 gx3[4];        // +544 GX3 128-bit vector snapshot (2×128b as 4×64b)
    uint64 core_id;       // +576 issuing Goshawk core (0 on single-core Osprey)
    uint64 rbox_tag;      // +584 coherency epoch for RBox-mapped pages
    uint64 vext_flags;    // +592 bit0 gx4_live (FMA/matrix state present)
};                        // sizeof 600
```

Because `base` is the frozen 544-byte `hc_ctx`, a HABI-1 `sys_sigret` (gate 0x21) handed an `hc_ctx2` reads only the prefix and is correct; a HABI-2 handler reads the full 600 bytes. This is invariant **I3** in action.

**7.3 `hc_pdsc.flags` bit3 `vext_live`** and **`.hpd` handler ABI** unchanged otherwise (§3). GX4's matrix/FMA registers alias F22–F30 (still caller-saved), so bit3 is advisory for the unwinder, never required for correctness.

**7.4 TLS and gp for multi-core.** HABI-2 adds a per-core thread pointer obtained via an extended `sys_uniq` semantics (gate 0x28 with a1=1 selects the core-local slot). gp remains the small-model 32 KB-biased GOT base; Goshawk's larger memory did not relax the small model, because doing so would have broken the frozen `.hgot` convention that Astra set.

---

## 8. Forward-compatibility guarantees and the trap window

This is the section every later PALcode must satisfy. The guarantee is precise:

> **G — Any object conforming to HABI-1 (`.hnote.abi habi_major=1`, `min_gate ≤ 0x4F`, GX level ≤ 1) executes unmodified on Meridian and Zenith with identical observable ABI behavior, mediated by PALcode, without recompilation.**

The mechanism differs by generation but the contract does not:

- **Gen6 (Osprey / Noonlight): the back-compat trap window.** When Noonlight detects a Gen4 Talon cart or a Gen5 Halo-MO title, it installs the **Sunrise-compat** or **Daybreak-compat** PALcode image and arms the trap window. Thereafter every `CALL_PAL callsys` with selector `0x00–0x4F` and every access to the preserved legacy MMIO windows below `0x2000_0000` traps into an HLE handler instead of executing natively. The handler reads the frozen `hc_pdsc`/`hc_ctx`/gate-map definitions in this document to marshal arguments and unwind. Mechanics are documented at length in Manifest #36; the memory-map preservation it relies on is in **"Meridian Memory Map & MMIO Register Reference"** (Manifest #16).
- **Gen7 (Goshawk / Gloaming): the three-image compat stack.** Gloaming holds **all three** prior PALcode images (Noonlight/Daybreak/Sunrise) and selects one at boot per detected media (triple-pickup sled: Halo-BD/DVD/Halo-MO, plus retained cart path). The RBox coherency window is additionally used to emulate the old UMA behavior a Gen4/5 title expects (KF drawing into main RAM). Legacy MMIO still decodes through the retained external HBI/3 bridge. See Manifest #37 and **"Zenith Memory Map & Router Fabric Reference"** (Manifest #17).

Three concrete guarantees fall out of **G** and are testable:

1. **Gate stability.** A HABI-1 title calling `sys_pad_read` (0x10) on Zenith gets Peregrine-pad input folded down to the HC-1 low-byte map (§6). The button bits, including the Kingfisher combo, are bit-identical to what Larke returned in 1991.
2. **Struct stability.** A HABI-1 handler calling `sys_sigret` with a 544-byte `hc_ctx` is honored even though native Gloaming handlers use 600-byte `hc_ctx2`; the extra 56 bytes are simply not consumed.
3. **Errno stability.** The `-1…-4095` error convention (§4) is preserved verbatim; a Gen4 title's error checks compile-in as written and still work.

**What is *not* guaranteed:** cycle-exact timing. Osprey is out-of-order and Goshawk is dual-core at 1.4 GHz; a Gen4 title's busy-wait loops complete faster. Titles that encoded timing in instruction-count loops rather than `sys_gettime` (gate 0x04) are the classic compat-fault class in **"Zenith Errata Sheet (Goshawk/KF4/Gloaming)"** (Manifest #35). The ABI is preserved; wall-clock is not.

---

## 9. Migration guide: HABI-1 source → HABI-2

Most HABI-1 source needs **no** changes to be recompiled HABI-2; the point of the superset is that old idioms keep working. The migration steps that matter when a team *wants* Gen6/7 features:

1. **Recompile with `habi_major=2` in `.hnote.abi`.** The SDK does this automatically at `-mhabi=2` (default on the Meridian/Zenith toolchains, Manifests #26/#27). No register or stack change is needed; §2–§3 are identical.
2. **Feature-probe, do not assume.** Call `sys2_hle_query` (0x7C) once at init; branch on whether Halo-BD (0x59), HDD (0x5A), and RBox (0x68) gates are live, since the same binary targets both Gen6 and Gen7. Treat `-ENOSYS` as "run the Gen6 path."
3. **Adopt `hc_ctx2` in signal handlers only if you need GX3/GX4 or core_id.** Otherwise the frozen `hc_ctx` prefix is sufficient and portable back to Gen4/5 emulation.
4. **Do not widen GX assumptions silently.** GX/GX2 code runs unchanged on GX3/GX4 (opcodes are additive), but if you *emit* GX3/GX4 ops, set `.hpd flags` bit3 (`vext_live`) so the unwinder and the trap window snapshot the wider state.
5. **Do not touch the small-model GOT.** gp is still `.hgot + 0x8000`. Large-model relocations do not exist in either HABI; a >32 KB GOT is a link error by design.
6. **Threading is opt-in and Gen7-only in practice.** `sys2_thread_create` (0x50) returns `-ENOSYS` on single-core Osprey; write the single-threaded path first and gate the second Goshawk core behind the probe. RBox-shared buffers require `sys2_rbox_map` (0x68) and carry an `rbox_tag` epoch (`hc_ctx2 +584`) you must respect for coherency.

**Anti-patterns that break under emulation** (from field data, Manifest #40 and #34): (a) timing by instruction count instead of gate 0x04; (b) writing GPU registers by absolute MMIO address rather than `sys_dl_submit` (0x08) — legal on Gen4/5 native, HLE-trapped and slow under compat; (c) assuming GX/GX2 accumulators survive a call (they never did — §2); (d) reading past `sizeof(hc_ctx)` in a HABI-1 handler, which now aliases HABI-2 tail fields.

---

## 10. Cross-generational summary

HABI is the ABI half of the line's single-platform thesis, the peer of the frozen Alpha ISA spine (Manifest #9) and the widening-but-semantically-stable HBI bus (Manifest #29). The three move together: the ISA stays additive (GX→GX2→GX3→GX4), the bus keeps its transaction semantics and legacy MMIO base addresses while it widens (HBI/1→/4), and HABI keeps its registers, gates, and struct prefixes frozen while it supersets. That triple-freeze is what lets Gloaming boot a 1991 Astra cartridge, fold a wireless Peregrine pad down to the Merlin-pad button byte, and still draw the Kingfisher when you hold Down + Select + both secondaries — the same egg, through three layers of compat, because the ABI underneath never moved.

The load-bearing sentence, for any PALcode author who inherits this line: **gate numbers are append-only, register roles are frozen, and struct layouts grow only by tail-append.** Honor those three and forward compatibility is automatic; violate any one and you break every title shipped before you.
