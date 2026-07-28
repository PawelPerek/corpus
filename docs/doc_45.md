# Service & Repair Manual: Zenith (Goshawk) — Diagnostics, Compat-Stack Faults & Board Swaps

**Halcyon Microsystems — Field Service Division · Manifest #45**
**Applies to:** Halcyon **Zenith** (codename Polaris), 7th generation, launch 2006. Mainboard rev A/B, HSF "Gloaming" v4.x.
**Coverage:** POST/error codes, the Kingfisher-egg compatibility self-test, Aperture-2 optical and Rookery HDD service, board-level swaps, power/thermal faults, and legacy-title (Gen4/5/6) compat fault trees.

This manual assumes a Level-2 bench with a Halcyon Field Service Interface (HFSI) dongle on the HPort/4 diagnostic header, a known-good HC-4 "Peregrine pad" (wired mode), and a reference Halo-BD test disc. Observe ESD discipline: the HMS-7364D "Goshawk" die and KF4 GPU are static-sensitive and expensive.

---

## 1. Architecture Recap for the Technician

You only need enough of the block diagram to trace a fault. The Zenith mainboard carries five service-relevant assemblies:

- **CPU:** HMS-7364D-1400 "Goshawk," dual Alpha AXP (EV7-class) cores on one die at 1.4 GHz, 64 KB I + 64 KB D L1 per core, a **shared 1.75 MB L2** (7-way), on-die memory controller, and the **on-die router (HBI/4 fabric)**. The router exposes the **RBox coherency window** that lets the CPU and KF4 share L2-coherent memory.
- **GPU:** Kingfisher-4 (KF4 / HMS-V740), 8 shader pipes, floating-point framebuffer, 256 MB GDDR on a 256-bit bus (~22 GB/s, ~6 Gpixel/s). KF4 retains KF3/KF2/KF1 fixed-function fallback pipelines in silicon for back-compat rendering.
- **Memory:** 256 MB unified GDDR reached through the Goshawk on-die controller. There is **no external northbridge**; a small **external HBI/3 bridge** is retained only to decode legacy peripheral MMIO (this is the path trapped Gen4/5 addresses take — remember it during compat faults).
- **Audio:** Plover-2 (HMS-A96), 128-voice programmable DSP, 96 kHz, 7.1, hardware AC-3 + DTS, 4 MB ARAM.
- **Storage/media:** **Aperture-2** optical drive (HMS-D95) — a **triple-pickup sled** reading proprietary Halo-BD blue-laser (25 GB, 36 MB/s), Gen6 DVD, and Gen5 Halo-MO. Internal **40 GB "Rookery" HDD** (HMS-H40) for installs, caching, and saves. Acorn-2 flash cards over HPort/4.
- **Firmware:** HSF "Gloaming" v4.x in **8 MB** network-updatable flash, hosting the HLE menu OS and the **three-image compat stack** (Noonlight/Daybreak/Sunrise PALcode images).

The single most important service concept on this platform is the **three-image compat stack.** When a legacy title boots, Gloaming loads the matching PALcode image (Gen6 → Noonlight-compat, Gen5 → Daybreak-compat, Gen4 → Sunrise-compat), and the router replays legacy MMIO through the HBI/3 bridge to the original base addresses. Most "won't boot" complaints on a Zenith that plays modern Halo-BD titles fine are compat-stack faults, not hardware — Section 8 is the fault tree for those.

---

## 2. Power-On Self-Test (POST) Sequence

At cold power-up Gloaming runs POST in a fixed order. Each stage lights the front **status LED** (blue) in a distinct blink pattern and, if the HFSI dongle is attached, emits a two-hex-digit **POST code** on the diagnostic header. If a stage fails, POST halts, the LED goes **amber** (recoverable) or **red** (fatal), and the last code emitted names the failing stage.

POST stage order:

