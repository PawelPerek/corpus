# HSF "Gloaming" Menu OS & Firmware Specification

**Document 23 · Halcyon System Firmware, Seventh Generation**
**Console: Halcyon Zenith (codename Polaris) · CPU: HMS-7364D-1400 "Goshawk" (dual-core)**
**Firmware: HSF "Gloaming" v4.x · 8 MB boot flash · network-updatable**
**Class: Boot-ROM / system-software specification · Revision 4.0 · 2006**

---

## 1. Scope and Position in the Firmware Line

Gloaming is the fourth member of the Halcyon System Firmware (HSF) line, following **Sunrise** (G4, Manifest #20), **Daybreak** (G5, Manifest #21), and **Noonlight** (G6, Manifest #22). The times-of-day codename convention is preserved intact: Gloaming is dusk, the last light before the platform's Alpha lineage gives way to whatever succeeds it.

Gloaming is the first HSF to present a persistent **High-Level-Emulation (HLE) menu OS** as the machine's default face. Where Sunrise and Daybreak were pure boot ROMs — power on, splash, hand the machine to a cartridge or disc — and where Noonlight added field-updatable flash and a rudimentary settings screen, Gloaming boots into a resident menu shell that owns the machine between titles, manages the 40 GB **Rookery** HDD (HMS-H40), drives the Halcyon Net stack, and hosts the **three-image compatibility stack** that lets Zenith run Meridian, Corona, and Astra software.

This document specifies: the PALcode and boot sequence; the 8 MB flash and DRAM layout; the HLE menu OS and its syscall surface; the three-image compat-stack loader; the network/flash update protocol and its verification; the preserved Kingfisher boot easter egg; and the HDD, optical, and save-data services.

It cross-references the sibling Zenith manuals: the **Zenith Hardware Architecture Overview** (#4) for the dual-core/RBox/on-die-router silicon context; the **HMS-7364 "Goshawk" Programmer's Reference Manual** (#8) for GX4, aerie, and PALcode privilege details; the **Zenith Memory Map & Router Fabric Reference** (#17) for the authoritative address windows this document only summarizes; the **Kingfisher-4 (KF4) Graphics Programming Guide** (#13) for menu-OS rendering; the **Zenith Developer SDK & Programming Guide** (#27) for the HDD install/cache model; the **Gen7 Backward-Compatibility Deep-Dive** (#37) for the compat internals Gloaming merely dispatches to; and the **Zenith Errata Sheet** (#35) and **Service & Repair Manual** (#45) for known-issue and diagnostic linkage.

---

## 2. Flash and Memory Layout

### 2.1 Boot flash (8 MB)

Gloaming lives in an **8 MB** serial NOR flash mapped, as on every Halcyon console since Astra, with its reset vector visible at the frozen boot-ROM window **`0x1FC0_0000`**. Preserving this base across all four generations is a load-bearing continuity: the HBI legacy MMIO decode (external HBI/3 bridge, see #17) still resolves the old window so that trapped Gen4/Gen5 reset and vector fetches land where a 1991 or 1996 title expects them.

Gloaming is 4× the size of Noonlight's 2 MB flash because it now carries three compat PALcode images plus the HLE menu OS shell, and because it is designed to hold two full firmware banks for fail-safe network update. The flash is partitioned:

| Region | Offset (from `0x1FC0_0000`) | Size | Contents |
|---|---|---|---|
| **Boot0 (mask-locked)** | `0x00_0000` | 64 KB | ROM-resident cold-start stub, flash driver, recovery loader. Write-locked in silicon; survives any update. |
| **HdrA** | `0x01_0000` | 4 KB | Bank-A firmware header + signature block |
| **PAL/OS bank A** | `0x01_1000` | ~3.9 MB | Gloaming PALcode, menu-OS kernel + shell, three compat images (Noonlight/Daybreak/Sunrise) |
| **HdrB** | `0x40_0000` | 4 KB | Bank-B firmware header + signature block |
| **PAL/OS bank B** | `0x40_1000` | ~3.9 MB | Second full copy (update target / rollback source) |
| **NVCFG** | `0x7E_0000` | 64 KB | Persistent settings, clock, region, parental lock, Halcyon Net credentials (wear-leveled) |
| **KEYS** | `0x7F_0000` | 64 KB | Root public keys, revocation list, per-console ID/serial (read-only after provisioning) |

Two full banks (A/B) implement **A/B fail-safe update**: an update is always written to the inactive bank and only made bootable after full verification, so a power loss mid-flash never bricks the console. Boot0 is mask-locked and can always recover a bank from optical disc or Halcyon Net.

### 2.2 DRAM layout at runtime

Zenith carries **256 MB unified GDDR** behind Goshawk's on-die memory controller, coherently shared with KF4 across the **RBox** window (see #4, #17). Gloaming reserves the low physical region for firmware and hands the balance to whatever it launches:

| Physical range | Owner |
|---|---|
| `0x0000_0000`–`0x1FFF_FFFF` | **Legacy low window** — preserved verbatim so compat images and trapped old-console MMIO decode correctly (RAM/nest alias/ROM/MMIO at their original Gen4/5 base offsets). |
| `0x2000_0000`–`0x23FF_FFFF` | Gloaming kernel, menu-OS shell, HLE trap handlers (64 MB, reclaimed when a native title takes the machine). |
| `0x2400_0000`–`0x2FFF_FFFF` | Menu-OS heap, HDD cache staging, Net buffers. |
| `0x3000_0000`–high | Application / game partition; RBox-coherent GPU region carved from the top per #17. |

Each Goshawk core retains a **64 KB aerie** software-managed scratchpad (the nest→aerie lineage: 2 KB Gen4 → 16 KB Gen5 → 32 KB Gen6 → 64 KB Gen7). Gloaming's boot path and its per-frame menu compositor both pin hot loops in aerie exactly as Sunrise pinned display lists in the original 2 KB nest RAM.

---

## 3. PALcode and Boot Sequence

### 3.1 PALcode role

As on all four consoles, the CPU boots into **console-specific, boot-locked PALcode** — the Alpha privileged-architecture-library image that implements traps, the syscall gate, TLB fill, and machine-check handling. Goshawk's PALcode is the largest in the line because it hosts, in addition to the native Gen7 privilege model, the **three-generation back-compat stack**: it can present, on demand, the HABI-1 trap semantics and legacy MMIO decode of Noonlight, Daybreak, or Sunrise. The Alpha ISA spine is identical across gens (see the **Alpha AXP Console Subset & GX SIMD Extension Reference**, #9); only the microarchitecture and the additive GX opcodes differ, so a single PALcode base can wear three older faces.

Native PALcode entry points preserved from earlier gens (numbers frozen since Sunrise where they existed; new ones additive):

| PAL entry | Vector | Function |
|---|---|---|
| `PAL_HALT` | `0x00` | Stop core, enter router-idle |
| `PAL_RESET` | `0x01` | Cold/warm reset dispatch |
| `PAL_IMB` | `0x86` | I-stream memory barrier (frozen from Alpha std) |
| `PAL_CALLSYS` | `0x83` | HABI syscall gate (HABI-1 subset honored) |
| `PAL_RETSYS` | `0x3D` | Return from syscall |
| `PAL_SWPCTX` | `0x30` | Context/ASN swap (per-core) |
| `PAL_RBOX_MAP` | `0x51` | Map/unmap RBox coherent GPU window (Gen7 new) |
| `PAL_COMPAT_SEL` | `0x54` | Select compat image {native, Noonlight, Daybreak, Sunrise} (Gen7 new) |
| `PAL_AERIE` | `0x58` | Aerie scratchpad pin/DMA control |

`PAL_CALLSYS` honors the frozen HABI-1 gate numbers as a strict subset of HABI-2 (see the **HABI-1 → HABI-2 ABI Reference & Migration Guide**, #28): a 1991 title's syscall traps into the same gate and is re-vectored by the active compat image.

### 3.2 Cold-start stages

1. **S0 — Boot0 stub (mask ROM).** On power-on both Goshawk cores reset; **core 0** runs, core 1 is parked at `PAL_HALT` until the kernel wakes it. Boot0 configures the on-die memory controller to a conservative GDDR profile, sizes DRAM, brings up the on-die router (HBI/4 fabric) and the external HBI/3 legacy bridge, and reads HdrA/HdrB.

2. **S1 — Bank select + verify.** Boot0 picks the active bank by header generation counter, verifies its signature block (Section 6.3). On failure it tries the other bank; on double failure it enters **Recovery** (Section 6.5).

3. **S2 — PALcode load + lock.** The selected Gloaming PALcode is copied to the reserved low region, installed as the active PAL image, and **boot-locked** (no further PAL swap except via `PAL_COMPAT_SEL`). GX4 (FMA + 4×4 matrix transform), the tournament predictor, and per-core aerie are enabled here.

4. **S3 — Kingfisher gate.** The controller state is sampled (Section 5). If the egg combo is held, the egg path runs before the splash; otherwise a normal boot proceeds.

5. **S4 — Kernel bring-up.** The menu-OS kernel starts, wakes core 1 via the router, mounts NVCFG, spins up the Rookery HDD and the Aperture-2 optical sled, initializes Plover-2 audio and KF4, and reads region/clock/parental settings.

6. **S5 — Autoboot decision.** If a bootable native Halo-BD disc is present and "auto-launch" is set, control passes directly to the title. If a legacy disc (DVD / Halo-MO) or the machine is set to always show the shell, the **HLE menu OS** is presented.

The whole sequence targets **< 3.5 s** to shell on a warm HDD, a figure the **Service & Repair Manual** (#45) uses as a POST-timing reference.

---

## 4. The HLE Menu OS

### 4.1 Model

The Gloaming menu OS is a small preemptive multitasking supervisor plus a KF4-composited shell. "HLE" refers to its dual duty: it is both the native shell *and* the host for high-level emulation of older consoles' system software — when a compat image is active, the same kernel that draws the menu also services the trapped HABI-1 syscalls and emulated MMIO of Sunrise/Daybreak/Noonlight (Section 4.4, and #37).

It runs primarily on **core 0**; the shell compositor and audio mixer are pinned there, while **core 1** is available for background work (HDD indexing, Net transfers, disc verification) via the on-die router, using the RBox coherency window so both cores and KF4 see a consistent view of menu assets. The shell renders through KF4's programmable pipeline (see #13) with the fixed-function fallbacks idle.

### 4.2 Shell surfaces

- **Home** — a horizontal ribbon of channels: *Play* (last disc / installed titles), *Rookery* (HDD manager), *Halcyon Net*, *Saves*, *Settings*, *Compatibility*.
- **Rookery manager** — install, delete, and cache-pin titles; view HDD usage of the 40 GB drive.
- **Halcyon Net** — successor to the Meridian-era online service (launched 2003); friends, messages, title updates, storefront hooks.
- **Compatibility** — surfaces the three compat images and the Kingfisher diagnostic (Section 5.3).
- **Settings** — region, clock, video/audio (7.1, AC-3/DTS via Plover-2), parental lock, network, and **System Update**.

### 4.3 Menu-OS syscall surface (HABI-2)

The menu OS exposes services to itself and to launched applications through the HABI-2 syscall gate (`PAL_CALLSYS`). HABI-2 is a superset of the frozen HABI-1 gates, so these numbers occupy the extended range above the HABI-1 subset:

| Gate | Name | Service |
|---|---|---|
| `0x140` | `sys_hdd_open` | Open a Rookery file/partition handle |
| `0x141` | `sys_hdd_rw` | Sector/stream read-write with cache hint |
| `0x148` | `sys_opt_read` | Optical read (dispatches by media type) |
| `0x150` | `sys_save_get` | Read save-data record (HDD or Acorn-2) |
| `0x151` | `sys_save_put` | Write save-data record (journaled) |
| `0x160` | `sys_net_socket` | Halcyon Net socket/session |
| `0x168` | `sys_update_query` | Query available firmware/title update |
| `0x170` | `sys_compat_launch` | Hand machine to a compat image + title |
| `0x178` | `sys_gx4_ctx` | GX4/aerie context helper |
| `0x180` | `sys_rbox_share` | Request an RBox-coherent buffer |

`sys_compat_launch` is the pivot from menu OS to legacy title (Section 4.4). All gates validate the caller's HABI-2 privilege and struct layouts; struct layouts inherited from HABI-1 are frozen (see #28).

### 4.4 HLE of older system software

When the user (or autoboot) selects legacy media, the menu OS:

1. Persists shell state and quiesces core 1.
2. Issues `PAL_COMPAT_SEL` to activate the requested image (Noonlight / Daybreak / Sunrise). This installs that generation's **back-compat trap window** — the HABI-1 syscall re-vector and legacy MMIO HLE first introduced on Meridian (Gen6, see #22 and #37).
3. Rebuilds the legacy low memory map so the emulated console's RAM/ROM/MMIO windows sit at their **original base offsets** (the reason those windows are preserved verbatim in #17).
4. Configures KF4 to expose the matching fixed-function fallback (KF3/KF2/KF1 paths) and Plover-2 to load the matching audio compat bank (Plover or Sanderling-2 voice tables).
5. Calls `sys_compat_launch`, transferring control to the legacy title. From the title's perspective it is running on Meridian, Corona, or Astra.

Gloaming does not itself implement the emulation internals — those are the province of the **Gen7 Backward-Compatibility Deep-Dive** (#37); Gloaming is the loader, selector, and resource-arbiter around them.

---

## 5. The Kingfisher Boot Easter Egg

### 5.1 Trigger and lineage

The Kingfisher egg is preserved identically from all three prior consoles. Holding **Down + Select + both secondary/shoulder buttons** at cold boot draws the common kingfisher (*Alcedo atthis* — the literal "halcyon" bird, and the company logo etched on every die) and scrolls the initials of the **seven founding ex-DEC engineers**, among them architecture lead **E.V.** (Elaine Vosburgh) and firmware/systems lead **R.T.C.** ("Cass" Castellano).

On the wireless **HC-4 "Peregrine pad"** the combo maps to Down + Select + both pressure-face secondaries; the RF dock is polled during S3 with the same debounce window the wired path uses.

### 5.2 Native draw path

Gloaming renders the egg through KF4 as a small shader-lit scene rather than the sprite blit older consoles used, but the *timing and combo are byte-for-byte preserved* so that muscle memory from a 1991 Astra still works on a 2006 Zenith. The founders' initials scroll in the historical order.

### 5.3 Preserved-combo diagnostic

Critically, the egg is preserved **through the compat stack**: booting a Gen4 Talon-era title (via the Sunrise image) or a Gen5/Gen6 disc and holding the combo yields *that generation's* kingfisher, drawn by the emulated system software, not the Gloaming one. This is deliberate: the **Service & Repair Manual** (#45) and the **Gen7 Back-Compat Deep-Dive** (#37) both use "does the correct-generation kingfisher appear?" as the canonical field test for *is the compat PALcode actually live?*. The Compatibility channel (Section 4.2) exposes a one-touch launcher for each generation's egg for exactly this diagnostic.

---

## 6. Network / Flash Update Protocol

### 6.1 Overview

Noonlight (Gen6) introduced field-updatable flash over disc and the nascent Halcyon Net (#22). Gloaming extends this to **network-updatable** firmware over Halcyon Net, with disc and USB/Acorn-2 as offline fallbacks, and adds A/B fail-safe banking (Section 2.1). Three transport sources feed one verification-and-commit pipeline:

- **Net** — Halcyon Net update service over HPort/4 (USB 2.0 wired / RF wireless dock).
- **Optical** — a signed update image on a Halo-BD/DVD disc.
- **Acorn-2** — a signed image on a USB flash card.

### 6.2 Update package and packet format

A firmware update package (`.hsfu`) contains a manifest, one or more region blobs (PAL/OS, and optionally NVCFG-schema or KEYS revocation deltas), and a signature block. Over the network it is delivered as a sequence of **HSFU frames**:

```
HSFU frame
  magic      u32   'HSFU' (0x48534655)
  ver        u16   protocol version (0x0400 for Gloaming)
  type       u16   {MANIFEST=1, BLOB=2, SIG=3, ACK=4, NAK=5, DONE=6}
  seq        u32   monotonically increasing frame index
  total      u32   total frames in this package
  region_id  u16   target region {PALOS=1, NVCFG_SCHEMA=2, KEYS_DELTA=3}
  length     u16   payload byte count (<= 1024)
  offset     u32   byte offset within region
  crc32      u32   CRC-32 over payload (transport integrity)
  payload    [length]
```

The manifest frame (type 1) carries: source console-model gate (must equal Zenith / HMS-7364), *from-version* and *to-version*, total package size, per-region SHA-256 digests, and a monotonic **generation counter** that must exceed the counter of *both* installed banks (anti-rollback; see 6.4). The signature frame (type 3) carries an RSA-2048 signature over the manifest digest, verified against a root public key in the **KEYS** region.

### 6.3 Verification pipeline

Updates are verified in three layers before any bank is made bootable:

1. **Transport** — each frame's `crc32` is checked; a bad frame is `NAK`'d by `seq` and retransmitted. Ordering by `seq`/`total` allows resume after disconnect.
2. **Content** — after all frames for a region arrive, its SHA-256 is recomputed and compared to the manifest digest.
3. **Authenticity** — the manifest's RSA-2048 signature is verified against the KEYS root key; the signing key must not appear in the KEYS revocation list.

Only if all three pass is the image written to the **inactive** bank (never the running bank). After write-back the inactive bank's own HdrX signature block is re-verified in place (guarding against flash write faults) before its generation counter is stamped and it is marked bootable. The active bank is untouched until the new bank verifies in place, so a mid-write power loss leaves the machine bootable on the old bank.

### 6.4 Anti-rollback and revocation

The manifest generation counter must strictly exceed both banks' counters; this prevents an attacker from re-flashing an older, vulnerable Gloaming. KEYS may ship a **revocation delta** (region_id 3) that invalidates a compromised signing key across all future updates. NVCFG-schema deltas (region_id 2) migrate persistent settings forward without wiping user data.

### 6.5 Recovery mode

If both banks fail verification at S1, Boot0 (mask-locked, unflashable) enters **Recovery**: it displays a minimal glyph screen (no KF4 shaders — Recovery uses the KF1-fallback blit so it works even with a degraded GPU state), and accepts a signed `.hsfu` from optical disc or Acorn-2 USB, or, if the network stack can be minimally brought up, from Halcyon Net. Recovery can rebuild either bank from a full package. Recovery POST glyphs are enumerated in the **Service & Repair Manual** (#45).

---

## 7. HDD, Optical, and Save-Data Services

### 7.1 Rookery HDD service (40 GB, HMS-H40)

The internal **Rookery** hard drive is the first mass-storage device in the line and is managed entirely by the menu OS. It is partitioned into:

- **SYS** — menu-OS assets, compat scratch, and the second (working) copy of NVCFG for redundancy.
- **CACHE** — optical read-ahead cache; the Zenith SDK (#27) documents how titles hint hot streams here to hide Halo-BD seek latency.
- **INSTALL** — full or partial title installs for faster load than optical.
- **SAVE** — journaled save-data store (Section 7.3).

HDD access goes through `sys_hdd_open` / `sys_hdd_rw`. Reads and writes carry a cache hint {stream, random, pin}. The service runs its indexer on **core 1** in the background so shell responsiveness on core 0 is unaffected. The planned mid-life "Slim + 120 GB Rookery" revision (canon timeline, 2007) uses the same service and partition scheme with a larger CACHE/INSTALL allocation.

### 7.2 Optical service (Aperture-2, HMS-D95)

The **Aperture-2** drive reads three formats off one **triple-pickup sled**:

| Media | Capacity | Rate | Path |
|---|---|---|---|
| **Halo-BD** (blue-laser, native G7) | 25 GB | 36 MB/s | Native loader |
| **DVD-ROM** (G6 Aperture discs) | 4.7 GB | 11 MB/s (8×) | Noonlight compat image |
| **Halo-MO** (G5 magneto-optical) | 540 MB | 1.4 MB/s | Daybreak compat image |

`sys_opt_read` inspects the disc, identifies the format, and either invokes the native loader (Halo-BD) or triggers the compat path (Section 4.4) for DVD/Halo-MO. Region coding is honored per the DVD lineage and enforced against NVCFG region; region/firmware errata are tracked in #35. Gen4 **Talon** cartridge titles have no optical form — they run via the Sunrise compat image when a Talon cart is presented through the retained legacy cart path documented in #37.

### 7.3 Save-data service

Save data lives on the **Rookery SAVE** partition and/or removable **Acorn-2** flash cards (over USB/HPort/4), reached via `sys_save_get` / `sys_save_put`. Writes are **journaled**: a save is written to a shadow record, checksummed, and only then does the directory pointer swing to it, so a power loss during save never corrupts the prior good copy. Save records carry a title ID, a region tag, and a generation stamp; copy/move between HDD and Acorn-2 is a shell operation in the *Saves* channel.

Legacy saves are handled transparently: a Gen5/Gen6 title running under a compat image writes through the emulated Acorn / Talon-2 SRAM interface, which the save service back-ends onto a container file in the Rookery SAVE partition, preserving the illusion of period-correct save hardware. This mirrors how each earlier console retained the prior generation's save path (Corona kept a Talon-2 cart slot; Meridian added the Acorn flash card) — Gloaming folds all of them into one journaled store.

---

## 8. Preserved Conventions and Cross-Generation Notes

Gloaming is, by design, the terminus of four firmware generations that share one spine. The continuities it honors:

- **Frozen boot window.** The reset vector at `0x1FC0_0000` is unchanged since Sunrise; the legacy low map (`0x0000_0000`–`0x1FFF_FFFF`) is preserved verbatim so trapped Gen4/5/6 accesses decode correctly through the external HBI/3 bridge.
- **HABI carry-forward.** HABI-1 syscall gates are a strict, frozen subset of the HABI-2 gates the menu OS uses; every legacy trap is re-vectored by the active compat image (#28).
- **Compat by image selection.** Where Daybreak carried one compat image (Sunrise-in-a-box) and Noonlight carried two (Daybreak + Sunrise), Gloaming carries **three** (Noonlight + Daybreak + Sunrise), selectable at boot via `PAL_COMPAT_SEL` — the culmination of the back-compat trap-window mechanism.
- **The kingfisher as invariant.** Same combo, same seven founders' initials, preserved through the compat stack as the canonical "is compat live?" diagnostic.
- **Codename discipline.** Firmware = times of day (Sunrise → Daybreak → Noonlight → **Gloaming**); the machine it serves is a star (Polaris); its silicon are birds (Goshawk CPU, Kingfisher-4 GPU, Plover-2 audio). The naming taxonomy is itself the cross-reference discipline (see the design-rationale essay, #41).

For the silicon behind these services see the **Zenith Hardware Architecture Overview** (#4) and **Goshawk PRM** (#8); for the authoritative address windows this document summarizes see the **Zenith Memory Map & Router Fabric Reference** (#17); for the emulation internals Gloaming dispatches to see the **Gen7 Backward-Compatibility Deep-Dive** (#37); and for POST codes, the Kingfisher compat test, and HDD/optical service procedures see the **Service & Repair Manual: Zenith** (#45).

*"The errata sheet is the product." Known Gloaming issues — dual-core coherency corner cases in the menu compositor, RBox hazards under compat, and compat-stack quirks — are enumerated in the Zenith Errata Sheet (#35).*

— End of Manifest #23 —
