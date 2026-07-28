# Manifest #17 — Zenith Memory Map & Router Fabric Reference

**Console:** Halcyon Zenith (codename Polaris), 7th generation, launch 2006
**Silicon:** HMS-7364 "Goshawk" dual-core (part marking HMS-7364D-1400), EV7-class Alpha AXP
**Fabric:** on-die memory controller + on-die RBox router, HBI/4 on-die fabric, retained external HBI/3 legacy bridge
**Firmware:** HSF "Gloaming" v4.x, 8 MB flash
**Document class:** memory-map / register reference. Subordinate to the Canon Bible (Rev 1.0). Every legacy base offset in this document is quoted from canon and must not be altered.

---

## 1. Scope and Address Model

This reference specifies the physical address space presented by the Goshawk on-die RBox router: the mapping of the 256 MB unified GDDR pool, the coherent GPU (RBox) window into that pool, the complete on-die MMIO register map (router, memory controller, coherency, and the retained HBI/3 legacy bridge), and the verbatim preservation of the Gen4/Gen5 low windows (`0x0000_0000`–`0x1FFF_FFFF`) and the Gen6 high map (above `0x8000_0000`) so that trapped legacy accesses decode to the correct target.

Goshawk implements the Alpha AXP 64-bit virtual model. Physical addressing on Zenith is **44-bit** (`PA[43:0]`); however, all legacy-visible and MMIO decode is contained within the low **32-bit plane** (`PA[31:0]`) so that Gen4/5/6 software — which only ever emits 32-bit physical addresses through the back-compat trap window — always lands in a decoded region. Address bits `PA[43:32]` are the **router extension field**: for legacy and single-node access they are zero; for inter-core router-node traffic and the extended GDDR aperture they select node and aperture as described in §7.

Three address classes exist:

| Class | Range | Coherency | Decoded by |
|---|---|---|---|
| **Legacy low plane** | `0x0000_0000`–`0x1FFF_FFFF` | cacheable (WB) | RBox → MCTL / HBI/3 bridge |
| **Gen6 high map** | `0x8000_0000`–`0xBFFF_FFFF` | mixed | RBox → MCTL / GPU aperture / HBI/3 |
| **Gen7 fabric plane** | `0xC000_0000`–`0xFFFF_FFFF` | mixed | RBox (native) |

The router itself is the sole decode authority. There is no external northbridge; the RBox terminates every load/store, resolves the target port, and either services it from an on-die memory controller channel, forwards it coherently to the peer core's L2, forwards it to the GPU's RBox coherency window, or gates it out through the external HBI/3 bridge to legacy peripheral MMIO.

---

## 2. Top-Level Physical Address Map

The following table is the master decode of the low 4 GB plane (`PA[31:0]`), as programmed by Gloaming at POST. Windows marked **(canon)** carry an address fixed by the Canon Bible and are immutable across the line.