1. **Goshawk core-0 bring-up** — PALcode entry, L1/L2 BIST.
2. **On-die router + memory controller init** — GDDR training on the 256-bit bus.
3. **RBox coherency window handshake** — CPU⇄KF4 shared-memory fence check.
4. **KF4 GPU init** — shader-pipe BIST, framebuffer clear.
5. **Plover-2 audio init** — ARAM test, microcode load.
6. **HPort/4 enumeration** — USB 2.0 root, controllers, Acorn-2 cards.
7. **Storage spin-up** — Rookery HDD identify, Aperture-2 sled home.
8. **Gloaming flash integrity** — 8 MB image checksum, compat-image table.
9. **Core-1 release** — second Goshawk core out of reset via the router.

Only after stage 9 does the HLE menu OS paint. If you never reach the menu, the halt code tells you which assembly to chase.

### 2.1 POST Code Table

| Code | Stage | LED | Meaning | First action |
|------|-------|-----|---------|--------------|
| `00` | — | off | No PALcode entry; core-0 dead or no standby rail | Check 12 V/3.3 V/1.1 V rails at TP-PWR; suspect PSU or Goshawk seating |
| `11` | 1 | red | Core-0 L1 BIST fail | Goshawk board swap (§6.1) |
| `12` | 1 | red | Shared L2 (1.75 MB) BIST fail | Goshawk board swap (§6.1) |
| `21` | 2 | amber | GDDR training failed on one or more 256-bit lanes | Reseat/verify GDDR; if rev A, check lane 4–7 solder (§7.3) |
| `22` | 2 | red | On-die memory controller no-response | Goshawk board swap (§6.1) |
| `31` | 3 | amber | RBox coherency handshake timeout | Reseat KF4; check RBox flex (§6.2); suspect coherency errata (§9) |
| `41` | 4 | red | KF4 shader-pipe BIST fail | KF4 GPU board swap (§6.2) |
| `42` | 4 | amber | KF4 framebuffer clear stalled | Check GDDR shared rail; reseat KF4 |
| `51` | 5 | amber | Plover-2 ARAM (4 MB) fault | Audio module swap (§6.3) |
| `52` | 5 | amber | Plover-2 microcode load fail | Reflash Gloaming (§5.2); if persistent, audio module swap |
| `61` | 6 | amber | HPort/4 root hub no-enumerate | Check USB 2.0 PHY; test with wired HC-4 |
| `62` | 6 | amber | No controller found | Wired pad on port 1; suspect RF dock (§6.4) |
| `71` | 7 | amber | Rookery HDD identify timeout | HDD service (§4) |
| `72` | 7 | amber | Aperture-2 sled home fail | Optical service (§3) |
| `81` | 8 | red | Gloaming flash checksum fail | Reflash (§5.2); if fail, mainboard flash swap |
| `82` | 8 | amber | Compat-image table corrupt (one of 3 images bad) | Reflash compat images (§5.2); see §8 |
| `91` | 9 | amber | Core-1 failed to leave reset | Runs single-core degraded; schedule Goshawk swap (§6.1) |
| `A0` | — | green | POST pass, entering menu OS | Normal |

**Note on `91`:** Zenith is the only multi-core part in the line. A `91` does not brick the box — Gloaming will run the menu and most titles on core-0 alone, but performance is degraded and dual-core titles may hitch. Treat as a scheduled, not emergency, Goshawk swap.

---

## 3. Aperture-2 Optical Drive Service (HMS-D95)

The Aperture-2 is a **triple-pickup sled**: a blue-laser head for Halo-BD (25 GB), and legacy heads for Gen6 DVD (4.7 GB) and Gen5 Halo-MO (540 MB). Most optical RMAs are one of three failures: blue-laser weak, sled won't seek, or a legacy pickup dead (reads modern discs, fails old ones).

### 3.1 Symptom → cause flow

