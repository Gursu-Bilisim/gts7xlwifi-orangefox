## Pre-release test notes

Tested by the maintainer before publishing. Update this file for every release.

| Item | Value |
|---|---|
| Device | Samsung Galaxy Tab S7+ Wi-Fi, SM-T970 (gts7xlwifi) |
| ROM | LineageOS 24.0 (Android 17), microG, FolkPatch root in boot: `24.0-20261224-nightly` for the recovery tests, then `24.0-20261231-nightly` installed from this recovery |
| Security patch (ROM) | 2026-12-01 (`24.0-20261231-nightly`) |
| ROM kernel | 4.19.325-cip136-st20-perf-g9ac73d6d2540, clang 22.0.2 (`24.0-20261231-nightly`) |
| Recovery kernel | 4.19.325-cip136-st20-perf-gad129ac77e9d, clang 22.0.2 (from `24.0-20261029-nightly`; the ROM kernel differs, without effect in these tests) |
| /data | f2fs, FBE v2 (`aes-256-xts:aes-256-cts:v2+inlinecrypt_optimized`), metadata encryption |
| Lock screen | pattern |
| Recovery reports | Android 99.87.36, patch 2127-12-31 (placeholders, see README) |
| Tested image | SHA-256 `1dbf496baf84ccebee45c39c7759bc40aad6fc7fc8b457fe63d2f1a6f84da7ec` |

Installed with `samloader flash --partition RECOVERY <img> --no-reboot` in Download mode; the
recovery was then started with `adb reboot recovery` from Android.

| Test | Result | Notes |
|---|---|---|
| Decrypt /data with the pattern | OK | `User 0 Decrypted Successfully` |
| Console after decryption | OK | no red `persist` line (shown up to v2026.11.09, see patches/README.md) |
| fscrypt session keyring | OK | keyring `fscrypt` listed in `/proc/keys` after decryption |
| Console overlay (^ button) | OK | |
| Brightness slider (console) | OK | |
| ADB | OK | |
| MTP | OK | Windows Explorer |
| microSD (exFAT, 1 TB) | OK | backups written to it |
| Backup of Boot, EFS and Persist to microSD | OK | `persist_image.emmc.win` with its `.sha2` file |
| USB-OTG storage | OK | |
| LineageOS update from the Updater app (local zip) | OK | 20261224 to 20261231; OrangeFox installed it through OpenRecoveryScript without asking for the pattern; "Update recovery" off, OrangeFox stayed |
| Flash a FolkPatch-patched boot.img from OrangeFox | OK | after the update, with /data decrypted; Android started rooted |
| Android after the update and the boot flash | OK | `sys.user.0.ce_available=true`; `/data/misc_ce/0/checkin` keeps `checkin_data_file:s0:c512,c768`, its inode and its change time; no `Relabelling` or `deleting for recreation` in logcat; 388 folders in `Android/data` |
| `recovery-inspect.ps1` | OK | all checks |
| `patch-check.ps1 -Zip` against `24.0-20261029-nightly` | OK | `RESULT: match` (placeholder values, measured on that build) |

The device tree is the one of v2026.11.09. The recovery differs in `bootable/recovery`
(`persist` is mounted only if it is not mounted yet) and in `system/vold` (the `fscrypt` session
keyring is created if it is missing); see patches/README.md.

Not tested: restoring a backup, Format Data, a Data backup, installing a ROM from a file in the
OrangeFox Install menu, flashing the `.tar` with Odin, installing the OrangeFox `.zip`, FAT32 and
NTFS storage, PIN or password lock screens, SM-T975 and SM-T976B.
