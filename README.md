<p align="center">
  <img src="assets/logo.png" width="220" alt="BuildIso logo">
</p>

<h1 align="center">BuildIso</h1>

<p align="center">
  A cross-platform C# / .NET CLI tool to build standard and bootable ISO 9660 / El Torito disk images directly from a local folder — with zero external native dependencies.
</p>

<p align="center">
  <a href="https://github.com/BuildIso/BuildIso/releases"><img src="https://img.shields.io/github/v/release/BuildIso/BuildIso" alt="Release"></a>
  <img src="https://img.shields.io/github/downloads/BuildIso/BuildIso/total" alt="Downloads">
  <img src="https://img.shields.io/github/license/BuildIso/BuildIso" alt="License">
  <img src="https://img.shields.io/github/last-commit/BuildIso/BuildIso" alt="Last commit">
  <img src="https://img.shields.io/badge/Built%20with-C%23%20%2F%20.NET-512BD4" alt="Built with C# / .NET">
  <img src="https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux%20%7C%20macOS-informational" alt="Platforms">
  <img src="https://img.shields.io/badge/Independently-developed" alt="Independently developed">
  <a href="https://discord.gg/QKsaVPp9GM"><img src="https://img.shields.io/badge/Discord-Join-5865F2" alt="Discord"></a>
</p>

<p align="center">
  <img width="640" alt="BuildIso demo" src="https://github.com/user-attachments/assets/94b36683-cd5e-4fd8-bb20-7890fe9a1ef2" />
</p>

<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#quickstart">Quickstart</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#common-workflows">Common Workflows</a> ·
  <a href="#cli-reference">CLI Reference</a> ·
  <a href="#plugins-and-security">Security</a>
</p>

---

## Why BuildIso?

Building a bootable ISO image usually means installing and configuring platform-specific tools like `mkisofs`, `xorriso`, or `oscdimg`, then juggling different flags across Windows, Linux, and macOS.

**BuildIso removes that friction.** It ships as a single self-contained executable with the .NET runtime bundled in, and handles the full workflow from folder layout to boot testing and hash verification.

- **Zero native dependencies** — no `mkisofs`, `xorriso`, `oscdimg`, or separate .NET runtime to install.
- **Cross-platform** — runs on Windows x64, Linux x64, and macOS (ARM64/x64).
- **BIOS and UEFI bootable** — El Torito (No-Emulation) support with configurable boot priority and Secure Boot readiness checks.
- **Built for OSDev and CI/CD** — reproducible builds, SHA-256 manifests, deep verification, JSON/JUnit/SARIF/HTML reports, and explicit exit codes.
- **Built-in inspection and testing** — inspect boot catalogs, compare two ISOs, verify manifests, or boot the image directly in QEMU.

---

## Table of Contents