```
Disc inserted, spins, not recognized
        │
        ├─ Halo-BD (blue) fails, DVD + Halo-MO OK
        │        └─> Blue-laser pickup weak/dead. Measure laser
        │            current at TP-LAS-B. If low, replace sled.
        │
        ├─ Halo-BD OK, DVD fails
        │        └─> DVD pickup dead. Legacy Gen6 titles unreadable.
        │            Sled swap (§3.3). Verify with reference DVD.
        │
        ├─ Halo-BD OK, Halo-MO fails (Gen5 discs)
        │        └─> MO pickup dead OR MO focus servo. This is the
        │            most common legacy-media fault (carries the
        │            Gen5 Halo-MO sled-wear lineage — see §8.2).
        │            Sled swap (§3.3).
        │
        └─ Nothing spins, sled won't home (POST 72)
                 └─> Spindle motor or sled stepper. §3.2.
```

### 3.2 Sled home failure (POST `72`)

1. Power down, remove top cover (§6.0).
2. Manually verify the sled slides freely on its rails; a bound sled is usually hardened grease. Re-lube rails with the approved low-outgas grease only.
3. Check the sled stepper connector **J-SLED** (8-pin) at the drive logic board. Reseat.
4. Home the sled manually to the inner stop; power on and watch for the seek chirp. No chirp → stepper or drive-logic fault → drive assembly swap.

### 3.3 Sled/pickup replacement

The three pickups are a single serviceable sled assembly; individual heads are not field-replaceable. Replace the whole sled (Aperture-2 service part). After replacement you **must** run the optical alignment routine from the HFSI service menu, which focus-calibrates all three heads in turn (Halo-BD, then DVD, then Halo-MO) and writes per-head offsets to the drive EEPROM. Skipping this leaves legacy discs unreadable even with good hardware. Verify with one reference disc per format.

---

## 4. Rookery HDD Service (HMS-H40, 40 GB)

The Rookery HDD holds installs, the disc cache, and save data. It is a standard 2.5" mechanism behind a Halcyon bracket and a keyed SATA-derived interface on the mainboard (**J-HDD**). Failure modes: mechanical death (POST `71`), save-data corruption, and cache thrash presenting as slow loads.

### 4.1 POST `71` — HDD identify timeout

```
POST 71
   │
   ├─ Drive audibly spins?
   │      ├─ No  -> No 5 V/12 V at J-HDD, or dead drive.
   │      │        Check TP-PWR HDD rail. If rail good, swap drive.
   │      └─ Yes -> Spins but no identify.
   │                 ├─ Reseat J-HDD data connector.
   │                 ├─ Test drive on bench SATA jig.
   │                 │     ├─ Enumerates -> mainboard J-HDD PHY fault.
   │                 │     └─ Dead        -> replace Rookery drive.
```

### 4.2 Save-data / install recovery

Before any HDD swap, if the drive still identifies, back up user partitions from the HFSI service menu ("Rookery Backup"). Saves and Acorn-2 card images can be restored to a replacement drive. **Installs** are re-installable from original media and are not backed up.

After fitting a replacement Rookery, run **"Rookery Format & Provision"** from the service menu. This lays the Halcyon partition table (menu-OS cache, install area, save area) and marks the drive to Gloaming. An unprovisioned drive passes POST `71` but the menu OS reports "No storage."

**Mid-life note:** the planned Zenith Slim revision ships a 120 GB Rookery. A 120 GB drive fitted to an original board provisions correctly but the extra capacity is only exposed by Gloaming v4.3+; on earlier firmware it clamps to 40 GB. Reflash before provisioning a 120 GB unit.

---

## 5. Firmware (Gloaming v4.x) Service

### 5.1 What lives in the 8 MB flash

Gloaming holds the HLE menu OS, the network-update client, and the **three compat PALcode images** (Noonlight-compat for Gen6, Daybreak-compat for Gen5, Sunrise-compat for Gen4). A corrupt compat image (POST `82`) breaks *only* the affected legacy generation — the box still boots modern titles. This is a frequent misdiagnosis: "Gen5 games broke but everything else is fine" is usually a bad Daybreak-compat image, not the optical drive.