| Base | Limit | Size | Region | Attr | Target port |
|---|---|---|---|---|---|
| `0x0000_0000` | `0x0FFF_FFFF` | 256 MB | **Main GDDR (system RAM)** (canon base) | WB, coherent | MCTL |
| `0x0800_0000` | `0x0BFF_FFFF` | (overlay) | **Talon cart decode window** (canon) — compat only | WT, non-cache | HBI/3 → cart HLE |
| `0x1000_0000` | `0x1DFF_FFFF` | — | reserved / unmapped (aborts to trap) | — | RBox abort |
| `0x1E00_0000` | `0x1EFF_FFFF` | 16 MB | **Legacy MMIO** (canon) — GPU/audio/pad register aliases | UC | HBI/3 bridge |
| `0x1F00_0000` | `0x1F0F_FFFF` | 1 MB | **Nest/aerie scratchpad alias** (canon) | WB, pinned | Core-local |
| `0x1FC0_0000` | `0x1FFF_FFFF` | 4 MB | **Boot ROM / Gloaming flash window** (canon) | UC / RO | HBI/3 → flash |
| `0x2000_0000` | `0x7FFF_FFFF` | — | reserved (legacy fence — aborts) | — | RBox abort |
| `0x8000_0000` | `0x8FFF_FFFF` | 256 MB | **Gen6 high system-RAM alias** | WB, coherent | MCTL |
| `0x9000_0000` | `0x9FFF_FFFF` | 256 MB | **GPU VRAM aperture (non-coherent, write-combine)** | WC | GPU port |
| `0xA000_0000` | `0xA0FF_FFFF` | 16 MB | **Gen6 HBI/3 config / legacy device space** | UC | HBI/3 bridge |
| `0xA100_0000` | `0xBFFF_FFFF` | — | reserved (Gen6 growth) | — | RBox abort |
| `0xC000_0000` | `0xCFFF_FFFF` | 256 MB | **RBox coherent GPU window** (see §6) | WB, coherent | RBox ↔ GPU |
| `0xD000_0000` | `0xDFFF_FFFF` | 256 MB | **GDDR direct aperture (CPU non-cached)** | UC | MCTL |
| `0xFC00_0000` | `0xFCFF_FFFF` | 16 MB | **MCTL (memory controller) registers** (§5) | UC | MCTL regs |
| `0xFD00_0000` | `0xFDFF_FFFF` | 16 MB | **HBI/3 legacy-bridge control registers** (§8) | UC | Bridge regs |
| `0xFE00_0000` | `0xFEFF_FFFF` | 16 MB | **RBox router registers** (§4) | UC | RBox regs |
| `0xFF00_0000` | `0xFF0F_FFFF` | 1 MB | **Per-core CSR block** (§4.4) | UC | Core-local |
| `0xFF10_0000` | `0xFFBF_FFFF` | — | reserved | — | RBox abort |
| `0xFFC0_0000` | `0xFFFF_FFFF` | 4 MB | **Gloaming flash high alias** (writable in update mode) | UC | HBI/3 → flash |

**Note on GDDR aliasing.** The physical 256 MB GDDR array appears at three coincident base addresses — `0x0000_0000` (cacheable system view, canon), `0x8000_0000` (Gen6 high alias), and `0xD000_0000` (uncached direct aperture) — plus the coherent GPU window at `0xC000_0000`. These are decode aliases of the *same* DRAM; the differing attributes (WB / WC / UC / coherent) are the only distinction. This aliasing is what lets Gen6 code (which expected a 32 MB pool at both low base and high base) run unmodified: it sees the same array at both `0x00…` and `0x80…`, exactly as Meridian presented it, with the pool simply grown from 32 MB to 256 MB.

---

## 3. Legacy Low-Window Preservation (`0x0000_0000`–`0x1FFF_FFFF`)

Per Canon Bible §3 items 3–4, every memory map in the line preserves the original base addresses so trapped old-console accesses decode correctly. The Gen6 back-compat trap window and the Gen7 three-image compat stack (Gloaming: Noonlight/Daybreak/Sunrise) re-vector Gen4/5/6 MMIO to these exact offsets. The values below are quoted from canon and are **frozen**.

| Canon offset | Origin gen | Legacy meaning | Zenith handling |
|---|---|---|---|
| `0x0000_0000` | G4 | Main RAM base | Decoded to MCTL WB view; compat images see RAM at offset 0 as always |
| `0x0800_0000` | G4 | **Talon cartridge** memory-map window | HBI/3 bridge raises a trap; cart HLE services reads (no physical cart on Zenith) |
| `0x1E00_0000` | G4 | **MMIO** — GPU/audio/pad registers | Routed to HBI/3 bridge; individual device offsets HLE-emulated (see §8.3) |
| `0x1F00_0000` | G4 | **nest-RAM alias** | Re-pointed to the Goshawk 64 KB aerie scratchpad; Gen4/5 nest offsets fold into aerie (see §3.1) |
| `0x1FC0_0000` | G4 | **Boot ROM** | Gloaming flash boot window; compat PALcode image is selected here at cold boot |

The three sub-windows a legacy title actually touches — `0x1E00_0000` (MMIO), `0x1F00_0000` (scratchpad), `0x1FC0_0000` (ROM) — are the load-bearing continuities. A Gen4 Astra title that pokes a KF1 sprite register at `0x1E00_00xx` or reads the boot ROM signature at `0x1FC0_0000` finds the byte it expects because these bases have not moved since 1991.

### 3.1 Scratchpad continuity (nest → aerie)

Canon §3 item 8 (nest/aerie thread): the fixed-window on-die scratchpad persists at a stable architectural role. Zenith's per-core **64 KB aerie** is aliased into the legacy `0x1F00_0000` window. Because the Gen4 nest was 2 KB and the Gen5 nest-2 was 16 KB — both strict subsets of 64 KB — a compat title's scratchpad offsets are valid unchanged; the upper aerie region beyond the legacy size is invisible to compat code and reserved for the native display/audio loops of the running title's era.

