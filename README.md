# gts7xlwifi-orangefox

OrangeFox R12.0 (fox_12.1) for the Samsung Galaxy Tab S7+ Wi-Fi, SM-T970 (`gts7xlwifi`), with
`/data` decryption on LineageOS 24.0 (Android 17). Built on JeyKul's TWRP 12.1 tree
(`android_device_samsung_gts7lwifi-twrp`, branch `android-12.1`), which goes back to the TeamWin
trees for the Galaxy A52s 5G and S20 FE; the git history of those trees is kept. See
[NOTICE](NOTICE).

Tested build, test results and known gaps: [test-notes.md](test-notes.md). Every release carries
its own `TEST-NOTES.md`.

Discussion and feedback:
[XDA thread](https://xdaforums.com/t/recovery-unofficial-orangefox-r12-0-for-galaxy-tab-s7-wi-fi-sm-t970-gts7xlwifi-with-data-decryption-on-lineageos-24.4808070/).
Bug reports are welcome there or as GitHub issues. `/tmp/recovery.log` helps, but after a
decrypting session it can contain the pattern or password that was entered: remove it before
posting the log.

## What works

- Decryption of FBE v2 with metadata encryption, and the lock screen credential: the QSEE
  keymaster, and the gatekeeper through the MDFPP module (`gatekeeper.mdfpp.so`), the instance
  LineageOS itself uses on this tablet.
- After a decrypting session Android starts and unlocks `/data` as before, and its
  `misc_ce/0/checkin` directory keeps its SELinux level (see [patches/](patches/README.md)).
- ADB, MTP (Windows Explorer, files copied), brightness, the console overlay, the Files menu.
- microSD: an exFAT card of 1 TB was mounted and used for backups.
- Backups of Boot, EFS and Persist. EFS and Persist are backed up as raw images
  (`efs_image.emmc.win`, `persist_image.emmc.win`).
- USB-OTG: a card reader behind a USB-C hub was mounted at `/usb_otg` and is listed as USB storage
  in the Files menu. The tablet has one USB-C port, so while the hub is attached there is no ADB
  or MTP from a computer on that port.

- LineageOS updates from the Updater app: the local zip is installed by OrangeFox through
  OpenRecoveryScript, without asking for the pattern (see [Updating LineageOS](#updating-lineageos)).

Not tested yet: restoring a backup, Format Data, installing a ROM from the OrangeFox Install menu,
Odin, the OrangeFox `.zip`, FAT32 and NTFS storage. The full list is in
[test-notes.md](test-notes.md).

## Read this before flashing

- **SM-T970 only.** The LTE and 5G models (SM-T975, SM-T976B) are other devices and were not
  tested.
- **Tested on LineageOS 24.0** (`24.0-20261029-nightly`; this release also on `24.0-20261224-nightly`
  and `24.0-20261231-nightly`). The recovery reports placeholder values
  (Android 99.87.36, security patch 2127-12-31), as many TWRP and OrangeFox trees do. On this
  tablet, with this ROM, that was measured to work: `/data` decrypts, and Android unlocks it again
  afterwards. On the Xiaomi and Google devices of the other `Gursu-Bilisim` OrangeFox trees the
  recovery must report the ROM's own values instead. Check the image against the LineageOS zip
  you run before flashing: [Before installing: check the recovery](#before-installing-check-the-recovery).
- The bootloader must be unlocked and the LineageOS `vbmeta.img` installed, as in the LineageOS
  installation guide. A tablet that runs LineageOS already has both.
- Keep the Lineage Recovery image of your build (`recovery.img` from the LineageOS download page)
  to go back.
- Do not use Fix Contexts or other functions that relabel `/data`. The recovery's Android 12
  SELinux library does not know the per-user levels of newer Android versions; this is why the
  automatic `restorecon` in vold was removed (see [patches/](patches/README.md)).

## Installing

### Before installing: check the recovery

Check whether the OrangeFox image fits your LineageOS build before you flash it.

**Recommended: PatchCheck**, an app for Windows and Android. Download it from
[PatchCheck releases](https://github.com/Gursu-Bilisim/PatchCheck/releases): the zip of the
`windows-v…` release (needs the
[.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)) or the APK of the
`android-v…` release (Android 8.0 or later, no root). It only reads the files and flashes nothing.

1. Choose the whole LineageOS zip as the ROM. A bare `boot.img` does not say which device it is
   for, so it cannot give a green result.
2. Choose the OrangeFox `.img` or `.zip` as the recovery.
3. Read the card:

| Card | What to do |
|---|---|
| Green: `This image fits this ROM.` | Continue with Step 1. The card names the build the placeholder values were measured on; other LineageOS builds were not measured. |
| Yellow: `This recovery cannot decrypt /data on this ROM.` | The ROM encrypts `/data` with another fscrypt version than the recovery's fstab. Do not rely on this image for that ROM. |
| Red: `Do not flash: ...` | The image is for another device than the ROM. Do not flash it. |

**Alternative: the script** `patch-check.ps1` from this repository, on a Windows computer:

```
powershell -ExecutionPolicy Bypass -File patch-check.ps1 -Zip <LineageOS zip> -RecoveryImg <OrangeFox .img | .zip>
```

Give the whole LineageOS zip with `-Zip`; the zip for this tablet holds `boot.img` at its root,
so no payload tool is needed. With `-BootImg` the script cannot compare the device and writes
`RESULT: device not compared` instead of a match.

For lineage-24.0-20261029-nightly and v2026.11.09 the output was:

```
OTA device     : gts7xlwifi
OTA metadata   : security patch 2026-10-01
Boot header    : Android 17.0.0, patch 2026-10 (header v2)
Boot kernel    : 4.19.325-cip136-st20-perf-gad129ac77e9d, clang 22.0.2
ROM fstab      : /data f2fs, fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized (fscrypt v2), metadata encryption: yes [system/etc/fstab.qcom]
Recovery header: Android 99.87.36, patch 2127-12
Recovery fstab : /data f2fs, fileencryption=aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized (fscrypt v2), metadata encryption: yes [system/etc/recovery.fstab]
Recovery device: gts7xlwifi
RESULT: match: the recovery reports placeholder values (Android 99.87.36, patch 2127-12) on purpose. ...
```

| Line | Meaning |
|---|---|
| `OTA device`, `Recovery device` | The device the LineageOS zip and the image are built for. They must be the same. |
| `Boot header`, `Recovery header` | Android version and security patch of the ROM and of the image. The image reports placeholder values on purpose. |
| `ROM fstab`, `Recovery fstab` | `/data` encryption of the ROM and of the image: fscrypt v2 and metadata encryption in both. If the fscrypt versions differ, `RESULT` is red. |
| `RESULT: match: the recovery reports placeholder values ...` | Decrypting with placeholder values was measured on this tablet; the line names the build. |

### Step 1: Download mode

One of:

- From Android, with USB debugging on: `adb reboot download`
- From Android: the power menu's restart options, Download mode (needs Advanced restart turned on
  in the LineageOS settings).
- From OrangeFox: Menu (bottom right), then the reboot options, Download (picture below).
- With the keys: power the tablet off, connect the USB cable, then hold Volume Up + Volume Down
  + Power. A warning screen appears; press Volume Up once to continue.

Entered with `adb` or from a menu, the tablet goes straight to the Download mode screen without
the warning. After the key combination the computer only sees the tablet once Volume Up has been
pressed on the warning screen.

<img src="docs/img/reboot-menu.png" width="300" alt="OrangeFox reboot options with Download and Fastboot">

### Step 2: flash the recovery

[samloader-rs](https://github.com/topjohnwu/samloader-rs/releases/latest) is the tool the
LineageOS guide uses for this tablet. In a Command Prompt or PowerShell window, in the folder with
`samloader.exe` and the image:

```
samloader flash --partition RECOVERY OrangeFox-gts7xlwifi-<tag>-los24.img --no-reboot
```

A transfer bar appears on the tablet. The screen keeps showing `Downloading... Do not turn off
target!!` after the transfer has finished. On the computer:

<img src="docs/img/samloader-flash.png" width="640" alt="samloader output ending with RECOVERY flash successful">

Odin (AP slot, the release `.tar`, Auto Reboot off) should do the same, but was not tested.

### Step 3: start the recovery

One of:

- From Download mode: hold Volume Down + Power until the screen turns black, release the keys
  at once, then hold Volume Up + Power until the recovery starts.
- From Android, with USB debugging on: `adb reboot recovery`
- From Android: the power menu's restart options, Recovery (needs Advanced restart).

Starting Android first is fine: on the test tablet LineageOS did not replace OrangeFox, and the
recovery was then started with `adb reboot recovery`.

When the recovery is entered with the keys, the screen may stay dark on the pattern page: the
Power key was still held while the recovery started. Press Power once to turn the screen on.
With `adb reboot recovery` this does not happen.

### Step 4: decrypt

Draw the lock screen pattern. After it is accepted the console shows `User 0 Decrypted
Successfully` and `Data successfully decrypted`.

<img src="docs/img/decrypt-pattern.png" width="260" alt="OrangeFox decrypt page with the pattern grid">
<img src="docs/img/decrypt-console.png" width="260" alt="Console after decryption with User 0 Decrypted Successfully">

Up to v2026.11.09 a red line came first:
`mount -t ext4 -o ro /dev/block/by-name/persist /mnt/vendor/persist process ended with ERROR: 1`.
It had no effect and is gone since v2027.01.01 (see [patches/README.md](patches/README.md)).

### From a running OrangeFox (not tested)

- Install the release `.zip`.
- Or Install, Install Image, select the release `.img`, then Recovery.

## Updating LineageOS

The LineageOS zip for this tablet writes `boot` and `dtbo`, but not `recovery`; OrangeFox stays
after an update.

1. In the Updater app, import the downloaded zip (local update) and keep "Update recovery" off.
2. Install. The tablet restarts into OrangeFox, which installs the zip through
   OpenRecoveryScript without asking for the pattern, and starts Android again.
3. The update replaces `boot`, so root in boot (FolkPatch, Magisk and the like) is gone. Patch the
   new `boot.img` from the same zip and flash it: from OrangeFox (Install, Install Image, Boot,
   after decrypting) or with `samloader flash --partition BOOT <img>` in Download mode. Both were
   tested with FolkPatch.

Tested from `24.0-20261224-nightly` to `24.0-20261231-nightly`. After the update and the boot
flash Android unlocked `/data` as before; see [test-notes.md](test-notes.md).

## Backups

EFS (`/dev/block/by-name/efs`, 20 MB) and Persist (32 MB) are backed up as raw images. They hold
device-specific data; keep their backup with the device, and restore it only to the same tablet.
Restoring was not tested.

1. Backups (bottom bar), New Backup. The storage icon at the top right chooses Micro SDCard,
   Internal Storage or USB-Storage.
2. Tick Boot and EFS, scroll down and tick Persist (or the partitions you need).
3. Swipe to Backup.

<img src="docs/img/backup-select-boot-efs.png" width="260" alt="Backup page with Boot and EFS ticked">
<img src="docs/img/backup-select-persist.png" width="260" alt="Backup page with Persist ticked">
<img src="docs/img/backup-done.png" width="260" alt="Backup of Boot, EFS and Persist completed in 7 seconds">

Backups go to `Fox/BACKUPS/<serial number>/` on the selected storage (masked in the picture),
one `.emmc.win` image and one `.sha2` file per partition.

## USB storage

The SD card is mounted at `/external_sd` and listed as Micro SDCard; a USB stick or card reader at
`/usb_otg`, listed as USB-Storage in the Files menu (opened from the path field at the top of the
file list) and on the Mount page. The tested card reader was attached through a USB-C hub and held an exFAT
card. While the hub is attached the port is in host mode: there is no ADB or MTP from a computer
until the hub is removed.

<img src="docs/img/files-usb-storage.png" width="300" alt="Files menu with USB-Storage">
<img src="docs/img/mount-usb-storage.png" width="300" alt="Mount page with USB-Storage ticked">

## Building

1. Sync OrangeFox `fox_12.1` (see the OrangeFox wiki) into `<OrangeFox source tree>`.
2. Clone this repository to `<OrangeFox source tree>/device/samsung/gts7xlwifi`.
3. Apply the two patches in [patches/](patches/README.md) (`bootable/recovery` and
   `system/vold`).
4. Build:

```bash
cd <OrangeFox source tree>
source build/envsetup.sh
export ALLOW_MISSING_DEPENDENCIES=true FOX_BUILD_DEVICE=gts7xlwifi
lunch twrp_gts7xlwifi-eng
mka adbd recoveryimage
```

Run the commands on separate lines: `source build/envsetup.sh` can return a non-zero status, so
a chain joined with `&&` stops after it.

The output is `out/target/product/gts7xlwifi/OrangeFox-*-gts7xlwifi.img`, `.img.tar` and `.zip`.

On an incremental build, TWRP's `relink_libraries` step does not copy a rebuilt
`libminuitwrp.so` into the ramdisk, so the image keeps the old library. After a change to
`bootable/recovery/minuitwrp`, build it on its own and copy it before packing:

```bash
mka adbd libminuitwrp
cp out/target/product/gts7xlwifi/system/lib64/libminuitwrp.so \
   out/target/product/gts7xlwifi/recovery/root/system/lib64/
mka recoveryimage
```

`recovery-inspect.ps1` reports an old library under "Display".

### Notes on the tree

- Kernel, DTB and recovery DTBO come from the LineageOS 24.0 `recovery.img` of this tablet
  (4.19.325-cip136). JeyKul's tree carried the parts of the Tab S7 (SM-T870: LCD panel, Novatek
  touch, 1600x2560). The kernel is stored gzip-compressed: uncompressed, the image was 3.6 MB
  larger than the RECOVERY partition (86888448 bytes).
- The framebuffer is landscape (2800x1752) and OrangeFox has a portrait theme only:
  `TW_ROTATION := 270`. The console crash fixed in `patches/bootable_recovery.diff` appeared only
  with this rotation.
- `recovery/root/init.recovery.qcom.rc` keeps `persist` and `efs` mounted at `/mnt/vendor` until
  `twrp.all.users.decrypted=true`; `sec_nvm` needs them while the pattern is checked.
- `recovery/root/vendor/etc/ueventd.rc` is LineageOS's `ueventd.qcom.rc`; without it the SPU
  devices are `root 0600` and `qseecomd` cannot reach them.
- In `twrp.flags`, partitions are named at the root level (`/efs_image`, `/persist_image`,
  `/usb_otg`): TWRP finds a partition by the first part of its path, so `/mnt/vendor/efs` could
  not be backed up, and the OrangeFox Files menu shows USB storage only for `/usb_otg`.

## Tools

### recovery-inspect.ps1

Lists what an OrangeFox image contains, without flashing it. The same script is shared by the
`Gursu-Bilisim` OrangeFox repositories: it reads the device from the image's `prop.default` and
runs that device's checks; images of other devices get the common checks. For gts7xlwifi it
checks the image layout and size, the `twrp.flags` entries above, and the decryption chain
(qcom decrypt init, `ueventd.rc`, `qseecomd`, keymaster, gatekeeper, `spdaemon`, `sec_nvm`,
`gatekeeper.mdfpp.so`, the vold change). Accepts the `.img`, the Odin `.tar` or the OrangeFox
`.zip`. Works in Windows PowerShell 5.1 and PowerShell 7.

```
powershell -ExecutionPolicy Bypass -File recovery-inspect.ps1 -Img <img | tar | zip>
```

### patch-check.ps1

Compares the recovery with the ROM: the device both are built for, the `/data` line of both
fstabs (fscrypt version, metadata encryption) and the Android version and security patch they
report. The [PatchCheck](https://github.com/Gursu-Bilisim/PatchCheck) apps for Windows and
Android do the same check without a command line; the script is kept in that repository and
copied here. Works in Windows PowerShell 5.1 and PowerShell 7 and flashes nothing.

```
powershell -ExecutionPolicy Bypass -File patch-check.ps1 -Zip <LineageOS zip> -RecoveryImg <img | zip>
```

`-BootImg <boot.img>` in place of `-Zip` compares the values only. A bare `boot.img` does not name
its device, so the result is `device not compared`, never a match.

Optional: `-SaveTo <folder>` also writes the unpatched `boot.img` of the LineageOS zip to that
folder.

### release.sh

Publishes the latest build as a GitHub release: image, Odin tar, zip, both scripts,
`TEST-NOTES.md` and `SHA256SUMS`. It stops if `test-notes.md` is older than the image, if the
image's SHA-256 is not recorded in `test-notes.md`, or if `bootable/recovery` or `system/vold` no
longer match the diffs in `patches/`. `./release.sh r2` adds a suffix for a second release on the
same day; `FOX_TREE=<OrangeFox source tree> ./release.sh` if the build is not three folders above
the device tree.

## Credits and license

Built with the work of BlackMesa123, ata-kaner, JeyKul, TeamWin, OrangeFox, LineageOS and the
sources listed in [NOTICE](NOTICE). Written with the help of Claude (Anthropic).

- Files written for this repository: Apache License 2.0 ([LICENSE](LICENSE)).
- Changes to OrangeFox/TWRP: GPL-3.0-or-later; changes to vold: Apache License 2.0; both in
  [patches/](patches/).
- The prebuilt kernel, DTB and DTBO: GPL-2.0, see NOTICE for the source.
- Proprietary vendor files in `recovery/root`: see NOTICE.
