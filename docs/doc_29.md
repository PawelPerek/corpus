# HBI Bus Family Protocol Reference (HBI/1–HBI/4)

**Manifest #29 · Bus/Register Reference · G4–G7 (cross-generational)**
**Halcyon Microsystems, Inc. — Console Systems Architecture Group**
**Applies to:** Astra (Vega, HBI/1) · Corona (Rigel, HBI/2) · Meridian (Antares, HBI/3) · Zenith (Polaris, HBI/4)
**Status:** Canonical · Frozen fields marked [F]

---

## 0. Purpose and Frozen Baseline

HBI (Halcyon Bus Interconnect) is not four buses. It is one transaction grammar, defined at Astra in 1991 and carried — widened, tagged, and finally routed on-die — to Zenith in 2006. This document specifies the parts of that grammar that **do not change**: the address-phase layout, the byte-enable encoding, and the MMIO decode map. Those three items are load-bearing for backward compatibility. A Gen4 title trapped and re-vectored on a Gen7 machine issues, at the bottom of the emulation stack, a bus transaction whose command nibble, byte-enable semantics, and target decode window are bit-for-bit what Larke drove in 1991. If any of the three drifted, the compat stacks documented in *Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian* and *Gen7 Backward-Compatibility Deep-Dive: Three Generations on Zenith* would decode legacy accesses to the wrong agent.

Everything else — data-path width, clock, arbitration depth, split vs. blocking, on-die vs. off-die — is versioned and evolves. This reference treats the frozen spine first, then the per-version deltas.

Fields tagged **[F]** are frozen across HBI/1–HBI/4 and must never be re-encoded by a downstream part.

---

## 1. Signal Groups (nominal, per version)

HBI is a synchronous, single-clock, master-arbitrated bus in HBI/1 and HBI/2; a split-transaction bus with outstanding-request tags in HBI/3; and an on-die packet router with an external legacy bridge in HBI/4. The logical signal groups are constant even as their physical realization moves from board traces to on-die wires.

| Group | Purpose | HBI/1 | HBI/2 | HBI/3 | HBI/4 |
|---|---|---|---|---|---|
| `HBI_CMD[3:0]` [F] | Command nibble | 4b | 4b | 4b | 4b (in header flit) |
| `HBI_ADR[31:0]` [F] | Physical address, byte-granular | 32b | 32b | 32b | 40b (32b legacy-aliased) |
| `HBI_BE[n:0]` [F] | Byte-enable, one bit per lane, active-low | 2b | 4b | 16b | 32b |
| `HBI_DAT` | Data path | 16b | 32b | 128b | 256b |
| `HBI_REQ_/GNT_` | Arbitration handshake | pin pair | pin pair | credit | credit |
| `HBI_ADS_` | Address strobe | yes | yes | folded into REQ flit | header flit |
| `HBI_RDY_` | Data-phase ready | yes | yes | per-beat | per-flit valid |
| `HBI_TAG[3:0]` | Split-transaction ID | — | — | 4b (16 outstanding) | 6b (64 outstanding) |
| `HBI_RESP[1:0]` | Completion status | implicit | implicit | 2b | 2b |

The clock and width per version are the canonical figures: HBI/1 is **16-bit @ 33 MHz → 66 MB/s**; HBI/2 is **32-bit @ 66 MHz → 264 MB/s**; HBI/3 is **128-bit @ 200 MHz split-transaction → 6.4 GB/s**; HBI/4 is the **256-bit on-die router fabric → ~22 GB/s**, with an external HBI/3-compatible bridge retained for legacy peripheral MMIO. These are the same numbers the four architecture overviews (*Halcyon Astra / Corona / Meridian / Zenith Hardware Architecture Overview*) quote at the system level; this document is where they become signal-level contracts.

---

## 2. The Frozen Transaction Grammar

Every HBI transaction, in every version, decomposes into the same three logical phases: **arbitration → address → data**. Split-transaction (HBI/3) and routing (HBI/4) do not add phases; they decouple the data phase from the address phase in time and space. The phases themselves are frozen.

### 2.1 Address Phase Layout [F]

The address phase presents, in one bus tick, the tuple `{HBI_CMD, HBI_ADR, HBI_BE}`. This tuple is the invariant. Its bit assignments:

