# Manipulation & Executable Verification Guide (`BuildIso.exe`)

This document provides an exhaustive, practical, and security-focused reference for verifying, handling, executing, and troubleshooting **`BuildIso.exe`** on Windows. It expands on the core guidance from the project maintainers regarding executable safety, privilege boundaries, official distribution channels, mirrors, integrity checks, and operational workflows.

---

## Table of Contents

1. [Knowing if the `.exe` is Legitimate](#knowing-if-the-exe-is-legitimate)
2. [Is the `.exe` File in This Repository Legitimate?](#is-the-exe-file-in-this-repository-legitimate)
3. [Official Distribution Channels & Mirrors](#official-distribution-channels--mirrors)
4. [Security Architecture & Threat Model](#security-architecture--threat-model)
5. [Administrator Rights vs. Non-Protected Working Directories](#administrator-rights-vs-non-protected-working-directories)
6. [Step-by-Step Verification Checklist Before Execution](#step-by-step-verification-checklist-before-execution)
7. [Safe Execution Workflows & Automation Examples](#safe-execution-workflows--automation-examples)
8. [Antivirus, SmartScreen, and False Positives](#antivirus-smartscreen-and-false-positives)
9. [Incident Response & Reporting Unofficial Builds](#incident-response--reporting-unofficial-builds)
10. [FAQ](#faq)

---

## Knowing if the `.exe` is Legitimate

No, when you run a `.exe`, it is still not recommended to run unknown executables, because there is no protection when running them except for antivirus programs that detect threats in real time.

From a systems perspective, a Portable Executable (PE / `.exe`) file is simply machine instructions and metadata that the Windows loader maps into memory and executes under the caller's security context. Unlike sandboxed browser scripts or managed scripts with strict runtime permission prompts, a native or single-file `.exe`:

* **Does not self-audit provenance at runtime:** The operating system will not automatically verify whether a build matches the maintainer's intent unless specific OS controls (such as AppLocker, WDAC, or code-signing policies) are explicitly enforced.
* **Relies heavily on real-time endpoint defense:** Real-time antivirus/EDR engines monitor behavioral heuristics (process injection, unauthorized registry writes, network beaconing, suspicious file drops), but heuristics can miss zero-day tampering or trigger false positives on legitimate CLI/disk utilities.
* **Can inherit user-level access to sensitive data:** Any file your user account can read or modify (SSH keys, browser profiles, tokens, source repositories) is potentially reachable if a binary is trojanized.

Therefore, **source verification and channel hygiene** are mandatory before you ever double-click or invoke `BuildIso.exe` from a terminal.

---

## Is the `.exe` File in This Repository Legitimate?

Even I, as a developer and director of this project, do not recommend launching it with administrator rights, even though it usually has no consequences, except in cases where you are in protected folders of your projects. In that case, you have two options:

* **Option A):** Move your working folder containing `BuildIso.exe` to a non-protected folder, for example: `C:\YourOS`
* **Option B):** Run it with administrator rights (not recommended because it has not been tested).

When you launch or download the executable `BuildIso.exe`, make sure the link is indeed:

* `https://github.com/BuildIso/BuildIso` (active)
* or `https://github.com/htmluser-hub/BuildIso` (archived).

The only official BuildIso site is `https://buildiso.com`.  
Official of the version Pro of BuildIso Pro: `https://srcfrcg.itch.io/buildisopro`.

### Key Authenticity Rules

* **Never trust re-uploaded binaries** from third-party file hosts, Discord attachments, Telegram channels, or cloned GitHub organizations.
* **Check exact spelling and domains:** Typosquatting on GitHub handles, itch.io slugs, or custom domains is a common distribution vector.
* **Treat elevation as an exception, not a habit:** Running as Administrator is explicitly untested for `BuildIso.exe` and expands the blast radius of any mistake or compromise.

---

## Official Distribution Channels & Mirrors

Use the table below to cross-check every URL you encounter before downloading or sharing `BuildIso` artifacts:

| Channel / Artifact | URL | Status / Notes |
| :--- | :--- | :--- |
| Primary Repository | `https://github.com/BuildIso/BuildIso` | Active repository |
| Official Website | `https://buildiso.com` | Only official BuildIso site |
| BuildIso Pro | `https://srcfrcg.itch.io/buildisopro` | Official page for BuildIso Pro |
| Repository Mirror | `https://github.com/htmluser-hub/BuildIso` | Archived and inactive mirror |
| Standard Edition Mirror | `https://srcfrcg.itch.io/buildiso` | Mirror listed on version `2026.1` |

### Channel Hygiene Practices

1. **Bookmark canonical URLs** rather than navigating via search ads or forwarded links.
2. **Compare release tags and dates** across the active repository and mirrors when troubleshooting version mismatches.
3. **Prefer source inspection or reproducible workflows** when validating builds for sensitive environments.

---

## Security Architecture & Threat Model

When manipulating bootable ISO images (ISO 9660 / El Torito) and working with single-file C#/.NET CLI utilities, your threat model should cover:

* **Supply-chain substitution:** An attacker replaces `BuildIso.exe` in a redistributed archive while keeping the README and documentation intact.
* **Path traversal & symlink/junction abuse:** Crafting or extracting image trees inside privileged directories can cause unintended overwrites.
* **Over-privileged execution:** Launching an untested CLI tool with `runas /user:Administrator` removes standard user-mode guardrails on system paths.
* **Local AV interference:** Real-time scanners may lock newly generated `.iso` files or quarantine single-file bundles during extraction.

---

## Administrator Rights vs. Non-Protected Working Directories

### Why Option A (`C:\YourOS`) Is Strongly Preferred

* **Least privilege:** `BuildIso.exe` runs under your standard user token.
* **Predictable I/O:** Avoids UAC virtualization quirks, ACL denials, and accidental writes inside `Program Files`, `Windows`, or locked IDE/repo subfolders.
* **Cleaner artifact isolation:** Keeps source trees, temporary staging directories, and output ISOs separated.

### When Option B (Administrator Rights) Might Be Considered—and Why It's Risky

* **Not recommended / untested:** The maintainer explicitly notes that running with administrator rights has not been tested.
* **Higher blast radius:** A bug in path handling or cleanup affects system-wide locations rather than a single folder.
* **If you must isolate it:** Document the exact reason, restrict the session to a dedicated VM or disposable test environment, and close the elevated shell immediately after.

---

## Step-by-Step Verification Checklist Before Execution

1. **Confirm the source URL** matches one of the official links above (`github.com/BuildIso/BuildIso`, `buildiso.com`, `srcfrcg.itch.io/buildisopro`, or the documented mirrors `github.com/htmluser-hub/BuildIso` / `srcfrcg.itch.io/buildiso`).
2. **Inspect file properties** in Windows Explorer (`Right-click` → `Properties`) to verify size, extension (`.exe`, not `.exe.lnk` or `.scr`), and absence of unexpected double extensions.
3. **Check Mark-of-the-Web (MOTW)** if downloaded via browser; unblock only after confirming provenance.
4. **Compute and record hashes** (e.g., SHA-256) prior to moving the binary across machines or archiving it in internal toolboxes.
5. **Stage in a non-protected directory** (such as `C:\YourOS`) rather than a restricted folder.
6. **Run a dry/help check** (`BuildIso.exe --help` or version check) before pointing it at production inputs.

---

## Safe Execution Workflows & Automation Examples

### PowerShell: Verify File Presence & Compute SHA-256

```powershell
$targetDir = "C:\YourOS"
$exePath   = Join-Path $targetDir "BuildIso.exe"

if (-not (Test-Path -LiteralPath $exePath)) {
    throw "BuildIso.exe not found at $exePath"
}

Get-FileHash -LiteralPath $exePath -Algorithm SHA256 | Format-List
```

### PowerShell: Check Zone.Identifier (Download Origin Metadata)

```powershell
$exePath = "C:\YourOS\BuildIso.exe"
if (Test-Path -LiteralPath "$exePath`:Zone.Identifier") {
    Get-Content -LiteralPath "$exePath`:Zone.Identifier"
} else {
    Write-Output "No Zone.Identifier alternate data stream present."
}
```

### Command Prompt: Non-Elevated Working Directory Pattern

```cmd
mkdir C:\YourOS\work\out
cd /d C:\YourOS\work
BuildIso.exe --help
```

### Git / Repository Hygiene Note

Avoid committing compiled `BuildIso.exe` binaries directly into source folders if your release workflow publishes artifacts via GitHub Releases or official distribution pages—keeping binaries out of routine source commits reduces confusion over which build is authoritative.

---

## Antivirus, SmartScreen, and False Positives

* **Why real-time AV is the baseline:** Because raw `.exe` execution has no built-in semantic sandbox on standard Windows installs, real-time protection remains your last line of defense against tampered binaries.
* **Handling SmartScreen warnings:** Unsigned or newly released single-file CLI tools frequently trigger reputation prompts. Do not bypass warnings on unverified third-party downloads.
* **Submitting false positives:** If you verified the artifact came from an official channel and your AV flags it, submit a sample/report to your security vendor rather than disabling protection globally.

---

## Incident Response & Reporting Unofficial Builds

If you encounter a modified binary, a lookalike domain, or unauthorized distribution:

1. **Stop execution immediately** and disconnect the affected machine from sensitive networks if suspicious behavior occurred.
2. **Preserve evidence** (URL, screenshot, hash, timestamp) without redistributing the suspicious file.
3. **Report to the official BuildIso Team** using the project's contact channels (`report@buildiso.com`, as documented in the project's governance/conduct files).
4. **Rotate credentials and audit** if an unverified executable was run with elevated privileges.

---

## FAQ

**Q: Is running `BuildIso.exe` safe just because it's a CLI tool?**  
A: No. CLI tools execute with the same OS privileges as GUI executables. Always verify the source URL and rely on real-time antivirus protection.

**Q: Which repository should I use first?**  
A: Use the active repository (`https://github.com/BuildIso/BuildIso`) or the official site (`https://buildiso.com`). `https://github.com/htmluser-hub/BuildIso` is archived and inactive.

**Q: What if my project folder is locked or protected?**  
A: Prefer **Option A**—moving your working folder with `BuildIso.exe` to a non-protected path such as `C:\YourOS`. **Option B** (administrator rights) is explicitly not recommended because it is untested.

**Q: Where is BuildIso Pro officially listed?**  
A: At `https://srcfrcg.itch.io/buildisopro`.