# Ryzen 7 5700U hackintosh graphics on macOS Tahoe: what worked for me

**English** | [Español](README.es.md)

My notes from one laptop. This is not an official NootedRed project, and there are no drivers here: download them from their authors.

Sound and microphones: see the [audio guide](AUDIO.md).

## Short answer

I now use **NootedRed 1.0.0-pre-release.4** by steve12311, with `-NRedDisplayFix -NRedVideoFix`. It is a **pre-release** and I have only used it for a few hours, so keep a way back to v0.8.10.

- Download: [official v1.0.0-pre-release.4 release](https://github.com/steve12311/NootedRed/releases/tag/v1.0.0-pre-release.4)
- Original project: [ChefKiss NootedRed](https://git.chefkiss.dev/AppleHax/NootedRed)

## My laptop

| | |
|---|---|
| Model | HP Laptop 15-ef2xxx, 32 GB RAM |
| CPU / GPU | Ryzen 7 5700U, integrated Radeon, device ID `0x164C` |
| macOS | Tahoe 26.7.5 (25G450) |
| SMBIOS | MacBookPro16,2 |
| Lilu | 1.7.3 |

## Results

| | v0.8.10 | 1.0.0-pre-release.4 |
|---|---|---|
| Graphics acceleration | Yes | Yes (Metal 3) |
| `.gpuRestart` reports | 34 between 22 and 25 December 2026; none after the two settings below | None so far |
| Freezes | 2 on 26 December, cause unknown | None so far |
| Glitches or flicker | Pixelated screen before the settings | None seen |
| Wakes from S3 sleep | No (2 of 2 failed) | No (1 of 1 failed) |

**Limits:** on 27 December 2026 I had about 4 hours with the new version, roughly half of them with the lid closed. v0.8.10 also ran for hours without freezing, so this does not prove that the new version fixes the freezes. I kept both settings below on, so I don't know if they are still needed.

## Install

Back up your EFI and try it from a USB drive first.

1. Download `NootedRed-1.0.0-RELEASE.zip` from the official release and check it with `shasum -a 256`:
   `efb85ec78b41e25cffed840eb607683f970c2346740ec96a397fd4fe98577824`
2. Keep a copy of your current `NootedRed.kext` and `config.plist`.
3. Replace `EFI/OC/Kexts/NootedRed.kext`. In `config.plist` it must load after `Lilu.kext`.
4. Add `-NRedDisplayFix -NRedVideoFix` to `boot-args`.
5. Reboot, then check the loaded version: `kmutil showloaded | grep NootedRed`

The author also suggests `csr-active-config` `430A0000` and the experimental `-NRedUMA`. I stayed on `030A0000` and did not use `-NRedUMA`.

**To go back:** restore the kext and `config.plist` you saved.

## Two settings I still use

**1. Video, Memoji and Weather hangs** ([#235](https://github.com/ChefKissInc/NootedRed/issues/235)). Run this and reboot:

```sh
sudo defaults write /Library/Preferences/com.apple.coremedia allowMetalTransferSession -bool NO
sudo chmod 644 /Library/Preferences/com.apple.coremedia.plist
```

To undo it: `sudo defaults delete /Library/Preferences/com.apple.coremedia allowMetalTransferSession`, then reboot.

**2. Chrome:** Settings → System → turn off **Use graphics acceleration when available**, then relaunch.

## Sleep does not work

The HP firmware hides S3. With an ACPI rename that exposes it, the laptop goes to sleep but never wakes up, and I have to force it off. I tried 3 times and left it disabled. Without it, closing the lid does not put the Mac to sleep.

## Check your own machine

```sh
ls -lt /Library/Logs/DiagnosticReports/*.gpuRestart
```

Thanks to ChefKiss, steve12311 and the Acidanthera team.