- `HBI_CMD[3:0]` — command, see §3. The low three encodings (`READ`, `WRITE`, `MMIO-RD`, `MMIO-WR`) are frozen at their Gen4 values.
- `HBI_ADR[31:0]` — **byte** physical address. The bus is byte-addressed at the address phase even though data lanes are word-wide; the low bits select the starting lane and are honored together with `HBI_BE`.
- `HBI_BE` — see §2.2.

The address is always presented in full 32-bit form even where the upper bits are constant for a given agent. HBI/4 widens the physical address to 40 bits for the on-die memory controller's 256 MB GDDR space and beyond, but any transaction targeting the legacy window `0x0000_0000–0x1FFF_FFFF` is decoded on the low 32 bits exactly as HBI/1 decoded them — this is the mechanism by which trapped Gen4/Gen5 MMIO accesses land on the right register block. See §6 and *Zenith Memory Map & Router Fabric Reference*.

### 2.2 Byte-Enable Encoding [F]

`HBI_BE` is a **bitmask, one bit per byte lane of the data path, asserted LOW to enable that lane.** This is the single most-frozen field in the family; it is what lets a sub-word Gen4 store execute unchanged on a 256-bit Gen7 data path.

- HBI/1: `HBI_BE[1:0]` — 2 lanes (16-bit path). `BE=b'10` enables byte 0 only; `BE=b'01` enables byte 1 only; `BE=b'00` enables both (16-bit access).
- HBI/2: `HBI_BE[3:0]` — 4 lanes.
- HBI/3: `HBI_BE[15:0]` — 16 lanes.
- HBI/4: `HBI_BE[31:0]` — 32 lanes.

Rules, invariant across versions:

1. **Alpha little-endian byte order.** Lane `k` carries `HBI_ADR` byte `(base & ~(W-1)) + k`, where `W` is the data-path width in bytes. Byte-within-word selection is `HBI_BE` alone; the low `log2(W)` bits of `HBI_ADR` are advisory (they name the natural start) and must be consistent with `HBI_BE` or the transaction is malformed (see errata note below).
2. **Contiguity is not required for MMIO.** A register write may assert a non-contiguous mask (e.g. `BE` enabling lanes 0 and 3). Memory writes to cacheable RAM in HBI/3/HBI/4 **must** be contiguous within a naturally aligned sub-block; the merge buffer rejects sparse cacheable writes.
3. **Read byte-enables are honored for MMIO** (some device registers have read side effects gated per byte) and **ignored for cacheable RAM reads** (a cache line fill always transfers the full line regardless of `HBI_BE`).

*Errata note (cross-ref: Astra & Corona Consolidated Errata Sheet).* On Larke stepping A0, a store with `HBI_ADR[0]=1` but `HBI_BE=b'00` (16-bit access at an odd byte) silently completed as an aligned 16-bit write to the even address rather than trapping. The Sunrise PALcode masks this; later steppings trap it as an unaligned-access fault.

### 2.3 Timing — HBI/1 / HBI/2 Blocking Transaction

The base (non-split) transaction is a classic arbitrate–address–data handshake. Textual timing for a single 16-bit read on HBI/1 (clock `T` = 30.3 ns @ 33 MHz):

```
Cycle:      T0     T1     T2     T3     T4     T5
CLK        __|‾‾|__|‾‾|__|‾‾|__|‾‾|__|‾‾|__|‾‾|__
HBI_REQ_   ‾‾\____________________________/‾‾‾‾‾   master asserts REQ
HBI_GNT_   ‾‾‾‾‾\______________________/‾‾‾‾‾‾‾‾   arbiter grants at T1
HBI_ADS_   ‾‾‾‾‾‾‾‾\_____/‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾   address strobe at T2
HBI_CMD    ----<  READ  >----------------------   command valid @ T2
HBI_ADR    ----< 0x1E00_0400 >------------------   register address @ T2
HBI_BE     ----<  b'00   >----------------------   both lanes
HBI_RDY_   ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾\_____/‾‾‾‾‾‾‾‾‾‾   slave asserts RDY @ T4
HBI_DAT    --------------------< data >---------   16b returned @ T4
```

Address-to-data latency for an on-board MMIO read is fixed at **2 bus cycles** (T2→T4) on HBI/1; RAM reads from fast-page-mode DRAM add **3–5 cycles** of page/precharge depending on row hit. HBI/2 preserves the identical waveform at 66 MHz (`T` = 15.15 ns) with a 32-bit `HBI_DAT` and 4-bit `HBI_BE`; MMIO read latency stays **2 cycles** but each transfer moves twice the bytes. Burst reads (`READ-BURST`) hold `HBI_RDY_` low across N consecutive beats after the first data cycle; the burst length is implied by command and the agent's fixed line size (Astra: 4-beat; Corona: 4-beat 32-bit).