| Field | Gen4 nest | Gen5 nest-2 | Gen6 aerie | Gen7 aerie (this doc) |
|---|---|---|---|---|
| Size | 2 KB | 16 KB | 32 KB | **64 KB** |
| Alias base | `0x1F00_0000` | `0x1F00_0000` | `0x1F00_0000` | `0x1F00_0000` |
| Attr | pinned WB | pinned WB, GPU DMA | SW-managed, prefetch DMA | SW-managed, per-core, prefetch DMA |

---

## 4. RBox Router Registers (`0xFE00_0000`)

The RBox is the on-die crossbar that terminates all fabric traffic. It presents a **5-port** logical topology on Goshawk: two CPU-core ports, one memory-controller port, one GPU coherency port, and one legacy-IO port bridging to HBI/3.

| Port | ID | Attached agent |
|---|---|---|
| P0 | `0x0` | Goshawk core 0 |
| P1 | `0x1` | Goshawk core 1 |
| P2 | `0x2` | MCTL (on-die GDDR controller) |
| P3 | `0x3` | GPU (KF4) RBox coherency window |
| P4 | `0x4` | HBI/3 legacy bridge / IO |

Register offsets below are relative to the RBox register base `0xFE00_0000`. Width is bits. Reset values apply at cold reset before Gloaming reprograms the fabric.

### 4.1 RBox global control

| Offset | Reg | W | Fields | Reset |
|---|---|---|---|---|
| `0x0000` | `RB_CONFIG` | 32 | `[0]` router_en, `[1]` snoop_en, `[3:2]` arb_mode (0=RR,1=prio,2=age), `[7:4]` credit_depth, `[8]` coh_gpu_en | `0x0000_0000` |
| `0x0004` | `RB_STATUS` | 32 | `[4:0]` port_up bitmap, `[8]` fabric_idle, `[12]` credit_stall, `[16]` coh_active | `0x0000_0001` |
| `0x0008` | `RB_NODE_ID` | 32 | `[3:0]` this_node, `[7:4]` node_count, `[8]` is_root | `0x0000_0021` |
| `0x000C` | `RB_ERR_STATUS` | 32 | `[0]` decode_abort, `[1]` coh_timeout, `[2]` credit_overflow, `[3]` bad_port, `[15:8]` err_port | `0x0000_0000` |
| `0x0010` | `RB_ERR_ADDR` | 64 | latched PA of last decode/coherency fault | `0x0` |
| `0x0018` | `RB_ERR_CLEAR` | 32 | W1C of `RB_ERR_STATUS` bits | `0x0000_0000` |
| `0x0020` | `RB_ARB_WEIGHT` | 32 | `[3:0]`..`[19:16]` per-port arb weight (P0–P4) | `0x0001_1111` |

### 4.2 Per-port routing table

One 16-byte descriptor per port, base `0x0100 + (port × 0x10)`.

| Offset | Reg | W | Fields | Reset |
|---|---|---|---|---|
| `+0x00` | `RB_Pn_CTRL` | 32 | `[0]` port_en, `[1]` coh_participant, `[2]` posted_wr, `[7:4]` in_credits, `[11:8]` out_credits | port-dependent |
| `+0x04` | `RB_Pn_BASE` | 32 | decode window base `PA[31:20]` for this port | port-dependent |
| `+0x08` | `RB_Pn_MASK` | 32 | decode window mask `PA[31:20]` | port-dependent |
| `+0x0C` | `RB_Pn_STAT` | 32 | `[15:0]` in-flight count, `[16]` blocked | `0x0` |

At reset the router comes up with P0/P2/P4 enabled (enough to fetch Gloaming from flash over the HBI/3 bridge and run core 0 against memory); Gloaming enables P1 (core 1) and P3 (GPU coherency) once the compat image and coherency domain are established.

### 4.3 Coherency-domain control

