# manylinux2_28-pyinstaller-py313

Container image for building portable Linux executables with PyInstaller.

## Features

- Based on manylinux_2_28 (glibc 2.28) for broad Linux distribution compatibility
- Python 3.13 built with `--enable-shared` (required by PyInstaller)
- Pre-installed Python packages to reduce CI build time

## Architectures

- `x86_64` - For standard Linux runners
- `arm64` - For ARM-based Linux runners

## Pre-installed Packages

### System
- openssh-clients, zip, git

### Python
- pyinstaller, pyinstaller-hooks-contrib
- lxml, pyclipper (compiled extensions)
- plotink, ink-extensions
- requests, urllib3, certifi, idna, chardet, charset-normalizer
- packaging, pyserial, tqdm
- cython, scikit-build-core

## Compatibility

Executables built with this image are compatible with:
- RHEL/CentOS 8+
- Ubuntu 20.04+
- Debian 10+
- Other distributions with glibc 2.28+