The **address-phase tuple in the waveform above is identical on every version.** A Gen4 pad-register read at `0x1E00_0400` drives `{READ, 0x1E00_0400, b'00}`; a Gen7 machine running that same title, having trapped the access, ultimately drives `{READ, 0x1E00_0400, ...}` across the external HBI/3 legacy bridge, and the decode lands on the pad-register alias. Same tuple, four generations apart.

---

## 3. Command Encoding by Version

`HBI_CMD[3:0]`. Encodings are **additive**: a value defined at gen N keeps its meaning at gen N+1; new gens claim previously reserved codes. The frozen core (`0x0`–`0x3`, `0x8`, `0x9`) is honored by every decoder including the Gen7 legacy bridge.

| CMD | Mnemonic | Introduced | Semantics |
|---|---|---|---|
| `0x0` | `IDLE` [F] | HBI/1 | Bus parked; no address phase. |
| `0x1` | `READ` [F] | HBI/1 | Cacheable/memory read, single beat. |
| `0x2` | `WRITE` [F] | HBI/1 | Cacheable/memory write, single beat. |
| `0x3` | `RMW-LOCK` [F] | HBI/1 | Atomic read-modify-write; bus held (blocking) for the pair. Maps to Alpha LDx_L/STx_C semantics; see *HABI-1 → HABI-2 ABI Reference & Migration Guide*. |
| `0x4` | `READ-BURST` | HBI/1 | Multi-beat cache-line fill. |
| `0x5` | `WRITE-BURST` | HBI/1 | Multi-beat cache-line writeback. |
| `0x6` | `MMIO-RD` [F] | HBI/1 | Ordered, non-cacheable device read; `HBI_BE` byte-honored. |
| `0x7` | `MMIO-WR` [F] | HBI/1 | Ordered, non-cacheable device write. |
| `0x8` | `INT-ACK` [F] | HBI/1 | Interrupt-acknowledge; returns vector on `HBI_DAT`. |
| `0x9` | `DMA-STREAM` [F] | HBI/1 | Agent-to-agent DMA burst (GPU/audio pull from RAM). |
| `0xA` | `SPLIT-RD-REQ` | HBI/3 | Non-blocking read request; carries `HBI_TAG`. |
| `0xB` | `SPLIT-RD-RSP` | HBI/3 | Deferred read completion; matches `HBI_TAG`. |
| `0xC` | `SPLIT-WR-REQ` | HBI/3 | Posted/non-blocking write; `HBI_TAG` for completion. |
| `0xD` | `PROBE` | HBI/4 | Coherency probe (snoop) issued by the on-die router / RBox. |
| `0xE` | `PROBE-RSP` | HBI/4 | Snoop response (clean/dirty/shared) to the router. |
| `0xF` | `RESERVED` | — | Illegal; decoders must NACK. |

Notes:

- HBI/1 and HBI/2 **do not** emit `0xA`–`0xF`; every transaction is blocking. `DMA-STREAM` (`0x9`) existed from Gen4 for the Kingfisher-1 blitter and Sanderling DSP pulling from UMA — this is why the GPU could draw into main RAM without a separate VRAM path on Astra.
- HBI/3 keeps `0x1`/`0x2` (blocking) legal for ordered MMIO and for the trap-window emulator, which deliberately issues **blocking** legacy transactions so that Gen4/Gen5 ordering is preserved bit-exactly. The split forms (`0xA`–`0xC`) are used only for native Gen6 cacheable traffic.
- HBI/4's `PROBE`/`PROBE-RSP` are the wire form of the RBox coherency window (§5.3). They never appear on the external legacy bridge; a Gen4/5/6 title has no coherency traffic, so the bridge decoder treats `0xD`/`0xE` as illegal, matching pre-Gen7 behavior.

---

## 4. HBI/3 — Split-Transaction (Gen6, Meridian / Antares)

The move to Osprey's out-of-order core made the blocking bus a bottleneck: a single L2 miss (256 KB 8-way, see *HMS-6264 "Osprey" Programmer's Reference Manual*) could stall the bus for the full DRAM latency while three other ready requests waited. HBI/3 decouples request from response.

