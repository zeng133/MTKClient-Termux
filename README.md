# MTKClient-Termux

Android/Termux compatibility overlay for the upstream
[bkerler/mtkclient](https://github.com/bkerler/mtkclient).

This repository is separate from the MTKClient GUI project.
It contains only Android/Termux compatibility files, not a complete
copy of upstream MTKClient.

## Included files

- `mtkclient/Library/Connection/usblib.py`
  - Checks for the tested MTK Preloader USB ID `0e8d:2000` through Android sysfs.
  - Uses Termux's libusb library when available.
  - Supports USB device scanning when the device reports a non-standard
    device class.
- `mtkclient/Library/Connection/seriallib.py`
  - Skips importing `serial.tools.list_ports` on Android.
  - Returns an empty serial-port list on Android; USB communication
    uses the PyUSB transport.
- `mtkclient/Library/DA/mtk_da_handler.py`
  - Handles `ImportError` and `OSError` when the FUSE dependency is unavailable.
- `mtkclient/Library/Filesystem/mtkdafs.py`
  - Provides a fallback filesystem class when FUSE cannot be loaded.

## Apply to an upstream checkout

These files are an overlay, not a standalone MTKClient distribution.

1. Clone `https://github.com/bkerler/mtkclient.git`.
2. Copy the files to their matching paths in the upstream checkout.
3. Install the upstream Python dependencies and Termux's `libusb` package.
4. Run MTKClient with root permissions when required for USB access.

## Validated setup

Latest validation:

- Device architecture: ARM64
- Android: 17 (SDK 37)
- Termux Python: 3.14.11
- libusb: 1.0.30
- MTK target: MT6580 Preloader (`0e8d:2000`)
- USB access: root
- Successful operation: Legacy DA Stage1 and Stage2, followed by a complete eMMC GPT read.

The FUSE compatibility changes prevent module import failures when
FUSE is unavailable. FUSE mounting itself has not been validated
in this environment.

The Android sysfs pre-check intentionally targets `0e8d:2000`.
Other Preloader/BROM USB IDs have not been validated.

## License

The code is derived from the GPLv3-licensed upstream MTKClient project.
See [LICENSE](LICENSE). Original copyright and license headers are retained.
