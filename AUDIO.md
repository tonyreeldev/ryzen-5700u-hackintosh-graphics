# Audio and microphones on the HP 15-ef2xxx (Ryzen 7 5700U), macOS Tahoe

**English** | [Español](AUDIO.es.md) | [Graphics guide](README.md)

My notes from one laptop, tested on macOS 26.7.5 on 30 December 2026. There are no drivers here: download them from their authors.

## Short answer

| Part | What I use | Result |
|---|---|---|
| Speakers and headphones | AppleALC 1.9.9, `layout-id` 69 | Work |
| Headset microphone (3.5 mm) | AppleALC 1.9.9, `layout-id` 69 | Works |
| Internal microphone | AMDMicrophone-Continuity 1.0.0, Generic | Works, short test only |

## Why there are two fixes

The laptop has two audio chips. The speakers and the headphone jack use the Realtek ALC236 (`10EC:0236`, subsystem `103C:887A`). The internal microphone uses AMD's audio coprocessor (`1022:15E2`, revision `0x01`), so changing the `layout-id` cannot turn it on.

## Headset microphone

With `layout-id` 99 I had sound, but macOS did not detect the headset microphone. With 69 it does. Try it from a USB drive first and keep a copy of your `config.plist`.

In `DeviceProperties` → `Add`, I set `layout-id` to `69` for `PciRoot(0x0)/Pci(0x8,0x1)/Pci(0x0,0x6)`. The path may be different on your laptop.

Layout 69 also adds an input called "Internal Microphone". On this laptop it is not the real one.

## Internal microphone

This is an **experimental kernel driver**. If it fails, macOS may not boot, so make sure you can enter Recovery first.

1. Check that your chip is `1022:15E2`, revision `0x01`. The driver does not support others.
2. Download the **Generic** package from the [official release](https://github.com/hrx114514x/AMDMicrophone-Continuity/releases/tag/continuity-v1.0.0) and check it with `shasum -a 256`:
   `ed675d39a45f259679f83937aff07cb0b9b70f25b60db1b3c9e0d2adb450aa28`
3. Follow the author's instructions. The driver goes in `/Library/Extensions`, **not in the EFI**. macOS must allow untrusted kexts; my `csr-active-config` is `030A0000`.
4. Restart and choose **AMD Digital Microphone (Continuity Generic)** in System Settings → Sound → Input.

**If macOS does not boot:** open Terminal in Recovery and run this with the name of your disk. It disables the third-party kexts installed in macOS, not the ones in the EFI.

```sh
kmutil trigger-panic-medic --volume-root "/Volumes/YOUR DISK"
```

**Limits:** I have only made a short recording. I have not tested calls or long use. From reading the code, the driver may crash the system if the chip fails to start; that has not happened to me.

Thanks to Huy Duong ([AMDMicrophone](https://github.com/qhuyduong/AMDMicrophone)), hrx114514x and the Acidanthera team.
