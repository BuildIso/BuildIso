<p align="center">
  <img src="assets/logo.png" width="250">
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/BuildIso/BuildIso">
  <img src="https://img.shields.io/github/stars/BuildIso/BuildIso?style=social">
  <img src="https://img.shields.io/github/downloads/BuildIso/BuildIso/total">
    <img src="https://img.shields.io/github/license/BuildIso/BuildIso">
  <img src="https://img.shields.io/badge/Solo%20dev-100%25">
  <img src="https://img.shields.io/github/contributors/BuildIso/BuildIso">
  <img src="https://img.shields.io/badge/Site-buildiso.com-yellow">
  <img src="https://img.shields.io/github/created-at/htmluser-hub/BuildIso">
  <img src="https://img.shields.io/github/last-commit/BuildIso/BuildIso">
</p>


---
<a href="https://docs.buildiso.com/forum/AqER8_An">Why BuildIso changed the created_at in github.com/BuildIso/BuildIso?</a>

# Description
BuildIso is a cross-platform C# / .NET command-line (CLI) tool to create standard and bootable ISO 9660 / El Torito disk images directly from a local folder.
BuildIso runs on Windows x64, Linux x64, and macOS ARM64/x64 without external native dependencies like `mkisofs`, `xorriso`, or `oscdimg`. It supports custom volume labels, BIOS/UEFI boot images, and automated CI/CD.

## Big news
### 3,700 downloads! v2027.4 coming soon (every time big major updates) in few days! Tell me your suggestions at BuildIso@proton.me! (LBA is now here in v2027.2!)
To avoid any confusion. Please say "BuildIso the ISO generator" when referring to the ISO generator, and "BuildIsoOrg" when referring to the GitHub organization. Generally, saying "BuildIso" refers to the GitHub organization and its website, not just the ISO generator. 
Official Discord: https://discord.gg/QKsaVPp9GM

# BuildIso
No way! Iso generator?
# BuildIso – A Powerful ISO Builder for OSDev
<img width="426" height="240" alt="BuildIsoDemo" src="https://github.com/user-attachments/assets/94b36683-cd5e-4fd8-bb20-7890fe9a1ef2" />

**BuildIso** is a powerful ISO Generator.  
It includes a large CLI options like
```
BuildIso 2027.3

Usage:
  BuildIso [options]
  BuildIso init [-p <dir>]
  BuildIso --inspect <iso>
  BuildIso --verify-iso <iso>
  BuildIso help | version

Boolean options accept an optional value, for example --manifest=false.
Relative paths are resolved against the project directory.

Paths:
  -p, --project <dir>        Project directory (default: current directory)
  -b, --boot <dir>           Directory holding boot.bin and efiboot.img (default: <project>/boot)
  -i, --iso <dir>            Directory whose content goes into the ISO (default: <project>/iso)
  -o, --output <file>        Output ISO file (default: <project>/<project name>.iso)
  -V, --volume-id <id>       Volume identifier (default: project name)
      --config <file>        JSON configuration file (default: <project>/buildiso.json when present)
      --profile <name>       development, release, reproducible or ci

Boot:
      --uefi                 Embed the UEFI image next to the BIOS image
      --uefi-only            UEFI boot only
      --bios-only            BIOS boot only
      --boot-priority <p>    auto, uefi or bios (first El Torito entry)
      --secureboot           Check Secure Boot readiness of EFI/BOOT/BOOTX64.EFI
      --allow-unknown-boot   Continue when boot.bin is not recognized
      --boot-test            Boot the result in QEMU after the build
      --qemu <path>          Path to qemu-system-x86_64
      --ovmf <path>          OVMF firmware image for the UEFI boot test
      --boot-test-timeout <s>  Seconds to keep the virtual machine running (default: 20)

Verification and output:
      --manifest             Write MANIFEST.SHA256SUMS next to the ISO
      --deep-verify          Compare the ISO content with the hashed source files
      --expect-sha256 <hex>  Fail when the ISO hash differs from this value
      --reproducible         Normalize timestamps for byte-identical output
      --source-date-epoch <n>  Unix time used by --reproducible (default: SOURCE_DATE_EPOCH)
      --no-overwrite         Fail when the output file already exists
      --keep-backup          Keep the previous ISO as .bak after a successful build
      --cache <file>         Hash cache file (default: <project>/.buildiso.cache.json)

Modes:
      --check                Run preflight checks only
      --dry-run              Simulate the ISO layout in memory without writing it
      --strict               Treat logged warnings as a failure
      --fix-safe             Apply safe fixes such as creating the output directory

Content selection:
      --include <glob>       Only add matching files (repeatable)
      --exclude <glob>       Skip matching files and directories (repeatable)
      --collision-policy <p> rename, fail or skip when ISO names collide

Limits:
      --max-size <MB>        Maximum ISO size
      --max-file-size <MB>   Maximum size of a single file
      --max-files <n>        Maximum number of files
      --max-depth <n>        Maximum directory depth
      --timeout <s>          Abort the build after this many seconds
      --threads <n>          Hashing threads (1 to 64)

Plugins:
  -Pu, --plugin <name>       Allow a plugin by type name (repeatable)
      --plugin-hash <Name=sha256>  Pin a plugin assembly hash (repeatable)
      --require-plugin-hash  Refuse plugins without a hash pin
      --plugin-strict        Fail the build when a plugin fails
      --plugin-timeout <s>   Per-call plugin timeout (default: 30)
      --plugins-off          Do not load any plugin

Console and reports:
      --silent               Suppress console output
      --verbose              Show informational messages
      --no-prompt            Never ask questions
      --no-spinner           Hide the spinner
      --no-progress          Hide progress output
      --no-log               Do not write the log file
      --log <file>           Log file (default: <project>/buildiso.log)
      --json-report <file>   Write a build report
      --report-format <f>    json, junit, sarif or html

Inspection:
      --inspect <iso>        Print the structure and boot catalog of an ISO
      --compare <iso1> <iso2> Compare file paths, sizes and SHA-256 hashes
      --verify-iso <iso>     Verify an ISO and its manifest when present

Exit codes:
  0 success, 1 error, 2 invalid arguments, 3 preflight failed,
  4 validation failed, 5 cancelled, 6 boot test failed
```



