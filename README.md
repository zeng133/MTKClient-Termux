# MTKClient-Termux

Android/Termux compatibility overlay for [bkerler/mtkclient](https://github.com/bkerler/mtkclient).

This repository contains **only the Termux-specific compatibility files**. It is not a standalone MTKClient distribution and is separate from the MTKClient GUI project.

## Status

Validated on one ARM64 Android device and one MT6580 Preloader target:

| Item | Tested configuration |
|---|---|
| Architecture | ARM64 |
| Android | 17 (SDK 37) |
| Termux | GitHub build |
| Python | 3.14.11 |
| libusb | 1.0.30 |
| Upstream MTKClient | `v2.1.4.1-94-gf591dcf` |
| Target | MT6580 Preloader |
| USB VID:PID | `0e8d:2000` |
| USB access | Root |
| Verified operation | Legacy DA Stage1 + Stage2; complete eMMC GPT read |

Other Android versions, chipsets, USB IDs, and device configurations have not been validated. This is a device-tested compatibility overlay, not a guarantee of universal Android support.

## What is included

| File | Termux compatibility change |
|---|---|
| `mtkclient/Library/Connection/seriallib.py` | Avoids importing and enumerating `serial.tools.list_ports` on Android. Android serial-port discovery returns an empty list; USB communication uses the PyUSB transport. |
| `mtkclient/Library/Connection/usblib.py` | Adds an Android sysfs pre-check for the tested Preloader ID, uses Termux's libusb shared library, delays backend initialization, handles backend failures, and retries USB scanning without a device-class filter when needed. |
| `mtkclient/Library/DA/mtk_da_handler.py` | Treats both `ImportError` and `OSError` as unavailable optional FUSE support. |
| `mtkclient/Library/Filesystem/mtkdafs.py` | Provides the existing fallback filesystem implementation when FUSE cannot be imported. |

The Android sysfs pre-check currently targets `0e8d:2000`. Other Preloader/BROM IDs may require additional adaptation.

## Apply the overlay

The overlay is intended to be copied onto a separate upstream MTKClient checkout. Keep the two repositories separate.

First, install the basic Termux packages:

```sh
pkg update
pkg install git python libusb
```

From a directory where you want both repositories:

```sh
git clone https://github.com/bkerler/mtkclient.git
git clone https://github.com/zeng133/MTKClient-Termux.git

# Copy the compatibility files into the matching upstream paths.
cp -a MTKClient-Termux/mtkclient/. mtkclient/mtkclient/
```

Then follow the upstream MTKClient instructions to install its Python dependencies and set up your Python environment. On Android, use Termux; root access may be required for direct Preloader/BROM USB access. This overlay does not replace the upstream installation guide.

Example command used in the validated environment:

```sh
su -c 'cd /data/data/com.termux/files/home/mtkclient && /data/data/com.termux/files/home/mtk-venv/bin/python -u mtk.py printgpt'
```

Adjust the checkout and virtual-environment paths to match your setup. The command above is an example from the tested device, not a universal path.

## Validation notes and limitations

- Python syntax compilation passed for all four adapted modules.
- `git diff --check` passed.
- On the tested ARM64 Android 17 device, MTKClient connected to the MT6580 Preloader, completed Legacy DA Stage1 and Stage2, and read the eMMC GPT successfully.
- The FUSE changes prevent import-time failures when FUSE is unavailable. **FUSE mounting itself has not been tested** and is not claimed to work.
- ARMv7/32-bit compatibility is not a target of this repository's current validation.
- No formatting, partition-writing, erase, or flashing operation is implied by the GPT-read validation.

## Upstream and license

- Upstream project: [bkerler/mtkclient](https://github.com/bkerler/mtkclient)
- This overlay contains code derived from the GPLv3-licensed upstream project. See [LICENSE](LICENSE); retain the original copyright and license notices when redistributing.
