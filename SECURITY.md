# Security Policy

This document outlines the security policy, supported versions, official distribution channels, integrity verification steps, and vulnerability disclosure process for **BuildIso**.

---

## Supported Versions

Security updates apply only to the latest stable release of BuildIso. Older versions may not receive patches, fixes, or investigations unless an issue is critical and reproducible.

| Version | Supported |
| :--- | :--- |
| `v2027.3` (latest) | Yes |
| `v2026.2` and older | No |

---

## Scope of This Document

This Security Policy is intended primarily for **developers, contributors, and security researchers**, not general end-users. It covers:

* How to report vulnerabilities privately
* How security reports are triaged and handled
* Expectations for responsible disclosure
* Verification of official distribution sources
* Integrity verification (SHA-256) for distributed binaries

For step-by-step instructions on handling `BuildIso.exe`, safe working directories, and Windows-specific execution notes, see `(https://github.com/BuildIso/BuildIso/blob/main/MANIPULATION.md)[MANIPULATION.md]`.

---

## Reporting a Vulnerability

If you discover a security vulnerability in BuildIso, please follow **responsible disclosure**:

1. **Do not open a public GitHub issue**, pull request, or discussion.
2. **Report the issue privately** via:
   * **Email:** `report@buildiso.com`
   * **GitHub:** (https://github.com/BuildIso/BuildIso/security/advisories/new)[Private security advisory].

### Information to Include

To help us investigate efficiently, please include:

* A clear description of the vulnerability and affected component
* Step-by-step instructions or a minimal proof of concept to reproduce the issue
* Affected version(s) and operating system / architecture (e.g., `win-x64`, `linux-x64`, `osx-arm64`)
* Potential impact (e.g., arbitrary file write, path traversal, privilege escalation, malformed ISO parsing)
* Any suggested mitigation or patch, if available

---

## Handling of Security Issues

When a vulnerability report is received:

1. **Acknowledgment:** The maintainer will acknowledge the report as soon as possible (typically within a few days).
2. **Private Investigation:** The issue is reproduced and analyzed privately.
3. **Fix & Testing:** A patch is prepared, tested against affected scenarios, and verified not to break reproducible builds.
4. **Release:** A patched release is published via the official repository.
5. **Advisory:** A concise security note may be added to the release notes / changelog.

Security issues are **not discussed publicly** until a fix has been released and users have had a reasonable opportunity to update.

---

## Official Sources

To guarantee the authenticity of BuildIso binaries and source code, download **only** from:

| Channel | URL | Status |
| :--- | :--- | :--- |
| Active Repository | `https://github.com/BuildIso/BuildIso` | Active |
| Official Website | `https://buildiso.com` | Official |
| BuildIso Pro | `https://srcfrcg.itch.io/buildisopro` | Official |
| Mirror | `https://srcfrcg.itch.io/buildiso` | Mirror (may host older versions) |
| Archived Standard Edition Mirror | `https://github.com/htmluser-hub/BuildIso` | Archived / inactive |

Any executable or archive obtained outside these sources should be considered **untrusted**.

---

## Known Unauthorized / Blacklisted Sources

The following sources are **not affiliated with BuildIso** and must not be trusted:

* `Softonic`
* `Descargatic`
* `buildiso-crack.p....`

If you encounter a new unauthorized mirror or lookalike domain, please report it to `report@buildiso.com`.

---

## Integrity Verification (SHA-256)

Each official release provides SHA-256 checksums for its assets. Always verify the checksum of a downloaded binary **before** executing it.

Checksum for **`v2027.3` (`win64` only)**:

```text
sha256:f77eab1092a39a55845ffc478fb2794f63ec22279c43655748ddc9a63a10b7d2
```

For **`macOS x64`**, **`macOS arm64`**, and **`Linux x64`**, go to the **Releases** page on GitHub and check the `sha256` line listed next to each asset.

### Quick Verification Commands

* **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\BuildIso.exe -Algorithm SHA256
  ```
* **Linux / macOS:**
  ```bash
  sha256sum BuildIso_linux-x64
  # or on macOS:
  shasum -a 256 BuildIso_macOS-arm64
  shasum -a 256 BuildIso_macOS-x64
  ```

If the computed hash does **not** match the official release checksum, **do not run the file** and report it to the maintainer.

---

## Administrator Privileges & Unsafe Environments

BuildIso does **not** require administrator/root privileges. Running the executable with elevated privileges is discouraged unless strictly necessary for development or controlled testing.

Avoid running BuildIso from:

* Protected system directories (e.g., `C:\Windows`, `C:\Program Files`, `/usr`, `/etc`)
* Unknown or untrusted machines
* Shared environments without proper isolation

Prefer a dedicated, non-protected working directory (e.g., `C:\YourOS` on Windows).

---

## Final Notes

This Security Policy helps keep BuildIso safe, transparent, and trustworthy. By following responsible disclosure, verifying official sources, and checking SHA-256 hashes, contributors and developers help protect the integrity of the project and its users.