# Third-Party Files

tinySA Better Firmware Flasher is licensed under the GNU General Public License version 3 or later ([LICENSE](LICENSE)).
The app's .exe carries the parts below. Their license texts are in [licenses](licenses).

| PART | VERSION | LICENSE | NOTICE |
|---|---|---|---|
| tinySA Better Firmware Flasher |  | GPL-3.0-or-later | Copyright © 2026 David Fisk and contributors |
| Python |  | PSF-2.0 |  |
| OpenSSL (in Python) |  | Apache-2.0 |  |
| libffi (in Python) |  | MIT | Copyright (c) 1996-2022 Anthony Green, Red Hat, Inc and others |
| zlib (in Python) |  | Zlib | (C) 1995-2022 Jean-loup Gailly and Mark Adler |
| zlib-ng (in Python) |  | Zlib | (C) 1995-2024 Jean-loup Gailly and Mark Adler |
| pywebview | 6.2.1 | BSD-3-Clause |  |
| pyserial | 3.5 | BSD-3-Clause |  |
| bottle | 0.13.5 | MIT |  |
| proxy_tools | 0.1.0 | MIT |  |
| typing_extensions | 4.16.0 | PSF-2.0 |  |
| pythonnet (Windows) | 3.2.1 | MIT |  |
| clr_loader (Windows) | 0.3.1 | MIT |  |
| cffi (Windows) | 2.1.1 | MIT |  |
| pycparser (Windows) | 3.12 | BSD-3-Clause |  |
| WebView2 SDK (Windows) |  | BSD-3-Clause |  |
| dfu-util | 0.9 | GPL-2.0-or-later | Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc. Copyright 2010-2016 Tormod Volden and Stefan Schmidt |
| libusb (in dfu-util) |  | LGPL-2.1-or-later |  |
| Zadig | 2.9 | GPL-3.0 | Copyright Pete Batard and the libwdi contributors |
| PyInstaller bootloader | 6.22.3 | GPL-2.0-or-later WITH Bootloader-exception | Copyright © 2010-2023, PyInstaller Development Team |

## Source Code of the GPL and LGPL Parts

The .exe carries dfu-util, libusb (inside dfu-util) and Zadig unmodified. Their source code, at the versions carried:

| PART | SOURCE |
|---|---|
| dfu-util 0.9, GPL-2.0-or-later | [source/dfu-util-0.9.tar.gz](source/dfu-util-0.9.tar.gz), from dfu-util.sourceforge.net |
| libusb 1.0.20, LGPL-2.1-or-later | [source/libusb-1.0.20.tar.bz2](source/libusb-1.0.20.tar.bz2), from sourceforge.net/projects/libusb |
| Zadig 2.9 (libwdi 1.5.1), GPL-3.0 | [source/libwdi-1.5.1.tar.gz](source/libwdi-1.5.1.tar.gz), tag v1.5.1 of github.com/pbatard/libwdi |

The PyInstaller bootloader is GPL-2.0-or-later with the Bootloader Exception, which allows it in the .exe without its source.