- [Why BuildIso?](#why-buildiso)
- [At a Glance](#at-a-glance)
- [Installation](#installation)
- [Quickstart](#quickstart)
- [Screenshots](#screenshots)
- [Common Workflows](#common-workflows)
- [CLI Reference](#cli-reference)
- [Exit Codes](#exit-codes)
- [Plugins and Security](#plugins-and-security)
- [Checksums](#checksums)
- [Contributing](#contributing)
- [Support and Community](#support-and-community)
- [License](#license)

---

## At a Glance

| Capability | Details |
| :--- | :--- |
| **Formats** | Standard and bootable ISO 9660 / El Torito (No-Emulation) |
| **Boot modes** | BIOS, UEFI, dual BIOS+UEFI with configurable priority |
| **Bootloader requirement** | Valid 512-byte or 2048-byte `boot.bin` |
| **Reproducibility** | Timestamp normalization (`--reproducible`, `--source-date-epoch`) |
| **Verification** | SHA-256 manifest, deep source-to-ISO check, expected hash assertion |
| **Testing** | Built-in QEMU boot test (`--boot-test`) with OVMF support for UEFI |
| **Inspection** | `--inspect`, `--compare`, `--verify-iso` |
| **Reporting** | Console, log file, `json`, `junit`, `sarif`, and `html` reports |
| **Extensibility** | Plugin loading with optional SHA-256 hash pinning |
| **Distribution** | Single self-contained executable (no installer required) |

---

## Installation

### Windows (winget)

```powershell
winget install BuildIso.BuildIso
```

> **Note:** `BuildIso.BuildIso` is the only official winget package (Windows only).

### Windows (Standalone Executable)

Download the latest `win-x64` executable from the [Releases](https://github.com/BuildIso/BuildIso/releases) page and place it in your project folder or on your `PATH`.

### Linux x64

Download `BuildIso_linux-x64` from the [Releases](https://github.com/BuildIso/BuildIso/releases) page, make it executable, and run it:

```bash
cd YourFolderWhereBuildIso_linux-x64Is
chmod +x BuildIso_linux-x64
./BuildIso_linux-x64
```

### macOS (ARM64 / x64)

Download the corresponding macOS binary from the [Releases](https://github.com/BuildIso/BuildIso/releases) page, grant execute permissions with `chmod +x`, and run it from your terminal.

---

## Quickstart

Make sure you have a valid 512-byte or 2048-byte bootloader (`boot.bin`) and a directory containing the files you want inside the ISO.

### Build a bootable ISO (Windows)

```cmd
BuildIso.exe -p "C:\MyOS" -b "C:\MyOS\boot" -i "C:\MyOS\iso_root" -o "C:\MyOS\output.iso" -V "MYOS" --verbose
```

This reads the bootloader from `C:\MyOS\boot`, packages `C:\MyOS\iso_root`, and writes `C:\MyOS\output.iso` with the volume identifier `MYOS`.

### Initialize a project directory

```bash
BuildIso init -p ./MyOS
```

For full documentation and step-by-step guides, see the [official documentation](https://docs.buildiso.com/answer/3).

---

## Screenshots

<p align="center">
  <img width="348" height="326" alt="BuildIso Demo" src="https://github.com/BuildIso/BuildIso/blob/54be1d0874df2c839eb47ead883928c07d3ae784/assets/demo.mp4" />
<p align="center">
  <img width="348" height="326" alt="BuildIso output" src="https://github.com/user-attachments/assets/e2b30e2d-5161-475f-86de-9e21e614b088" />
  <img width="400" alt="BuildIso CLI options" src="https://github.com/user-attachments/assets/fc2c3514-7346-4724-a7a8-91daf0a59430" />
</p>

---

## Common Workflows

The examples below illustrate how BuildIso flags combine for typical OSDev and CI/CD tasks.

### 1. UEFI + BIOS Dual Boot with QEMU Test

```bash
BuildIso -p ./MyOS --uefi --boot-priority uefi --boot-test --ovmf /path/to/OVMF.fd --boot-test-timeout 20
```

Embeds the UEFI image alongside the BIOS image, sets UEFI as the first El Torito entry, and launches QEMU to verify the resulting ISO boots.

### 2. Reproducible CI/CD Build with Verification

```bash
BuildIso -p ./MyOS --profile ci --reproducible --manifest --deep-verify --strict --report-format junit --json-report build-report.xml
```

Normalizes timestamps for byte-identical output, writes `MANIFEST.SHA256SUMS`, verifies the ISO content against the hashed source files, treats warnings as errors, and exports a report.

### 3. Dry-Run and Preflight Checks

```bash
BuildIso -p ./MyOS --check
BuildIso -p ./MyOS --dry-run
```

Validate your project structure and simulate the ISO layout in memory without writing anything to disk.

### 4. Inspect, Compare, and Verify Existing ISOs

```bash
BuildIso --inspect output.iso
BuildIso --compare old.iso new.iso
BuildIso --verify-iso output.iso
```

---

## CLI Reference

Version: `BuildIso 2027.3`

```text
Usage:
  BuildIso [options]
  BuildIso init [-p <dir>]
  BuildIso --inspect <iso>
  BuildIso --verify-iso <iso>
  BuildIso help | version

Boolean options accept an optional value, for example --manifest=false.
Relative paths are resolved against the project directory.

Paths:
  -p, --project <dir>          Project directory (default: current directory)
  -b, --boot <dir>             Directory holding boot.bin and efiboot.img (default: <project>/boot)
  -i, --iso <dir>              Directory whose content goes into the ISO (default: <project>/iso)
  -o, --output <file>          Output ISO file (default: <project>/<project name>.iso)
  -V, --volume-id <id>         Volume identifier (default: project name)
      --config <file>          JSON configuration file (default: <project>/buildiso.json when present)
      --profile <name>         development, release, reproducible or ci

Boot:
      --uefi                   Embed the UEFI image next to the BIOS image
      --uefi-only              UEFI boot only
      --bios-only              BIOS boot only
      --boot-priority <p>      auto, uefi or bios (first El Torito entry)
      --secureboot             Check Secure Boot readiness of EFI/BOOT/BOOTX64.EFI
      --allow-unknown-boot     Continue when boot.bin is not recognized
      --boot-test              Boot the result in QEMU after the build
      --qemu <path>            Path to qemu-system-x86_64
      --ovmf <path>            OVMF firmware image for the UEFI boot test
      --boot-test-timeout <s>  Seconds to keep the virtual machine running (default: 20)

Verification and output:
      --manifest               Write MANIFEST.SHA256SUMS next to the ISO
      --deep-verify            Compare the ISO content with the hashed source files
      --expect-sha256 <hex>    Fail when the ISO hash differs from this value
      --reproducible           Normalize timestamps for byte-identical output
      --source-date-epoch <n>  Unix time used by --reproducible (default: SOURCE_DATE_EPOCH)
      --no-overwrite           Fail when the output file already exists
      --keep-backup            Keep the previous ISO as .bak after a successful build
      --cache <file>           Hash cache file (default: <project>/.buildiso.cache.json)

Modes:
      --check                  Run preflight checks only
      --dry-run                Simulate the ISO layout in memory without writing it
      --strict                 Treat logged warnings as a failure
      --fix-safe               Apply safe fixes such as creating the output directory

Content selection:
      --include <glob>         Only add matching files (repeatable)
      --exclude <glob>         Skip matching files and directories (repeatable)
      --collision-policy <p>   rename, fail or skip when ISO names collide

Limits:
      --max-size <MB>          Maximum ISO size
      --max-file-size <MB>     Maximum size of a single file
      --max-files <n>          Maximum number of files
      --max-depth <n>          Maximum directory depth
      --timeout <s>            Abort the build after this many seconds
      --threads <n>          Hashing threads (1 to 64)

Plugins:
  -Pu, --plugin <name>         Allow a plugin by type name (repeatable)
      --plugin-hash <Name=sha256>  Pin a plugin assembly hash (repeatable)
      --require-plugin-hash    Refuse plugins without a hash pin
      --plugin-strict          Fail the build when a plugin fails
      --plugin-timeout <s>     Per-call plugin timeout (default: 30)
      --plugins-off            Do not load any plugin

Console and reports:
      --silent                 Suppress console output
      --verbose                Show informational messages
      --no-prompt              Never ask questions
      --no-spinner             Hide the spinner
      --no-progress          Hide progress output
      --no-log                 Do not write the log file
      --log <file>             Log file (default: <project>/buildiso.log)
      --json-report <file>     Write a build report
      --report-format <f>      json, junit, sarif or html

Inspection:
      --inspect <iso>          Print the structure and boot catalog of an ISO
      --compare <iso1> <iso2>  Compare file paths, sizes and SHA-256 hashes
      --verify-iso <iso>       Verify an ISO and its manifest when present
```

---

## Exit Codes

BuildIso returns predictable exit codes for scripting and CI/CD pipelines:

| Code | Meaning |
| :--- | :--- |
| `0` | Success |
| `1` | General error |
| `2` | Invalid arguments |
| `3` | Preflight failed |
| `4` | Validation failed |
| `5` | Cancelled |
| `6` | Boot test failed |

---

## Plugins and Security

Third-party plugins are loaded as DLLs and run with your user permissions. Only load plugins from sources you trust.

To harden builds that use plugins, pin their assembly hashes or disable plugins altogether:

- `--plugin-hash <Name=sha256>` — allow only a plugin matching the specified SHA-256 hash.
- `--require-plugin-hash` — refuse to load any plugin without a hash pin.
- `--plugins-off` — disable plugin loading completely.

---

## Checksums

Always verify downloaded binaries against the official checksums:

- **v2027.3 (`win-x64`):** `sha256:f77eab1092a39a55845ffc478fb2794f63ec22279c43655748ddc9a63a10b7d2`

---

## Contributing

Contributions, bug reports, and feature ideas are welcome.

1. **Report a bug:** Open a GitHub issue with your OS, BuildIso version, the command you ran, and the error output or log file.
2. **Suggest a feature:** Start a GitHub discussion or open an issue describing the use case before writing code.
3. **Submit a pull request:** Fork the repository, create a branch for your change, and keep pull requests focused and easy to review.

You can also reach out directly at `BuildIso@proton.me` or on Discord.

---

## Support and Community

- **Website:** [buildiso.com](https://buildiso.com/)
- **Documentation:** [docs.buildiso.com](https://docs.buildiso.com)
- **Discord:** [discord.gg/QKsaVPp9GM](https://discord.gg/QKsaVPp9GM)
- **Donations:** [srcfrcg.itch.io/buildiso](https://srcfrcg.itch.io/buildiso)
- **Contact:** `BuildIso@proton.me`

---

## License

This project is licensed under the MIT License.