# MTKClient-Termux

Android/Termux connection-layer compatibility files for the upstream
[bkerler/mtkclient](https://github.com/bkerler/mtkclient) project.

This repository is **separate from the MTKClient GUI project**. It contains
only the Termux connection adaptations, not a complete copy of upstream
MTKClient.

## Included files

- `mtkclient/Library/Connection/usblib.py`
  - Defers Android libusb initialization until the MTK Preloader is visible.
  - Checks the tested Preloader USB ID `0e8d:2000` through Android sysfs.
  - Prefers Termux's `/data/data/com.termux/files/usr/lib/libusb-1.0.so`.
  - Prints Android-only USB connection and scan diagnostics.
  - Leaves Linux, macOS, and Windows backend initialization on the upstream path.
- `mtkclient/Library/Connection/seriallib.py`
  - Skips importing `serial.tools.list_ports` on Android.
  - Returns no enumerated serial ports on Android; the validated Termux path
    uses the PyUSB transport in `usblib.py`.

## Apply to an upstream checkout

These files are an overlay, not a standalone MTKClient distribution.

1. Clone the upstream project: `https://github.com/bkerler/mtkclient.git`.
2. Copy the two files from this repository to the matching paths in that
   checkout, replacing the upstream copies.
3. Install the upstream dependencies and Termux's `libusb` package.
4. Run MTKClient from Termux with the permissions required to access the USB
   device.

## Validated setup

The connection path was tested on an ARMv7 Termux environment with Python
3.14.11 and PyUSB 1.3.1, connecting to an MT6580 Preloader reported as
`0e8d:2000`.

The successful device test reached Legacy DA Stage1 and Stage2, entered DA
Stage2, read the eMMC GPT, and read the `seccfg` partition. This is a record
of the tested setup, not a guarantee for every Android device or MTK USB ID.

The current sysfs pre-check intentionally targets `0e8d:2000`; other
Preloader/BROM IDs have not been validated by this change.

## License

The code is derived from the GPLv3-licensed upstream MTKClient project.
See [LICENSE](LICENSE). Original copyright and license headers are retained.