| Offset | Reg | W | Fields | Reset |
|---|---|---|---|---|
| `0x0200` | `RB_COH_CTRL` | 32 | `[0]` domain_en, `[1]` gpu_in_domain, `[2]` l2_snoop_gpu, `[3]` legacy_uma_mode, `[7:4]` snoop_filter_sz | `0x0000_0000` |
| `0x0204` | `RB_COH_MASK` | 32 | port bitmap of coherency participants | `0x00000005` |
| `0x0208` | `RB_COH_STAT` | 32 | `[3:0]` outstanding snoops, `[8]` filter_full, `[9]` gpu_dirty | `0x0` |
| `0x020C` | `RB_COH_FLUSH` | 32 | `[0]` flush_all (WO), `[1]` flush_gpu, `[2]` drain | `0x0` |

`RB_COH_CTRL[3]` (`legacy_uma_mode`) is the Gen7 back-compat lever: when a Gen4/5/6 compat image is live, Gloaming sets this bit so the RBox emulates the old unified-memory (UMA) behavior — GPU and CPU views of the low pool are kept strongly ordered as they were on the pre-RBox parts, at the cost of coherency throughput. See §6.3.

### 4.4 Per-core CSR block (`0xFF00_0000`)

Core-local control status registers, aliased identically into each core's view (each core sees its own block at the same address).

| Offset | Reg | W | Fields | Reset |
|---|---|---|---|---|
| `0x0000` | `CORE_ID` | 32 | `[0]` core_no, `[7:4]` rev, `[15:8]` gx_level (=4) | rev/core-dependent |
| `0x0010` | `AERIE_CTRL` | 32 | `[0]` scratch_en, `[1]` prefetch_dma_en, `[19:4]` alias_base `PA[31:16]` | `0x0000_1F00` |
| `0x0020` | `COMPAT_SEL` | 32 | `[1:0]` image (0=native,1=Noonlight,2=Daybreak,3=Sunrise) | `0x0000_0000` |
| `0x0030` | `TRAP_WIN_CTRL` | 32 | `[0]` trap_en, `[1]` habi1_gate, `[2]` mmio_hle, `[3]` cart_hle | `0x0000_0000` |

`AERIE_CTRL[19:4]` resets to `0x1F00`, placing the aerie alias at `0x1F00_0000` — the canon nest window (§3.1) — before any software runs. `COMPAT_SEL` selects which of the three back-compat PALcode images (§9) is active.

---

## 5. Memory Controller (MCTL) Registers (`0xFC00_0000`)

The on-die memory controller drives the 256 MB GDDR array on a 256-bit interface for ~22 GB/s. It exposes two logical channels (128-bit each) presented as one contiguous pool. Offsets relative to `0xFC00_0000`.

| Offset | Reg | W | Fields | Reset |
|---|---|---|---|---|
| `0x0000` | `MC_CONFIG` | 32 | `[0]` mc_en, `[1]` interleave_en, `[3:2]` channels, `[7:4]` bank_bits, `[11:8]` row_bits | `0x0000_0000` |
| `0x0004` | `MC_SIZE` | 32 | populated GDDR in MB (`0x0100` = 256) | `0x0000_0100` |
| `0x0008` | `MC_TIMING0` | 32 | `[3:0]` tCL, `[7:4]` tRCD, `[11:8]` tRP, `[15:12]` tRAS | SPD-loaded |
| `0x000C` | `MC_TIMING1` | 32 | `[7:0]` tREFI, `[15:8]` tRFC, `[23:16]` tWR | SPD-loaded |
| `0x0010` | `MC_INTERLEAVE` | 32 | `[3:0]` intlv_gran (cache-line/page), `[8]` ch_swap | `0x0000_0004` |
| `0x0020` | `MC_CH0_BASE` | 32 | channel 0 base `PA[31:24]` | `0x0000_0000` |
| `0x0024` | `MC_CH1_BASE` | 32 | channel 1 base `PA[31:24]` | `0x0000_0008` |
| `0x0040` | `MC_ECC_CTRL` | 32 | `[0]` ecc_en, `[1]` scrub_en, `[2]` correct_en | `0x0000_0000` |
| `0x0044` | `MC_ECC_STAT` | 32 | `[7:0]` ce_count, `[15:8]` ue_count, `[16]` ue_latched | `0x0` |
| `0x0048` | `MC_ECC_ADDR` | 64 | PA of last uncorrectable error | `0x0` |
| `0x0080` | `MC_PERF_CTRL` | 32 | `[0]` cnt_en, `[3:1]` event_sel | `0x0` |
| `0x0084` | `MC_PERF_CNT` | 64 | selected event count | `0x0` |