| Have | Yes | No |
|:-------|:------:|-------:|
| Plugins      | *      |       |
| Logs     | *     |      |
| Verbose     | *     |      |
| Boot Test     | *     |      |
| UEFI     | *     |      |
| BIOS     | *     |      |
| Silent     | *     |      |



No installers.  
Just one `executable` dropped into your project folder.

<img width="348" height="326" alt="image" src="https://github.com/user-attachments/assets/e2b30e2d-5161-475f-86de-9e21e614b088" />
<img width="400" alt="BuildIso options" src="https://github.com/user-attachments/assets/fc2c3514-7346-4724-a7a8-91daf0a59430">

---

## Features

- **Portable** – one single executable  
- **Bootable ISO generation** (El Torito, No‑Emulation)  
- **Works with any OSDev project structure**  
- **Large CLI options**
- **Plugins**

---

## Project structure

What do you want, with -p and -b (see BuildIso options)

---

## How It Works

BuildIso:

1. Open cmd.exe
2. Type ``BuildIso.exe -p "C:\MyOS" -b "C:\MyOS\boot" -i "C:\MyOS\iso_root" -o "C:\MyOS\output.iso" -V "MYOS" --verbose``
3. BuildIso generate a .iso named:

output.iso


in the project.

---

## Requirements
 
- A valid 512‑byte or 2048-byte bootloader (`boot.bin`)  
- BuildIso.exe
- You don't need .NET runtime because BuildIso include one directly
- BuildIso can run on very low-entry computers

---

## License

MIT License.  
Feel free to modify, fork, and improve.

---

## Credits

Created by **htmluser-hub, srcfrcg, BuildIso**, with guidance and support from Claude.  
Designed to be simple, portable, and OSDev‑friendly. (solo dev)

---

## Support

For support me you can donate : **https://srcfrcg.itch.io/buildiso**

---

## Next update:

Coming soon.
Planned improvements and enhancements coming soon.

---

## Contact

BuildIso@proton.me or report@buildiso.com for 'not-good' contents.

---

## Web

[BuildIso.com](https://buildiso.com/) What is this? It's a website where you can browse and learn more. If you have any suggestions, feel free to contact me via email or share them in the discussions or issues. This site is ~~in beta~~ finish. Enjoy!

---

## SHA256 Checksum

The official SHA256 hash of the v2027.3 win64 executable (as verified on GitHub) is: sha256:f77eab1092a39a55845ffc478fb2794f63ec22279c43655748ddc9a63a10b7d2 This checksum corresponds to the BuildIso v2027.3 win64 release file.

---

## BuildIso Pro

BuildIso Pro adds advanced features for power users.
BuildIsoPro.exe is now available it costs 4.99€ EUR Link :
https://srcfrcg.itch.io/buildisopro
BuildIso Pro is license MIT

---

## Websites:

Official websites is buildiso.com, api.buildiso.com and docs.buildiso.com and install.buildiso.com and lcrawl.buildiso.com and community.buildiso.com.

---

## How to contribute

To contribute please write a issue or a discussion or a mail.

---

## Winget

> [!IMPORTANT]
> BuildIso is now in winget, type ```winget install BuildIso.BuildIso``` in your PowerShell and enjoy.

> [!WARNING]
> The official package and the only is BuildIso.BuildIso and only for Windows

---

## How to use BuildIso?

Answered in [docs answer 3](https://docs.buildiso.com/answer/3)

---

## Note plugins

Note: the plugins executed by you can contain malwares please execute dll with total confidence
