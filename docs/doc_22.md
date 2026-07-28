# HSF "Noonlight" Field-Updatable Firmware Specification

**Manifest #:** 22
**Document class:** Boot-ROM / system-software specification
**Applies to:** Halcyon Meridian (codename Antares), 6th generation — HMS-6264 "Osprey" @ 600 MHz, KF3 (HMS-V630), Plover (HMS-A64), HBI/3
**Firmware line:** HSF "Noonlight" v3.x
**Owner:** Systems/Firmware (Castellano group)
**Status:** Released — base image v3.0 (Antares launch, 2000); current v3.4 (Halcyon Net, 2003)
**Related:** *HSF "Daybreak" Boot ROM & System Software Specification* (#21), *HSF "Sunrise" Boot ROM & System Software Specification* (#20), *HSF "Gloaming" Menu OS & Firmware Specification* (#23), *Meridian Memory Map & MMIO Register Reference* (#16), *HMS-6264 "Osprey" Programmer's Reference Manual* (#7), *Gen6 Backward-Compatibility Deep-Dive: Running Astra & Corona on Meridian* (#36), *Meridian Errata Sheet (Osprey/KF3/Noonlight)* (#34)

---

## 1. Purpose and departure from prior practice

Noonlight is the first Halcyon firmware that can be rewritten in the field. Sunrise (128 KB, *#20*) and Daybreak (512 KB, *#21*) were both mask/OTP boot ROMs: an errata fix meant a board revision and an RMA. Noonlight lives in a 2 MB rewritable NOR flash and is designed to be reprogrammed from three sources — an Aperture DVD update volume, an Acorn flash memory card, and (from v3.4) a Halcyon Net download — under a verify-then-commit protocol that is power-fail safe and cannot brick a unit whose write-protected recovery block is intact.

Everything that made Daybreak's compat story work is preserved and extended. Where Daybreak carried a single "Sunrise-in-a-box" image to run Gen4 Talon carts, Noonlight carries **two** resident compat PALcode images — Daybreak-compat (to run Gen5 Corona/Halo-MO titles) and Sunrise-compat (to run Gen4 Astra/Talon titles) — and the compat-image loader selects and installs one of them into the Osprey PAL window at title detection. Back-compat is now two generations deep; this document specifies only the loader and its flash residency, and defers the trap-window mechanics to the *Osprey PRM* (*#7*) and the *Gen6 Back-Compat Deep-Dive* (*#36*).

This spec covers four things and nothing else: the flash device and partition map; the firmware update container and its verification; the compat-image loader; and the Halcyon Net online stack that ships in flash. Runtime services above the firmware line (the Meridian shell, save-file manager, Plover boot microcode handoff) are covered in the *Meridian Developer SDK* (*#26*).

---

## 2. Flash device and physical organization

The boot flash is the **HMS-F216**, a 16 Mbit (2 MB) 3.3 V single-supply NOR part, 90 ns asynchronous read, top-boot sector geometry:

- **31 main sectors** of 64 KB, occupying `0x00_0000`–`0x1E_FFFF`.
- **8 parameter sectors** of 8 KB, occupying `0x1F_0000`–`0x1F_FFFF`.

Program granularity is one 32-bit word; typical word-program time is 12 µs, sector erase is 700 ms typical / 3.5 s maximum, and the part guarantees 100k erase cycles per sector. There is no separate VPP rail — program/erase runs off the 3.3 V VCC through the internal charge pump.

The flash is memory-mapped read-only at the legacy boot window **`0x1FC0_0000`** (the same reset-vector base Sunrise and Daybreak used, preserved so the Alpha PAL reset entry is generation-stable — see the HBI carry-forward rules in *#29*). The 2 MB device fills `0x1FC0_0000`–`0x1FDF_FFFF`. Program and erase are **not** performed through that alias; they go through the Noonlight flash controller, whose command/status registers sit in Meridian high MMIO at **`0xA300_0000`** (`NLFC_CMD`), **`0xA300_0004`** (`NLFC_ADDR`), **`0xA300_0008`** (`NLFC_DATA`), **`0xA300_000C`** (`NLFC_STAT`). Placing the controller above `0x8000_0000` keeps it out of the legacy `0x0000_0000`–`0x1FFF_FFFF` decode region that the trap window must reproduce verbatim for Gen4/Gen5 titles.

The first two 64 KB sectors — `0x00_0000`–`0x01_FFFF` — hold the immutable recovery loader ("Aubade", §7) and are hardware write-protected: the F216 `WP#` pin is strapped low against the top two sectors' block-lock, and `NLFC_CMD` erase/program opcodes targeting sector 0 or 1 return `NLFC_STAT.WPERR` and take no effect. No field update, no signed image, and no engineering command can rewrite Aubade in a shipped unit; replacing it requires the JTAG fixture in the *Meridian Mainboard Textual Schematic* (*#31*).

### 2.1 Partition map

| Offset | Size | Sectors | Contents | Field-writable |
|---|---|---|---|---|
| `0x00_0000` | 128 KB | 0–1 (64 KB) | Aubade recovery loader + minimal DVD/card reader | No (HW WP) |
| `0x02_0000` | 640 KB | 2–11 | Noonlight primary: PAL reset, kernel, HBI/3 + Osprey init, boot shell | Yes |
| `0x0C_0000` | 256 KB | 12–15 | Daybreak-compat PALcode image (Gen5) | Yes |
| `0x10_0000` | 128 KB | 16–17 | Sunrise-compat PALcode image (Gen4) | Yes |
| `0x12_0000` | 384 KB | 18–23 | Halcyon Net stack (v3.4+) | Yes |
| `0x18_0000` | 384 KB | 24–29 | KF3/Plover boot microcode, region blob, reserved/expansion | Yes |
| `0x1E_0000` | 64 KB | 30 | Firmware descriptor table (image directory, dual copy) | Yes |
| `0x1F_0000` | 64 KB | param 0–7 | Config/NVRAM store (dual A/B) + board manufacturing record | Yes (config); mfg record WP after test |

The map is intentionally sector-aligned so that any one image — primary, either compat blob, or the net stack — can be erased and reprogrammed without disturbing the others.

---

## 3. Firmware update container (.hfu)

A field update is a single container file, extension `.hfu`, consisting of a 256-byte header followed by the payload and a 128-byte trailing signature block. All multi-byte fields are big-endian (Alpha PAL boots big-endian before the shell switches the mode bit; see *#7*).

Header layout (offsets in bytes from container start):

| Off | Size | Field | Notes |
|---|---|---|---|
| 0x00 | 4 | `magic` | ASCII `HSFU` (0x48534655) |
| 0x04 | 2 | `kf_mark` | 0x4B46 ("KF" — kingfisher marker, sanity only) |
| 0x06 | 2 | `container_fmt` | container format = 0x0002 for Noonlight |
| 0x08 | 1 | `target_console` | 0x06 = Meridian/Antares (Gen6) |
| 0x09 | 3 | `target_part` | 0x6264__ = HMS-6264 family |
| 0x0C | 1 | `image_type` | 00 primary · 01 Daybreak-compat · 02 Sunrise-compat · 03 HalNet · 04 microcode/region · 05 emergency-recovery-payload |
| 0x0D | 3 | `flash_offset` | destination offset in F216 (must be sector-aligned) |
| 0x10 | 4 | `payload_len` | bytes, ≤ partition size |
| 0x14 | 4 | `fw_version` | packed major.minor.patch.build (1.1.1.1 bytes) |
| 0x18 | 4 | `build_date` | BCD YYYYMMDD |
| 0x1C | 4 | `min_rollback` | anti-rollback floor: reject if installed `fw_version` ≥ this and container `fw_version` < installed |
| 0x20 | 4 | `payload_crc32` | CRC-32 (poly 0x04C11DB7) over payload only |
| 0x24 | 20 | `payload_sha1` | SHA-1 digest over payload |
| 0x38 | 4 | `key_id` | which signing key (see §4) |
| 0x3C | 196 | `reserved` | zero-filled |
| 0x100 | 128 | (trailer) | RSA-1024 signature over bytes `0x00`–`0xFF` of the header |

A multi-image update (e.g. the v3.4 release that rewrote the primary image *and* installed the net stack) is a concatenation of independent `.hfu` containers inside a wrapper directory `/HSF/UPDATE.SET`, applied in listed order, each verified and committed on its own before the next begins.

---

## 4. Verification and signing

Verification is a strict three-stage gate; a container that fails any stage is discarded and never touches flash.

1. **Transport integrity — CRC-32.** `payload_crc32` is recomputed over the payload as read from the source. Catches DVD read errors and card bit-rot cheaply before any crypto cost.
2. **Content integrity — SHA-1.** The 160-bit digest is recomputed and compared to `payload_sha1`. This is the value the signature actually protects, so a CRC-only forgery cannot proceed.
3. **Authenticity — RSA-1024.** The trailer signature is verified against the public key selected by `key_id`. The verifier recovers the signed digest of the 256-byte header (which itself commits to `payload_sha1`), so a valid signature transitively authenticates the payload.

**Key hierarchy.** The **root public key** is not stored in rewritable flash. Its SHA-1 hash (20 bytes) is burned into the Osprey PAL OTP fuse array at manufacturing test and read by Aubade at reset. The root key signs one or more **firmware-signing keys** whose full public halves live in the write-protected Aubade sector; `key_id` selects among them. Compromise of a signing key is recoverable by shipping a v3.x update signed under a fresh signing key (still chained to the fused root) plus a `min_rollback` bump that fences off the old one. There are three signing keys provisioned: `key_id` 0x01 (production), 0x02 (production, rolled 2002 after the Corona-line key audit), 0x03 (developer — accepted **only** when the debug strap on the *#31* mainboard header is asserted, never on retail units).

**Anti-rollback.** After a successful commit the installed `fw_version` is written into the config store (§7). A container whose `fw_version` is lower than the installed version is rejected unless `image_type == 05` (emergency recovery), which is exempt so a field engineer can force a known-good older image through Aubade. `min_rollback` provides the forward fence: once a unit runs a version at or above a container's `min_rollback`, it will not accept anything below that container's own version, which is how a security fix becomes permanent.

---

## 5. Update protocol

The updater is a self-contained service loaded from the Noonlight primary image; it does not depend on the shell and can be reached directly from Aubade. The state machine is: **DETECT → STAGE → VERIFY → ERASE → PROGRAM → READBACK → COMMIT**, with any fault before COMMIT leaving the target partition's descriptor marked invalid.

**DETECT.** The updater polls, in priority order: (a) an Aperture DVD (HMS-D47) carrying `/HSF/UPDATE.HFU` or `/HSF/UPDATE.SET`; (b) an Acorn 8 MB flash card on HPort/3 with the same path; (c) a Halcyon Net update advertisement (§8), only when the net stack is resident and the user has opted in. A DVD update also fires automatically the first time a game disc whose header declares `REQUIRE_HSF ≥ x.y` is inserted and the running firmware is older.

**STAGE.** The entire container is copied into main DRAM. Meridian's 32 MB unified DDR (HBI/3, 6.4 GB/s — *#16*) makes staging trivial; even the 2 MB full-image case fits with 30 MB to spare, so unlike a streaming updater there is never a half-read image applied. The DVD path reads at the drive's 11 MB/s (8×); the card path at HPort/3's 12 Mb/s. A staged container is verified (§4) **in DRAM** before any sector is touched.

**ERASE / PROGRAM / READBACK.** For each partition the container targets, the updater issues `NLFC_CMD` sector-erase over the destination range, polls `NLFC_STAT.RDY`, then word-programs the payload from DRAM and reads it back through the `0x1FC0_0000` alias comparing against the staged copy and re-running CRC-32 on the programmed image. A single miscompare aborts the partition; the descriptor is left invalid.

**COMMIT.** The last write is atomic: the updater writes a fresh **firmware descriptor** (§6) into sector 30 with the new image's offset, length, CRC, version, and a `valid` flag set, then bumps the descriptor sequence number. Because the descriptor table is dual-copy with sequence numbers, a power loss during the descriptor write leaves the previous valid descriptor as the newest-valid one, and the half-written partition is simply re-flashed on the next attempt.

**Power-fail behavior.** If AC is lost during ERASE or PROGRAM, the target partition is incoherent but its descriptor still reads invalid. At the next reset Aubade sees an invalid descriptor for that image, refuses to boot the primary path, and enters recovery to re-apply from DVD/card. The write-protected Aubade sector guarantees this recovery path itself can never be the casualty. A full-image field update takes roughly 28–34 s wall-clock (dominated by the 22 main-sector erases at ~700 ms each plus programming); a net-stack-only update is ~9 s.

---

## 6. Firmware descriptor table

Sector 30 (`0x1E_0000`) holds two 512-byte descriptor records, A and B, each a snapshot of the whole flash's committed state:

- `seq` (u32) — monotonic; higher = newer.
- `image[6]` — one entry per field-writable image (primary, Daybreak-compat, Sunrise-compat, HalNet, microcode/region, config-schema): each with `present`, `valid`, `flash_offset`, `length`, `crc32`, `fw_version`, `build_date`.
- `installed_version` (u32) — for anti-rollback.
- `boot_count`, `last_good_boot` — telemetry read by the service manual (*#45* lineage of diagnostics; Meridian's own POST codes are in *#34*).
- `rec_desc_crc32` — CRC over the record.

Aubade and the updater always read both records, validate CRCs, and select the valid record with the higher `seq`. Writes alternate A/B so the older copy is always intact during an update. If both records fail CRC (should be impossible short of parameter-sector wear-out), Aubade falls back to scanning each partition's own `.hfu`-style embedded header for a self-consistent image and rebuilds a descriptor.

---

## 7. Aubade recovery loader

Aubade is the immutable 128 KB block at `0x00_0000`. It is what the Osprey PAL reset vector at `0x1FC0_0000` actually lands in. Its job is narrow: bring up just enough of the machine to decide whether the primary Noonlight image is trustworthy, and if not, to re-flash it.

Reset sequence:

1. Osprey PAL reset → minimal core init (I/D-cache invalidate, MMU off, big-endian). HBI/3 brought up to the point of DRAM training only; KF3 and Plover are held in reset.
2. Read the fused root-key hash from PAL OTP; load the signing keys from the Aubade sector and verify their chain to root.
3. Read the descriptor table (§6). Verify the primary image's `valid` flag, then re-hash the primary partition and check `crc32` and the image's own RSA signature.
4. **If valid:** hand off to the Noonlight primary reset entry at `0x1FC2_0000` (offset `0x02_0000`).
5. **If invalid:** enter **recovery mode** — a text-only, 320×240 KF3 blit surface driven straight from Aubade's built-in framebuffer path (no shader/T&L init), showing the recovery code and prompting for a DVD or Acorn card. Aubade contains a stripped Aperture ISO-9660 reader and Acorn FAT reader, the §4 verifier, and the §5 program/commit path. It can install `image_type == 05` emergency payloads that bypass anti-rollback.

Aubade deliberately does **not** contain a network stack: the net path (§8) is part of the rewritable primary image, so a machine that fails to boot the primary can only be recovered from physical media. This is a firm rule — the recovery block must have no dependency on any code that a bad update could have corrupted.

The Kingfisher easter egg (Down + Select + both secondary buttons, held at cold boot) is honored by Aubade before handoff, exactly as on Sunrise and Daybreak; on Meridian it additionally serves as the canonical "is the compat PALcode live?" probe used by the service manual, because the egg is re-drawn by whichever PALcode image is currently installed (§8 of *#36*).

---

## 8. Compat-image loader

Noonlight's headline compatibility feature is that it carries **both** prior generations' PALcode as resident flash images and installs the correct one on demand. This is the flash-residency and load half of the back-compat story; the trap-window runtime that actually re-vectors HABI-1 syscalls and legacy MMIO is specified in the *Osprey PRM* (*#7*) and exercised end-to-end in *#36*.

**Detection.** The primary boot shell classifies inserted media/hardware before starting a title:

- **Gen4 Talon cart** present in the retained cart-reader path → **Sunrise-compat** required.
- **Gen5 Halo-MO disc** read through the Aperture dual-pickup sled → **Daybreak-compat** required.
- **Gen6 DVD** → native Noonlight, no compat image.

**Load.** On a compat requirement the loader:

1. Reads the required image's descriptor (§6), verifies its CRC and signature — a corrupt compat blob is a recoverable fault, not a title crash, and triggers a targeted re-flash of just that partition.
2. Copies the compat PALcode from flash (`0x0C_0000` Daybreak-compat / `0x10_0000` Sunrise-compat) into the Osprey PAL window in DRAM and swaps the live PAL base, the same physical mechanism Daybreak used for Sunrise-in-a-box but now selecting between two targets.
3. Arms the Osprey **back-compat trap window**: installs the legacy MMIO decode aliases across `0x0000_0000`–`0x1FFF_FFFF` (Astra's `0x1E00_0000` GPU/audio/pad block, Corona's widened windows) so trapped accesses land on the HLE handlers, and points the HABI-1 syscall gate at the compat image. Legacy base addresses are preserved verbatim per the HBI/HABI carry-forward guarantees (*#28*, *#29*), which is precisely why the trapped Gen4/Gen5 accesses decode correctly.
4. Configures KF3's in-silicon KF2/KF1 fallback pipelines and routes Plover into its Sanderling-2 compatibility microcode bank (*#19*) for Corona titles.
5. Hands control to the compat PALcode's own entry. From here the machine believes it is a faster Corona or Astra; the Kingfisher egg it draws is the *earlier* generation's egg, which is the field-diagnostic that the compat image is genuinely live.

The compat images are versioned and signed independently of the primary. A compat fix (e.g. an Astra MMIO-timing correction) ships as a single `image_type 01/02` container that rewrites only that partition — the primary image and net stack are untouched. Known compat-load corner cases (a Halo-MO title that pokes an unmapped Corona ARAM alias; the Talon battery-SRAM decode edge) are tracked in *#34*.

---

## 9. Halcyon Net online stack

The Halcyon Net stack shipped in firmware update **v3.4** (2003), when the online service launched on Meridian. It occupies the `0x12_0000` partition and runs entirely on Osprey out of the primary image's runtime; it has no presence in Aubade (§7). It drives the **HN-100** 10/100 Ethernet adapter or the **HN-56** V.90 modem adapter, both HPort/3 (USB-derived, 12 Mb/s framing) peripherals that enumerate through the same HPort stack as the Harrier pads and Acorn cards.

Layering, bottom to top:

- **HPort/3 URB transport** — bulk/interrupt endpoints to the adapter; still speaks HPort/2 framing underneath, so an old peripheral on the same bus is unaffected.
- **HN link driver** — Ethernet MAC framing for HN-100, PPP for HN-56. MTU 1500 (Ethernet) / 1492 (PPP).
- **IPv4 core** — IP, ICMP, ARP (Ethernet only), and a compact DHCP client; static config is also accepted from the config store. Single global address, no routing/forwarding.
- **Transport** — UDP and a from-scratch TCP with a 16 KB default window, RFC-793 semantics, no SACK; sized for the 32 MB machine and a handful of concurrent sockets.
- **HN-TLS** — an SSL 3.0 / TLS 1.0 subset: RSA key exchange, RC4-128 and 3DES-CBC ciphers, SHA-1/MD5 MACs. Server certificates are chained to a Halcyon Net root CA whose fingerprint ships in the net-stack partition (and can therefore be rotated by a signed firmware update). This is the *only* crypto stack in the online path; the firmware-signing crypto of §4 is separate and lives in Aubade.
- **HN application services** — three services over HN-TLS: **HN-AUTH** (TCP 5210), which authenticates a 64-bit HalcyonNet ID against the account servers and issues a session ticket; **HN-LOBBY** (TCP 5211), presence, matchmaking and friends; and **HN-UPD** (TCP 443), the online firmware update service.

**Update-over-network (HN-UPD).** With user opt-in, the stack periodically issues an authenticated `HTTP/1.0 GET /hsf/meridian/latest.manifest` to the update host. The manifest lists the newest available `fw_version` and the URL and SHA-1 of its `.hfu`. If newer than the installed version, HN-UPD downloads the container over HN-TLS **into DRAM only**, then hands it to the identical §4 verifier and §5 committer used by the DVD/card paths — a network update is bit-for-bit the same container, signed by the same keys, and enjoys the same power-fail and anti-rollback protections. There is no privileged "net-only" flash path: the network is just a third transport feeding the one verifier. If the download or verify fails, nothing is written, and the machine remains on its current image; recovery, as always, is Aubade + physical media.

The net stack's own working set is ~2 MB of DRAM plus per-socket buffers, negligible against 32 MB, and it yields the machine entirely to a title once a game launches — online play inside a title is driven by the title's linked SDK library (*#26*), not by this resident stack, which serves the system menu, account sign-in, and updates.

---

## 10. Version history (canonical base = v3.0)

- **v3.0** (2000, Antares launch) — base image; updater, Aubade, both compat images, no net stack. Field-updatable from DVD/Acorn only.
- **v3.1** (2001) — Aperture region-check firmware fix; Daybreak-compat Halo-MO seek-timing patch (*#34*).
- **v3.2** (2002) — signing key rolled to `key_id 0x02`; anti-rollback floor set; Plover boot-microcode handoff hardened.
- **v3.4** (2003) — Halcyon Net stack (§9) installed into `0x12_0000`; HN-UPD online update path enabled. (v3.3 was an internal-only build; never shipped.)

The Gen7 successor, **HSF "Gloaming"** (8 MB flash, network-updatable at first boot, full HLE menu OS, *#23*), inherits Noonlight's container format, three-stage verifier, and descriptor/commit model essentially unchanged, and extends the two-image compat loader here to the three-image compat stack (Noonlight/Daybreak/Sunrise) that lets Zenith run all three prior generations.

---

*End of Manifest #22. Errata and POST codes: see #34. Trap-window internals: see #7 and #36.*