`MC_INTERLEAVE` defaults to cache-line-granularity two-channel interleave so that both 128-bit channels are striped for the ~22 GB/s aggregate. `MC_CH1_BASE` reset (`0x08` → `0x0800_0000` at 24-bit granularity) reflects the boot-time flat map before Gloaming enables fine interleave.

---

## 6. RBox Coherent GPU Window (`0xC000_0000`)

Canon §2.4: the on-die router exposes an "RBox coherency window" to the GPU so CPU and GPU share L2-coherent memory. This is the defining Gen7 fabric feature and the mechanism by which KF4's programmable shaders read/write buffers the CPU is actively caching.

### 6.1 Window semantics

The coherent window at `0xC000_0000`–`0xCFFF_FFFF` is a **cacheable, snooped** alias of the 256 MB GDDR pool. Accesses to this window from **either** the GPU (via RBox port P3) or the CPU cores participate in the shared-L2 coherency domain (`RB_COH_CTRL[0]` and `[1]` set). A GPU read of a line the CPU holds Modified in L2 causes the RBox to snoop and forward the dirty line; a CPU read of a line the GPU has produced is satisfied after the GPU's write drains through P3 into the domain.

| Property | Coherent window `0xC0…` | Non-coherent aperture `0x90…` | Direct UC aperture `0xD0…` |
|---|---|---|---|
| Attribute | WB, snooped | WC, unsnooped | UC |
| Snoops L2 | yes | no | no |
| GPU participation | RBox P3, in-domain | GPU port, out-of-domain | n/a |
| Use | shared CPU/GPU buffers | streaming vertex/texture uploads | register-like GDDR pokes |
| Ordering | coherent | write-combined, fence to publish | strong |

Engine code chooses the aperture by which alias it maps a buffer through — same physical DRAM, different coherence contract. The 256 MB coherent window and the 256 MB non-coherent aperture both cover the *entire* pool; they are not disjoint partitions.

### 6.2 GPU coherency-port control (in RBox space)

These sit inside the RBox register block at `0xFE00_0300` (the P3 GPU-coherency extension), grouped here for locality.

| Offset (from `0xFE00_0000`) | Reg | W | Fields | Reset |
|---|---|---|---|---|
| `0x0300` | `GPU_COH_CTRL` | 32 | `[0]` gpu_coh_en, `[1]` snoop_gpu_wr, `[2]` gpu_wr_alloc, `[7:4]` gpu_credits | `0x0000_0000` |
| `0x0304` | `GPU_COH_WIN_BASE` | 32 | coherent window base `PA[31:24]` (=`0xC0`) | `0x0000_00C0` |
| `0x0308` | `GPU_COH_WIN_SIZE` | 32 | window size in MB (`0x0100`=256) | `0x0000_0100` |
| `0x030C` | `GPU_COH_STAT` | 32 | `[7:0]` gpu snoops in flight, `[8]` gpu wr buffer full, `[9]` domain joined | `0x0` |

### 6.3 Legacy UMA emulation

When `RB_COH_CTRL[3]` (`legacy_uma_mode`) is set for a compat title, the coherent window's semantics are tightened to reproduce the pre-router UMA memory model of Gen4/5/6 (where CPU and GPU shared main RAM with no L2-coherent GPU path). In this mode GPU writes are forced to drain and invalidate before the CPU's next read completes, giving the strong producer/consumer ordering old engines assumed. This is slower than native coherent operation but is required for bit-accurate playback of two-generations-back titles that relied on UMA write visibility. Gloaming sets this bit automatically whenever `COMPAT_SEL` (§4.4) is non-zero.

---

## 7. Router Node / Port Address Decode

Goshawk is a single-die dual-core part; the RBox nonetheless implements the EV7-heritage node/port addressing so that fabric transactions carry an explicit routing tag. On Zenith there is exactly **one node** (`RB_NODE_ID.this_node = 0`, `node_count = 2` ports of CPU) — the router is not scaled off-die — but the port decode is live and drives coherency.

### 7.1 Port decode from physical address

The RBox decodes the target port from `PA[31:20]` against each port's `RB_Pn_BASE`/`RB_Pn_MASK` (§4.2). Decode precedence is fixed (lowest port number wins on overlap, except that the coherent GPU window always resolves to the domain, not to a single port):