### 5.2 Reflash procedure

1. Attach HFSI dongle; enter service menu with **Down + Select + both secondary buttons held while selecting "Service"** (note: same physical combo as the Kingfisher egg — the service menu reuses it deliberately).
2. Choose **"Gloaming Recovery Flash."** Source is either the network updater or a Halo-BD recovery disc.
3. The flasher rewrites the menu OS and all three compat images, then re-checksums (clears POST `81`/`82`).
4. Power-cycle. Confirm `A0` and verify each compat generation with the Kingfisher-egg test (§8.1).

Never interrupt a flash; a half-written 8 MB image bricks to POST `81` and requires a mainboard flash-chip swap.

---

## 6. Board-Level Disassembly & Swaps

### 6.0 Access

Remove the six T10 case screws (two under the warranty foil — record tamper state for RMA). Lift the top cover. The optical drive and HDD cage lift out as a unit on the **J-DRIVE** ribbon and **J-HDD** connector. Beneath is the mainboard with the Goshawk/KF4 heat-spreader assembly.

### 6.1 Goshawk CPU (HMS-7364D-1400) swap

Indicated by POST `11`, `12`, `22`, or a chronic `91`. The Goshawk is a large 0.13 µm die (~397 mm², ~152 M logic transistors) under a soldered heat spreader.

1. Remove the spreader clamp (four spring screws, diagonal sequence).
2. The Goshawk is on a socketed daughter interposer on rev A boards, and **direct-BGA on rev B** (rev B is not field-reworkable — rev B `11/12/22` is a whole-mainboard RMA).
3. On rev A: release the interposer cam, lift straight up. Do not rock — the RBox and router pins are dense.
4. Fit the replacement, re-cam, renew thermal interface material, re-clamp the spreader.
5. Power on; confirm POST clears past stage 2 and reaches `A0`. Run the RBox coherency self-test (§9) — a fresh Goshawk must pass core-0/core-1 coherency before release.

### 6.2 KF4 GPU (HMS-V740) swap

Indicated by POST `41`, `42`, or RBox handshake faults (`31`) that survive a Goshawk swap. The KF4 sits under the same spreader assembly, sharing the GDDR rail.

1. Remove spreader (as §6.1).
2. KF4 is BGA on all revs; use the reflow jig. This is a Level-3 operation — Level-2 benches replace the mainboard.
3. After swap, run the **KF4 fallback-pipeline test** from the service menu, which exercises the KF3, KF2, and KF1 fixed-function fallbacks in turn. A KF4 that renders modern shaders but fails a fallback stage will break the corresponding legacy generation's graphics even when its PALcode image is fine (see §8).

### 6.3 Plover-2 audio module (HMS-A96) swap

POST `51`/`52` after a clean reflash. Plover-2 is a discrete module on **J-AUD**. Reseat first; if ARAM BIST still fails, swap the module. After swap, verify AC-3 and DTS decode and confirm the Plover and Sanderling-2 **compat microcode banks** load (legacy audio depends on them — a Gen5 title uses the Sanderling-2 bank, a Gen6 title uses the Plover bank).

### 6.4 HPort/4 / RF dock swap

POST `62` or wireless pads that won't pair while wired pads work. The RF dock is a daughtercard on **J-RF**. Reseat, retry pairing; if wired HC-4 on port 1 works but wireless never associates, swap the dock. Note HPort/4 (USB 2.0, 480 Mb/s) still enumerates HPort/3 devices — a Gen6 Harrier pad on an adapter is a valid diagnostic controller if no HC-4 is available.

---

## 7. Power & Thermal Faults

### 7.1 Rails and test points

| Rail | Nominal | Test point | Feeds |
|------|---------|-----------|-------|
| 12 V | 12.0 V | TP-PWR-12 | HDD/optical motors, fan |
| 3.3 V | 3.3 V | TP-PWR-33 | I/O, HPort/4, flash |
| 1.1 V | 1.1 V | TP-PWR-CORE | Goshawk core |
| 1.8 V | 1.8 V | TP-PWR-GDDR | 256-bit GDDR, KF4 |
| 5 V SB | 5.0 V | TP-PWR-SB | Standby, RF dock |

