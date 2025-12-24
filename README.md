# Bantam Tools CI Images

Container images for CI/CD pipelines.

## Available Images

| Image | Description | Base |
|-------|-------------|------|
| `manylinux2_28-pyinstaller-py313` | Python 3.13 with PyInstaller for Linux builds | manylinux_2_28 |

## Usage

Images are published to GitHub Container Registry:

```yaml
# x86_64
container: ghcr.io/bantamtools/manylinux2_28-pyinstaller-py313:x86_64

# ARM64
container: ghcr.io/bantamtools/manylinux2_28-pyinstaller-py313:arm64
```

## Building Locally

```bash
cd images/manylinux2_28-pyinstaller-py313/x86_64
docker build -t manylinux2_28-pyinstaller-py313:x86_64 .
```
