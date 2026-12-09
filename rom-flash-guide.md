# Flash guide — moto g stylus 5G (2023), codename genevn

Prepared Dec 8, 2026. Both official ROMs are downloaded and hash-verified on the
new VPS at `/root/roms/` (root@162.35.185.227). Nothing has been flashed yet —
this is preparation only.

## Files on the new VPS (`/root/roms/`)

| File | Size | SHA-256 verified |
|------|------|------------------|
| `lineage-24.0-20261205-nightly-genevn-signed.zip` | 1,330,902,992 bytes (~1.24 GiB) | Yes — `a2a30fe5…3dffe` matches download.lineageos.org |
| `recovery.img` (LineageOS recovery, 20261205) | 104,857,600 bytes (100 MB) | Yes — `07a563de…fd357` |
| `boot.img` | 100,663,296 bytes (96 MB) | Yes — `56a2950a…22a583` |
| `dtbo.img` | 25,165,824 bytes (24 MB) | Yes — `192e7e6e…d7b8edb8` |
| `vbmeta.img` | 8,192 bytes (8 KB) | Yes — `27d7d302…32629` |
| `vendor_boot.img` | 100,663,296 bytes (96 MB) | Yes — `7f408e83…3edf1b` |
| `MindTheGapps-17.0.0-arm64-20261127_104311.zip` | 544,284,491 bytes (~519 MB) | Yes — verified against the publisher's `.sha256sum` |
| `MindTheGapps-17.0.0-arm64-20261127_104311.zip.sha256sum` | 112 bytes | — |
| `Bliss-v20.2-genevn-OFFICIAL-gapps-20261124.zip` | 2,012,010,552 bytes (1.87 GiB) | Yes — `62da70e8…f66702` matches BlissRoms' published hash |

Total: ~4.2 GB. Sources: download.lineageos.org (LineageOS + recovery +
partition images), github.com/MindTheGapps (MindTheGapps 17.0.0 arm64),
sourceforge.net/projects/blissroms (BlissRoms, folder `Xylobium/genevn`).

## Before you start

- **Copy the files from the VPS to the Windows laptop first.** Flashing happens
  from the PC over USB. The laptop already has platform-tools installed and a
  WireGuard tunnel to the VPS, so copy with `scp` over WireGuard, or download
  the same files straight to the laptop from the official links above.
- **Charge above 50%.** A phone that dies mid-flash can be left unable to boot.
- **Model check:** this is for XT2315-1 (also XT2315-4 / XT2315-5). Confirm the
  model in Settings > About phone before flashing anything.
- **Firmware:** the phone must be on stock Android 13/14 before installing
  LineageOS. It is currently on Android 14 (U1TGNS34.42-86-2-38) — good.
- **Remove all Google accounts** from the phone first, to avoid Factory Reset
  Protection locking you out after the wipe.
- **Stop if anything fails.** Do not continue past a failed step.

## (a) Unlock the bootloader

**This WIPES the phone — everything on it is erased.** Miguel's full backup is
already done (phone backup verified Dec 7, 2026: Blomp + Backblaze B2), so the
data is recoverable afterwards. OEM unlocking is already ON in Developer
options (verified Dec 8, 2026), so the phone is unlockable.

1. On the phone: Settings > Developer options > **OEM unlocking** is ON
   (already confirmed). Also enable **USB debugging**.
2. Plug the phone into the Windows laptop with USB.
3. Boot to fastboot mode: power off, then hold **Volume Down + Power**.
   (Or from a booted phone: `adb reboot bootloader`.)
4. Get the unlock code:
   ```
   fastboot oem get_unlock_data
   ```
   Copy the output string it prints.
5. Go to **Motorola's bootloader unlock portal** (linked from the LineageOS
   install guide for genevn), paste the unlock data, and get the unlock key.
6. Unlock:
   ```
   fastboot flashing unlock <key>
   ```
   Confirm on the phone screen. The phone wipes itself and reboots.
7. After the wipe, boot into stock once and **re-enable USB debugging**
   (Developer options resets after a factory reset).

## (b) Flash LineageOS recovery