### 4.1 Tagged Request/Response

An initiator issues `SPLIT-RD-REQ` with a 4-bit `HBI_TAG` (16 outstanding transactions per initiator) and **releases the bus** on the following cycle. The target, when data is ready, arbitrates for the bus and issues `SPLIT-RD-RSP` echoing the tag. The initiator matches by tag; ordering between differently tagged transactions is **not** guaranteed and must be enforced by the initiator's memory model (Alpha's weak ordering; barriers via `MB`/`WMB`).

Textual timing, two overlapped reads (128-bit path, `T` = 5.0 ns @ 200 MHz):

```
Cycle:    C0    C1    C2    C3    C4    C5    C6    C7    C8
CLK      _|‾|__|‾|__|‾|__|‾|__|‾|__|‾|__|‾|__|‾|__|‾|__
Bus      <REQ  ><REQ  >< .. free .. ><RSP  ><RSP  >< .. >
CMD       SRDrq SRDrq                SRDrsp SRDrsp
TAG       0x3   0x7                  0x3    0x7
ADR       A0    A1
DAT                                  D(A0)  D(A1)
```

Between C2 and C5 the bus is free for other initiators — the GPU (KF3) and Plover audio DSP interleave their own tagged traffic here. This is what turns the raw 128-bit @ 200 MHz path into a **usefully** 6.4 GB/s fabric under an OoO core, rather than a nominally-fast bus starved by round-trip latency.

### 4.2 Ordering and the Legacy Escape Hatch

Split transactions are cacheable-memory only. **All MMIO (`0x6`/`0x7`) remains strictly ordered and blocking** on HBI/3. This is deliberate and load-bearing: the back-compat trap window (see *Gen6 Backward-Compatibility Deep-Dive*) re-vectors Gen4/Gen5 device accesses to HLE handlers, and those handlers issue ordered blocking MMIO to the emulated register blocks. If HBI/3 had allowed legacy MMIO to go split, the strict device-ordering that Gen4/5 titles assume would break. The legacy low window `0x0000_0000–0x1FFF_FFFF` is therefore hard-wired to the blocking, ordered transaction class in the Meridian decoder — see *Meridian Memory Map & MMIO Register Reference*.

### 4.3 Completion Status

`HBI_RESP[1:0]` on the response:

| RESP | Meaning |
|---|---|
| `b'00` | OK — data valid. |
| `b'01` | RETRY — target busy; initiator re-issues same tag. |
| `b'10` | NACK — illegal command/address; initiator raises a machine check. |
| `b'11` | Reserved. |

---

## 5. HBI/4 — On-Die Router Fabric (Gen7, Zenith / Polaris)