### 7.2 Dead box (POST `00`, LED off)

```
No LED, no POST
   │
   ├─ 5 V SB present at TP-PWR-SB?
   │      ├─ No  -> PSU dead or standby fuse. Swap/repair PSU.
   │      └─ Yes -> Standby alive, main rails not sequencing.
   │                 ├─ Check core 1.1 V and GDDR 1.8 V at power-on.
   │                 │     ├─ Missing 1.1 V -> Goshawk seating (§6.1)
   │                 │     │                     or core VRM fault.
   │                 │     └─ Missing 1.8 V -> GDDR VRM fault.
   │                 └─ All rails good, still 00 -> Goshawk no PALcode
   │                                                entry -> §6.1.
```

### 7.3 Thermal shutdown / intermittent hangs

The Goshawk (1.4 GHz, ~152 M logic transistors) and KF4 share a heat-spreader and a single blower. Overheat symptoms: menu OS runs, but titles hang after minutes, or the box hard-cuts to standby.

1. Confirm the blower spins at full RPM under load; a clogged intake is the most common cause.
2. Check spreader clamp tension — a warped clamp (common after a rushed §6.1) starves core-1 of contact and produces heat-correlated `91`-adjacent hangs.
3. Renew TIM if the spreader has been off.
4. **Rev A GDDR-lane note:** early rev A boards had marginal solder on GDDR lanes 4–7. Under thermal cycling this presents as intermittent POST `21` or GDDR ECC storms in the menu OS. Reflow or mainboard swap.

---

## 8. Legacy-Title (Gen4/5/6) Compat Fault Trees

This is the heart of Zenith field service. The box plays three prior generations, and each has its own failure surface layered on the same hardware. **Rule:** if modern Halo-BD titles run clean, the CPU/GPU/memory core is healthy — a legacy-only failure is in the compat stack (PALcode image, sled pickup, or fixed-function fallback), not the core silicon.

### 8.1 The Kingfisher-egg compatibility self-test

The canonical "is the compat PALcode live?" diagnostic. On all four consoles, holding **Down + Select + both secondary/shoulder buttons at cold boot** draws the kingfisher and scrolls the seven founders' initials. The compat layers **preserve the combo**, so booting a legacy title on a Zenith and triggering the egg yields **that generation's** kingfisher.

Procedure:
1. Boot the failing legacy title far enough that the compat image should be loaded (or use the era-matched test cart/disc).
2. Trigger the egg.
3. Read the result:

| Egg result | Interpretation |
|------------|----------------|
| Correct **era-specific** kingfisher draws (Gen4 sprite egg for a Talon cart, etc.) | Compat PALcode image is live and correct. Fault is downstream (media/fallback). |
| **Modern Gloaming** kingfisher draws instead of the legacy one | Compat image did **not** load — wrong or corrupt PALcode image (POST `82`). Reflash compat images (§5.2). |
| **No egg / hang** on the combo | Compat stack failed to arm; the router isn't replaying legacy MMIO. Suspect HBI/3 bridge decode or a bad compat-image table. |

The egg is the fastest triage in the whole manual: it separates "compat software didn't load" from "hardware can't render/read the legacy content."

### 8.2 "Gen5 title won't boot" (Corona / Rigel — Halo-MO)

This is the single most common compat complaint. Gen5 = Corona: Halo-MO disc (540 MB, 1.4 MB/s, ~200 ms seek, original drive HMS-D54), Sparrow CPU, GX2 SIMD, HABI-1, Daybreak firmware, and the retained **Talon-2** cart concept.