1. Legacy MMIO `0x1E00_0000` and cart/ROM windows → **P4** (HBI/3 bridge).
2. GDDR system/high/UC apertures (`0x00…`, `0x80…`, `0xD0…`) → **P2** (MCTL).
3. Coherent window `0xC0…` → coherency domain (snoop P0/P1/P3, home P2).
4. Non-coherent GPU aperture `0x90…` → **P3** (GPU) for GPU-local; CPU stores stream through P2 with WC.
5. Register blocks `0xFC/FD/FE/FF…` → local RBox/MCTL/bridge register targets.
6. Anything unmatched → `RB_ERR_STATUS.decode_abort`, PA latched in `RB_ERR_ADDR`, machine-check to the issuing core.

### 7.2 Router extension field (`PA[43:32]`)

For native 64-bit-addressed traffic the extension field selects:

| `PA[43:32]` | Meaning |
|---|---|
| `0x000` | low 32-bit plane (all legacy + MMIO) — the only value legacy/compat code emits |
| `0x001` | extended coherent GDDR aperture (future >4 GB physical; unpopulated on Zenith) |
| `0x800`–`0x8FF` | router-node register space (inter-core CSR; P0/P1 direct-to-peer) |
| others | reserved, decode_abort |

Because compat images always emit `PA[43:32] = 0`, no legacy access can escape the low plane; this is the structural guarantee that Gen4/5/6 addresses decode exactly as their origin-generation maps specified.

---

## 8. HBI/3 Legacy Bridge (`0xFD00_0000` regs; `0x1E00_0000`/`0xA000_0000` windows)

HBI/4 is the on-die router fabric; it does **not** leave the die. All off-die peripheral MMIO — audio (Plover-2), HPort/4, optical/HDD controllers, and the emulated legacy device registers — is reached through the **retained external HBI/3 bridge** on router port P4. This bridge is also the decode path for trapped Gen4/5 addresses, since those consoles' MMIO lived at `0x1E00_0000` (canon) and their bus was HBI, whose transaction semantics HBI/3 preserves (Canon §3 item 3).

### 8.1 Bridge control registers

Offsets relative to `0xFD00_0000`.

| Offset | Reg | W | Fields | Reset |
|---|---|---|---|---|
| `0x0000` | `BR_CONFIG` | 32 | `[0]` bridge_en, `[1]` split_txn_en, `[2]` legacy_be_encode, `[7:4]` hbi3_clkdiv | `0x0000_0001` |
| `0x0004` | `BR_STATUS` | 32 | `[0]` bridge_up, `[1]` split_pending, `[4]` legacy_trap_active | `0x0000_0001` |
| `0x0008` | `BR_MMIO_BASE` | 32 | legacy MMIO window base `PA[31:20]` (=`0x1E0`) | `0x0000_01E0` |
| `0x000C` | `BR_MMIO_MASK` | 32 | window mask (16 MB) | `0x0000_0FF0` |
| `0x0010` | `BR_TRAP_CTRL` | 32 | `[0]` mmio_trap_en, `[1]` cart_trap_en, `[2]` route_to_hle, `[3]` habi1_gate | `0x0000_0000` |
| `0x0014` | `BR_TRAP_ADDR` | 32 | latched legacy PA that trapped | `0x0` |
| `0x0018` | `BR_TRAP_DATA` | 32 | latched store data / return read data | `0x0` |

`BR_MMIO_BASE` reset (`0x1E0`) fixes the legacy MMIO window at `0x1E00_0000` — the canon Gen4 base — so that a trapped sprite/audio/pad register write from a compat title is captured here and routed to the HLE handler (`BR_TRAP_CTRL.route_to_hle`).

### 8.2 Live peripheral apertures behind the bridge

Native Zenith devices sit in the Gen6 legacy device space at `0xA000_0000` (16 MB), sub-decoded by the bridge:

| Sub-base (from `0xA000_0000`) | Device | Canon part |
|---|---|---|
| `0x0000_0000` | Plover-2 audio DSP control/voice regs | HMS-A96 |
| `0x0010_0000` | HPort/4 host controller (USB 2.0, 480 Mb/s) + RF dock | — |
| `0x0020_0000` | Aperture-2 optical controller (Halo-BD/DVD/Halo-MO sled) | HMS-D95 |
| `0x0030_0000` | Rookery HDD controller (40 GB) | HMS-H40 |
| `0x0040_0000` | Acorn-2 flash-card / HPort mux | — |
| `0x0050_0000` | Gloaming flash update / RTC / misc CSR | — |