Zenith's Goshawk brings EV7's headline feature into the console line: **on-die memory controllers plus an on-die router.** Halcyon ships two Goshawk cores on one die tied by that router (the line's only multi-core part, per *Halcyon Zenith Hardware Architecture Overview*). HBI/4 is no longer a shared board bus at all for system traffic — it is the router fabric. RFC-611 (*On-Die Memory Controller & Router Adoption for Goshawk*) records the adoption argument and the back-compat risk this section resolves.

### 5.1 Flit Format

HBI/4 packetizes the frozen address tuple into a **header flit** followed by data flits. The header flit carries `{HBI_CMD, HBI_ADR[39:0], HBI_BE-descriptor, HBI_TAG[5:0], src-port, dst-port}`. `HBI_TAG` widens to 6 bits (64 outstanding per initiator). Data flits are 256-bit. The point is that `HBI_CMD` and the address/BE semantics inside the header flit are **the same fields** as the HBI/1 address phase; the router transports them, it does not redefine them.

Ports on the router:
- P0, P1 — Goshawk core 0, core 1
- P2 — on-die GDDR memory controller (256-bit → ~22 GB/s)
- P3 — RBox coherency window to Kingfisher-4 GPU
- P4 — external HBI/3 legacy bridge (peripheral MMIO, optical/HDD interface, HPort/4)

### 5.2 Legacy Bridge Decode (P4) — the Back-Compat Contract

Any transaction whose `HBI_ADR[39:32] == 0x00` and `HBI_ADR[31:0]` falls in `0x0000_0000–0x1FFF_FFFF` is routed to **P4, the external HBI/3-form legacy bridge**, and decoded there with the **frozen Gen4 decode map (§6).** This is the entire reason the external bridge exists: it presents trapped Gen4/Gen5/Gen6 MMIO to a decoder that is byte-for-byte the historical one. The three-image compat stack in Gloaming (Sunrise/Daybreak/Noonlight PALcode, per *HSF "Gloaming" Menu OS & Firmware Specification*) issues legacy device accesses; the router steers them to P4; the bridge decodes them exactly as Astra/Corona/Meridian did. See *Gen7 Backward-Compatibility Deep-Dive: Three Generations on Zenith* and *Zenith Memory Map & Router Fabric Reference*.

### 5.3 RBox Coherency (P3)

The RBox exposes an L2-coherent window so the two Goshawk cores and KF4 share memory coherently — the mechanism used, among other things, to emulate the older consoles' UMA behavior (where KF1/KF2 drew straight into main RAM). Coherency is maintained with `PROBE`/`PROBE-RSP` (`0xD`/`0xE`) between P0/P1/P3. A `PROBE` carries the target line address in the frozen `HBI_ADR` field; `PROBE-RSP` returns:

| PROBE-RSP code | Line state reported |
|---|---|
| `b'00` | INVALID (miss) |
| `b'01` | SHARED (clean, retained) |
| `b'10` | EXCLUSIVE-CLEAN |
| `b'11` | MODIFIED (dirty; supplier will write back) |

Coherency probes are confined to the on-die ports. The legacy bridge (P4) is **non-coherent** — correct, because no pre-Gen7 title assumes a coherent GPU. When Gloaming emulates Gen4 UMA, it maps the emulated legacy RAM into the coherent window and lets the RBox keep KF4's fallback fixed-function pipe (which retains KF3/KF2/KF1 behavior) coherent with the emulating core.

### 5.4 Timing — Router Header + Burst

```
Flit:     F0       F1     F2     F3     F4
          HEADER   DATA0  DATA1  DATA2  DATA3
CMD/dst   SRDrsp/P0
TAG       0x2A
ADR       0x0_9F40_0000  (GDDR, high map)
DAT                256b   256b   256b   256b
```

A 4-flit data burst moves 128 bytes; at the router's internal rate this sustains the ~22 GB/s figure to the GDDR controller (P2). Cross-port latency (P0→P2→P0) for a GDDR read is **~11 router cycles**; a P0→P4 legacy MMIO read is deliberately slower and ordered, matching the pace a Gen4/5 title expects (and is anyway invisible to native Gen7 code).

---

## 6. The MMIO Decode Map [F] — Load-Bearing Across All Four Generations

This is the preserved artifact. Every generation's memory-map document (*Astra / Corona / Meridian Memory Map & MMIO Register Reference*, *Zenith Memory Map & Router Fabric Reference*) grows the sizes and adds high windows, but the **base offsets and the intra-MMIO block layout below are frozen from Astra forward.** Trapped legacy accesses decode here.

### 6.1 Top-Level Windows [F]

| Base | Window | Astra size | Grown to (G7 legacy view) |
|---|---|---|---|
| `0x0000_0000` | Main RAM (UMA) | 2 MB | aliased legacy RAM in coherent window |
| `0x0800_0000` | Talon cartridge (memory-mapped, XIP) | 1–4 MB | emulated cart image (compat) |
| `0x1E00_0000` | **MMIO block** (GPU/audio/pad/system) | 4 MB span | frozen, bridged to P4 |
| `0x1F00_0000` | nest-RAM alias (scratchpad window) | 2 KB → grown | aerie alias (compat) |
| `0x1FC0_0000` | Boot ROM | 128 KB | 8 MB flash (Gloaming), legacy image at same base |

Above `0x8000_0000` is the Gen6+ high memory map for the OoO core (and, on Gen7, the 40-bit GDDR space); nothing in the legacy `0x0000_0000–0x1FFF_FFFF` band was ever moved, which is precisely why the trap-and-decode path works. The nest/aerie scratchpad thread (2 KB nest on Astra → 16 KB nest-2 on Corona → 32 KB aerie on Meridian → 64 KB aerie on Zenith) keeps its architectural alias at `0x1F00_0000` so tight display/audio-loop code techniques carry forward.

### 6.2 Intra-MMIO Block Layout [F]

The `0x1E00_0000` MMIO span sub-decodes as follows. These sub-offsets are frozen; the register semantics are elaborated per generation in the respective memory-map references.

| Offset from `0x1E00_0000` | Block | Owner (G4 → G7) |
|---|---|---|
| `0x00_0000` | GPU register file | KF1 → KF2 → KF3 → KF4 |
| `0x00_0400` | Pad / controller port regs | HPort/1 → /2 → /3 → /4 |
| `0x00_0800` | Interrupt controller | system |
| `0x00_0C00` | DMA engine descriptors (`DMA-STREAM`) | system |
| `0x08_0000` | Audio DSP register file | Sanderling → Sanderling-2 → Plover → Plover-2 |
| `0x08_0400` | ARAM window control | audio |
| `0x0C_0000` | Boot/reset/clock control | system |
| `0x0E_0000` | Media/storage controller | Talon → Halo-MO → Aperture (DVD) → Aperture-2 |

The pad-register block at `0x1E00_0400` is the canonical example used throughout the compat literature: the Kingfisher boot easter egg (Down + Select + both secondary buttons) is detected by reading this block, and because the block sits at the same offset on all four machines and the byte-enable semantics are frozen, the egg's trigger works when a Gen4 title boots on Gen7 silicon. Service manuals (see *Service & Repair Manual: Zenith*) use "does the Gen4 kingfisher draw?" as the canonical "is the compat PALcode live and is the legacy MMIO decode intact?" diagnostic — a direct, human-visible test of this decode map.

### 6.3 Decode Precedence [F]

When multiple windows could match (they cannot in a correct map, but the decoder is specified defensively), precedence is: Boot ROM > MMIO > nest/aerie alias > cartridge > RAM. On HBI/4 the router applies this precedence **only** for addresses steered to P4; native high-map (`≥ 0x8000_0000`) addresses bypass legacy decode entirely and go straight to the GDDR controller at P2.

---

## 7. Cross-Generational Compatibility Summary

The three frozen items and how each version honors them:

- **Address-phase tuple `{CMD, ADR, BE}`** — identical fields HBI/1→/4. Widened data path and 40-bit address (G7) never touch the legacy 32-bit decode.
- **Byte-enable = active-low per-lane mask, little-endian** — a sub-word Gen4 store is expressible and correctly targeted on the 256-bit Gen7 path.
- **MMIO decode map** — base offsets `0x1E00_0000` (MMIO), `0x1F00_0000` (scratchpad alias), `0x1FC0_0000` (ROM), `0x0800_0000` (cart) and the intra-MMIO sub-block table are frozen; every generation grows sizes, none moves a base.

The bus is where backward compatibility is ultimately *enforced*: PALcode traps (HABI-1 syscalls, per *HABI-1 → HABI-2 ABI Reference & Migration Guide*) and the compat sleds/PALcode images handle the software and media, but the last mile — getting a 1991 device access to the right register — is the frozen HBI grammar in this document. The strategic choice to keep custom Alpha silicon rather than move to commodity x86 (ADR-703) is what made a single evolving bus grammar possible at all; a bought-in platform would have had no such spine.

---

## 8. Quick Reference — Per-Version Table

| | HBI/1 (G4 Astra) | HBI/2 (G5 Corona) | HBI/3 (G6 Meridian) | HBI/4 (G7 Zenith) |
|---|---|---|---|---|
| Data path | 16-bit | 32-bit | 128-bit | 256-bit |
| Clock | 33 MHz | 66 MHz | 200 MHz | router fabric |
| Peak BW | 66 MB/s | 264 MB/s | 6.4 GB/s | ~22 GB/s |
| Transaction | blocking | blocking | split (tagged, 16 o/s) | routed (tagged, 64 o/s) |
| Coherency | none (UMA) | none (UMA) | none | RBox L2-coherent |
| `HBI_BE` width | 2b | 4b | 16b | 32b |
| New CMDs | core `0x0`–`0x9` | (unchanged) | `0xA`–`0xC` split | `0xD`/`0xE` probe |
| Legacy decode | native | native | low-window preserved, ordered | external HBI/3 bridge (P4) |
| Cross-refs | Doc #1, #14 | Doc #2, #15 | Doc #3, #16, #36 | Doc #4, #17, #37, RFC-611 |

---

*End Manifest #29. Frozen fields [F] are governed by the Canon baseline; proposals to alter any frozen field require an ADR and sign-off from the Console Systems Architecture Group. Contradictions with the four memory-map references or the two back-compat deep-dives must be resolved in favor of this document for bus-level semantics and in favor of the memory-map references for per-generation register detail.*