```
Gen5 (Halo-MO) title won't boot on Zenith
   │
   ├─ Does the Halo-MO disc even mount? (menu shows disc?)
   │      ├─ No  -> Aperture-2 MO pickup dead. The triple-pickup
   │      │        sled's MO head is the highest-wear pickup and
   │      │        inherits the Gen5 Halo-MO sled-wear failure
   │      │        history. Sled swap + alignment (§3.3), verify
   │      │        with reference Halo-MO disc.
   │      └─ Yes -> Disc mounts, still won't boot. Continue.
   │
   ├─ Kingfisher-egg test (§8.1)
   │      ├─ Modern egg -> Daybreak-compat PALcode not loaded.
   │      │                Reflash compat images (§5.2). This is
   │      │                "Sunrise-in-a-box" one gen up: Zenith's
   │      │                Daybreak image is what emulates the Gen5
   │      │                HABI-1 world and old MMIO windows.
   │      └─ Gen5 egg   -> Compat live. Continue.
   │
   ├─ Boots to a black screen / no video
   │      -> KF4's KF2-derived fallback pipeline is faulted.
   │         Gen5 rendering uses KF4 in KF2 fixed-function mode
   │         (textured triangles, Z-buffer, fog). Run the KF4
   │         fallback-pipeline test (§6.2); if the KF2 stage fails,
   │         KF4 swap.
   │
   └─ Boots but no audio
         -> Plover-2 Sanderling-2 compat microcode bank not loaded.
            Gen5 audio (24-voice, 44.1 kHz, 512 KB ARAM era) runs on
            the Sanderling-2 bank inside Plover-2. Reflash / reseat
            audio (§6.3).
```

### 8.3 "Gen4 title won't boot" (Astra / Vega — Talon cart)

Gen4 = Astra: **Talon mask-ROM cartridge** (1–4 MB, memory-mapped at `0x0800_0000`, 8 MB/s, execute-in-place), Larke CPU @66 MHz, 2 MB DRAM, GX integer MAC, HABI-1, Sunrise firmware, HC-1 "Merlin pad." Note the original Astra memory map: RAM at `0x0000_0000`, nest-RAM alias at `0x1F00_0000`, boot ROM at `0x1FC0_0000`, MMIO at `0x1E00_0000`. Those legacy windows must decode through the HBI/3 bridge for a Talon title to run.

```
Gen4 (Talon cart) title won't boot on Zenith
   │
   ├─ Is a cart adapter present and seated?
   │      -> Zenith has no native cart slot; Gen4 titles run from
   │         the Talon-on-USB adapter or from disc images. Verify
   │         the adapter enumerates on HPort/4.
   │
   ├─ Kingfisher-egg test (§8.1)
   │      ├─ Modern egg -> Sunrise-compat PALcode not loaded.
   │      │                Reflash (§5.2). The Sunrise image emulates
   │      │                the Larke PALcode + the 0x0800_0000 cart
   │      │                window + 0x1E00_0000 MMIO decode.
   │      └─ Gen4 egg   -> Compat live (Gen4 sprite kingfisher).
   │
   ├─ Boots to garbage tiles / wrong colors
   │      -> KF4's KF1 sprite/blit fallback faulted (128 sprites/line,
   │         4096-color palette era). Fallback-pipeline test (§6.2),
   │         KF1 stage.
   │
   └─ Hangs immediately after egg
         -> Legacy MMIO not decoding. The router isn't replaying the
            0x1E00_0000 / 0x1F00_0000 windows through the HBI/3
            bridge. Suspect bridge fault or a corrupt compat-image
            table (POST 82). Reflash; if persists, mainboard.
```

### 8.4 "Gen6 title won't boot" (Meridian / Antares — DVD)

Gen6 = Meridian: **DVD-ROM** (Aperture drive HMS-D47, 4.7 GB, 11 MB/s/8×, region-coded), Osprey OoO CPU @600 MHz, 32 MB DDR, GX3 128-bit SIMD, the **back-compat trap window** mechanism, Plover audio, Noonlight firmware, high memory above `0x8000_0000` with legacy low windows preserved.