### 8.3 Emulated legacy device offsets (`0x1E00_0000`)

When a compat image is live, reads/writes into the canon `0x1E00_0000` window are trapped and HLE-emulated. The sub-offsets a legacy title uses are preserved from the origin generation's own memory-map manifests (#14 Astra, #15 Corona, #16 Meridian); the bridge simply reproduces them:

| Legacy sub-offset | Origin | Emulated block |
|---|---|---|
| `0x1E00_00xx` | G4/G5 | GPU (KF1/KF2/KF3) register file → mapped onto KF4 fixed-function fallback |
| `0x1E01_00xx` | G4/G5 | audio (Sanderling/Sanderling-2) voice regs → Plover-2 compat bank |
| `0x1E02_00xx` | G4/G5 | pad / HPort framing → HPort/4 enumeration of legacy pad map |

KF4 retains KF3/KF2/KF1 fixed-function fallback pipelines in silicon (Canon §2.4), so these emulated GPU register writes drive real hardware paths rather than a software rasterizer.

---

## 9. Back-Compat Decode Behavior

Gloaming hosts the full three-generation back-compat stack (Noonlight/Daybreak/Sunrise images selectable at boot, Canon §2.4). The memory map is the substrate that makes this work; the mechanism is:

1. **Image select.** At boot, `COMPAT_SEL` (§4.4) chooses the compat PALcode image for the title's generation. `TRAP_WIN_CTRL` and `BR_TRAP_CTRL` enable the trap window and MMIO/cart HLE.
2. **Address preservation.** Because the canon low windows (§3) have never moved, a Gen4/5/6 title's loads/stores to `0x0000_0000` (RAM), `0x1E00_0000` (MMIO), `0x1F00_0000` (scratch), `0x1FC0_0000` (ROM), and `0x0800_0000` (cart) all decode to a live target — MCTL for RAM, the aerie for scratch, the HBI/3 bridge + HLE for MMIO/cart/ROM.
3. **HABI-1 trap.** HABI-1 syscall gates (frozen subset of HABI-2, Canon §3 item 2) are caught by `TRAP_WIN_CTRL.habi1_gate` / `BR_CONFIG.legacy_be_encode` and re-vectored to the compat PALcode.
4. **GPU fallback.** Emulated legacy GPU register writes at `0x1E00_00xx` (§8.3) drive KF4's in-silicon KF3/KF2/KF1 fixed-function paths.
5. **UMA emulation.** `legacy_uma_mode` (§6.3) tightens the coherent window to the old shared-RAM ordering so two-back titles that assumed non-coherent UMA behavior see correct GPU write visibility.
6. **Diagnostic.** The Kingfisher boot easter egg (Down + Select + both secondary buttons) remains the canonical "is the compat PALcode live?" check; when it draws the *origin generation's* kingfisher, the trap window, HLE, and legacy decode above are confirmed functional.

### 9.1 Preserved-window summary across the line

| Window | G4 base (canon) | G5 | G6 | G7 (this doc) | Purpose |
|---|---|---|---|---|---|
| Main RAM | `0x0000_0000` | same | same | same | system memory |
| Talon cart | `0x0800_0000` | slot retained | trap path | cart HLE | Gen4 cart / save |
| MMIO | `0x1E00_0000` | same, grown | same | HBI/3 + HLE | device registers |
| Scratchpad | `0x1F00_0000` | same | same | aerie alias | tight loops |
| Boot ROM | `0x1FC0_0000` | 512 KB | 2 MB flash | 8 MB flash | boot / compat image |
| High map | — | — | above `0x8000_0000` | preserved + extended | OoO / large pool |

The single invariant behind the entire back-compat story is item-by-item literal: **legacy MMIO windows sit at their original base addresses in every memory map** (Canon §3 items 3 and 8). Zenith honors that invariant to the byte, adds the Gen6 high map above `0x8000_0000` unchanged, and layers the new Gen7 fabric plane (`0xC0…`–`0xFF…`) strictly above both — so no native router, coherency, or GDDR-aperture feature can collide with an address a Gen4, Gen5, or Gen6 title might ever emit.

---

*End of Manifest #17 — Zenith Memory Map & Router Fabric Reference. Legacy base offsets are quoted from Canon Bible Rev 1.0 and are immutable; register offsets, reset values, and the fabric-plane layout above the Gen6 high map are Zenith-specific and defined by this reference.*