1. Power off, boot to fastboot again (Volume Down + Power).
2. Flash the additional partitions first — recovery will not work properly
   without them (per the LineageOS install guide for genevn):
   ```
   fastboot flash boot boot.img
   fastboot flash dtbo dtbo.img
   fastboot flash vbmeta vbmeta.img
   fastboot flash vendor_boot vendor_boot.img
   ```
3. Reboot to bootloader:
   ```
   fastboot reboot bootloader
   ```
4. Flash recovery:
   ```
   fastboot flash recovery recovery.img
   ```
5. Reboot into recovery from the bootloader menu (Volume keys to select
   "Recovery", Power to confirm). The LineageOS logo should show — if it
   doesn't, you booted the wrong recovery; start this section over.

## (c) Flash LineageOS 24 + MindTheGapps

1. In Lineage Recovery: **Factory Reset > Format data / factory reset**.
   This removes encryption and deletes internal storage.
2. Back to the main menu. Select **Apply update > Apply from ADB**.
3. On the laptop, sideload the ROM (do NOT reboot to system yet):
   ```
   adb -d sideload lineage-24.0-20261205-nightly-genevn-signed.zip
   ```
   (If the output stops at 47% with `adb: failed to read command`, that is
   normal — the install still succeeded.)
4. Recovery will ask to reboot to recovery to install add-ons — select **Yes**.
5. Sideload GApps **before the first boot into LineageOS**:
   ```
   adb -d sideload MindTheGapps-17.0.0-arm64-20261127_104311.zip
   ```
   If a "Signature verification failed" screen appears, select **Yes** — that
   is expected for add-ons (they aren't signed with LineageOS's key).
6. Back to the main menu > **Reboot system now**. First boot can take up to
   15 minutes.

## (d) Flash BlissRoms 20.2 GApps instead

BlissRoms publishes **no separate recovery for genevn**, so this follows the
same device install path as LineageOS — same unlock, same additional
partitions, same LineageOS recovery. (BlissRoms for this phone is built from
the LineageOS device tree; TWRP also officially supports genevn, but the
guide below uses Lineage recovery.)

1. Do sections (a) and (b) above exactly as written.
2. In Lineage Recovery: **Factory Reset > Format data / factory reset**.
3. **Apply update > Apply from ADB**, then sideload the Bliss zip:
   ```
   adb -d sideload Bliss-v20.2-genevn-OFFICIAL-gapps-20261124.zip
   ```
4. **Do NOT flash MindTheGapps** — the GApps build already includes Google
   apps. Flashing GApps on top of a GApps build can break things.
5. Back to the main menu > **Reboot system now**. First boot can take up to
   15 minutes.

## (e) Post-flash checks

Do these on the first boot, whichever ROM you flashed:

- **MotoActions — chop and twist:** Settings > System > Gestures. Turn on
  "Chop twice for flashlight" and "Twist for Quick Capture", then test both:
  two chopping motions should toggle the flashlight, two twists should open
  the camera. (LineageOS's MotoActions covers these; verify they actually
  work on this build.)
- **120Hz display:** Settings > Display — check the refresh rate setting and
  confirm 120Hz is available/selected. The panel is 120Hz; the ROM should
  expose it.
- **Camera:** open the stock camera app, take a photo and a video, check the
  front camera too. If camera quality is poor, a GCam port is the next step.
- **Calls, SMS, mobile data, Wi-Fi, Bluetooth, fingerprint:** test each one.
  (The wiki requires calls/SMS to have worked on stock first — they did.)
- **Google Wallet tap-to-pay: likely does NOT work** on LineageOS (Play
  Integrity verdict). Do not count on tap-to-pay after flashing. Check it
  once so you know where you stand.
- **If something is broken:** do not flash more things over it. Note exactly
  what fails and stop — recovery is possible by re-flashing stock firmware
  (Motorola Software Fix / RSD) or the other ROM.

## Switching between the two ROMs later

Both ROMs are ready on the VPS. To switch, repeat from section (b): flash the
partition images + recovery, factory reset, sideload the other ROM's zip
(+ MindTheGapps only for LineageOS). Switching wipes the phone again, so back
up first each time.