```
Gen6 (DVD) title won't boot on Zenith
   │
   ├─ DVD mounts?
   │      ├─ No  -> Aperture-2 DVD pickup dead. Sled swap (§3.3),
   │      │        verify with reference DVD. Check region: Gen6
   │      │        DVD is region-coded; a region mismatch reports
   │      │        "cannot play," not a hardware fault.
   │      └─ Yes -> continue.
   │
   ├─ Kingfisher-egg test (§8.1)
   │      ├─ Modern egg -> Noonlight-compat PALcode not loaded.
   │      │                Reflash (§5.2). Noonlight-compat is the
   │      │                nearest-generation image and reproduces
   │      │                Osprey's own back-compat trap window +
   │      │                the >0x8000_0000 memory map.
   │      └─ Gen6 egg   -> Compat live. Continue.
   │
   ├─ Boots, then hitches / stutters badly
   │      -> Gen6 titles expect Osprey OoO timing. If POST logged a
   │         91 (core-1 down) the single-core degrade can starve a
   │         Gen6 title. Clear the 91 root cause (§6.1).
   │
   └─ Boots but graphics corrupt
         -> KF4's KF3 fallback (HW T&L "Talon-TL", multitexture,
            cube maps) faulted. Fallback-pipeline test (§6.2), KF3
            stage.
```

### 8.5 Cross-generation quick-reference

| Symptom | Egg says | Likely fix |
|---------|----------|-----------|
| Any legacy gen won't load, modern OK | Modern egg | Reflash that gen's compat PALcode image (§5.2) |
| Legacy disc/cart won't mount | (can't reach egg) | Aperture-2 sled pickup for that format (§3.3) or adapter |
| Legacy boots, no/garbled video | Correct legacy egg | KF4 fixed-function fallback for that gen (§6.2) |
| Legacy boots, no audio | Correct legacy egg | Plover-2 compat microcode bank (§6.3) |
| Legacy hangs right after egg | Correct legacy egg | HBI/3 bridge / legacy MMIO decode; reflash then mainboard |

---

## 9. Dual-Core & RBox Coherency Faults

Zenith is the line's only multi-core part, and its unique failure class is **coherency**, not raw compute. Symptoms: modern dual-core titles corrupt or crash while single-threaded legacy titles run fine; sporadic RBox handshake POST `31`; menu OS stable but games desync.

Run the **RBox coherency self-test** from the service menu. It exercises the CPU⇄KF4 L2-coherent shared window and cross-core (core-0/core-1) coherency through the on-die router:

- **Fails core-0/core-1 only** → Goshawk internal coherency errata or a marginal die; Goshawk swap (§6.1).
- **Fails CPU⇄KF4 (RBox) only** → RBox window / KF4 interface; reseat KF4, check the RBox flex, then KF4 swap (§6.2).
- **Passes but games still desync** → thermal (§7.3) — coherency margin collapses hot before it fails cold. Fix cooling first.

Because the memory controller and router are **on-die**, there is no external northbridge to swap: a hard memory-controller or router fault (POST `22`) is always a Goshawk (rev A) or whole-mainboard (rev B) replacement.

---

## 10. Final Verification Before Return

After any repair, run the full acceptance pass:

1. Cold boot to `A0`; confirm green LED and menu OS.
2. Kingfisher-egg on modern Gloaming — correct current-gen egg.
3. Reference Halo-BD title — 60 s gameplay, no artifacts, 7.1 audio present.
4. Reference DVD, Halo-MO, and Talon-cart titles — each boots, each yields its **era-correct kingfisher egg** (proves all three compat images and all three sled pickups).
5. Rookery HDD provisioned; save read/write test.
6. RBox coherency self-test pass; 10-minute thermal soak under load — no hang, no thermal cut.
7. Reseat covers; restore/record tamper foil state for RMA.

A Zenith that clears all seven — including the era-correct egg on every generation — is a good box. The three-generation compat stack is the whole reason this platform exists; verifying it is not optional.
