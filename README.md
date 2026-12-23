<p align="center">
  <img src="images/ocp-logo.png" alt="Open Companion Platform logo" width="112">
</p>

<h1 align="center">Open Companion Platform</h1>
<p align="center"><strong>Bring a little personality to your Windows desktop.</strong></p>
<p align="center">Animated companions · Character customization · OCP Store · Studio tools</p>

<p align="center">
  <a href="https://github.com/opencompanionplatform/ocp-releases/releases/latest"><img alt="Latest stable release" src="https://img.shields.io/github/v/release/opencompanionplatform/ocp-releases?label=stable&color=2563eb"></a>
  <img alt="Windows x64 and ARM64" src="https://img.shields.io/badge/Windows-x64%20%7C%20ARM64-1676d2">
  <a href="https://github.com/opencompanionplatform/ocp-desktop/blob/main/LICENSE"><img alt="Apache 2.0 source license" src="https://img.shields.io/badge/source%20license-Apache--2.0-16a34a"></a>
  <img alt="Languages English and Thai" src="https://img.shields.io/badge/languages-English%20%7C%20Thai-64748b">
</p>

<p align="center">
  <a href="#download-ocp">Download for Windows</a> ·
  <a href="https://ocp-store-prd.pages.dev/">Explore the Store</a> ·
  <a href="https://github.com/opencompanionplatform/ocp-desktop">View source</a>
</p>

> **v0.1.0 — First Official Stable Release.** Released December 23, 2026, for Windows x64 and ARM64. [Read the release notes](https://github.com/opencompanionplatform/ocp-releases/releases/tag/v0.1.0).

## Download OCP

| Architecture | Recommended installer | Portable ZIP |
| :--- | :--- | :--- |
| **Windows x64** (Intel / AMD) | [Download Setup](https://github.com/opencompanionplatform/ocp-releases/releases/download/v0.1.0/ocp-windows-x86_64-0.1.0-setup.exe) | [Download ZIP](https://github.com/opencompanionplatform/ocp-releases/releases/download/v0.1.0/ocp-windows-x86_64-0.1.0.zip) |
| **Windows ARM64** (Windows on Arm) | [Download Setup](https://github.com/opencompanionplatform/ocp-releases/releases/download/v0.1.0/ocp-windows-arm64-0.1.0-setup.exe) | [Download ZIP](https://github.com/opencompanionplatform/ocp-releases/releases/download/v0.1.0/ocp-windows-arm64-0.1.0.zip) |

Windows 11, matching CPU architecture. Installers are per-user; use the ZIP if you prefer to extract and run the bundled launcher. Future releases are listed on the [official Releases page](https://github.com/opencompanionplatform/ocp-releases/releases/latest).

> [!IMPORTANT]
> **Windows Authenticode: unsigned for v0.1.0.** The Stable update manifest is Ed25519-signed; that does not make the installer Authenticode-signed. Windows may show a SmartScreen warning or block execution under a managed policy. Verify the published SHA-256 digest before running a download, and never disable endpoint protection. [Release integrity policy](CODE_SIGNING.md).

## A companion that feels part of your desktop

| Experience | Explore |
| :--- | :--- |
| **Desktop Companion** | Animated characters, desktop movement and direct drag interactions. |
| **Control Center** | Home and Settings for appearance, behavior, character selection and startup preferences. |
| **OCP Store** | Discover compatible characters, effects and skills, review capabilities and preview published animations before adding content. |
| **Studio & content tools** | Work with companion content and animation assets. Creator workflows and experimental features continue to evolve in the [Desktop project](https://github.com/opencompanionplatform/ocp-desktop). |

## See OCP in action

### Discover companions

<a href="https://ocp-store-prd.pages.dev/"><img src="images/ocp-store-home.jpg" alt="Actual OCP Store home page featuring Sabai Sompoo, category tabs for Characters, Skills and Effect Packs." width="100%"></a>

*The public Store — discover a companion before bringing it to your desktop.*

### Preview animations before installing

<a href="https://ocp-store-prd.pages.dev/c/sabai-sompoo"><img src="images/ocp-store-preview.jpg" alt="Actual Sabai Sompoo Store detail view showing an Idle frame, animation selector and published capabilities." width="100%"></a>

*The public character detail page displays animation previews and published capabilities. Screenshots captured from the live public Store on December 23, 2026; the web catalog may change independently of Desktop releases.*

AI chat and voice may require additional provider setup and are not enabled by every character or build. The screenshots show the actual web Store; they are not simulated Windows desktop or Studio screenshots.

## Get started

1. **Download** the correct installer or portable ZIP above and verify the SHA-256 digest against the [release assets](https://github.com/opencompanionplatform/ocp-releases/releases/tag/v0.1.0).
2. **Install or extract.** Run Setup for your user account, or extract the ZIP into a dedicated writable folder and start `ocp-launcher.exe`.
3. **Make it yours.** Open Home / Settings and explore the [OCP Store](https://ocp-store-prd.pages.dev/) for compatible content. Sign in for optional Cloud Library features where applicable.

Exit OCP before replacing or removing portable files. Installed and portable builds can share per-user data; preserve your settings and review startup preferences.

## Releases, updates and trust

| Channel | Purpose |
| :--- | :--- |
| **Stable** | Official approved releases for general use, starting with **v0.1.0**. |
| **Preview** | Separate early-access update channel with its own manifest and known limitations. |
| **Historical Test / POC** | Earlier engineering and compatibility builds; not recommended for general installation. |

- [Latest Stable release](https://github.com/opencompanionplatform/ocp-releases/releases/latest)
- [Stable update manifest](https://github.com/opencompanionplatform/ocp-releases/releases/latest/download/update-manifest.json)
- [Public source for v0.1.0](https://github.com/opencompanionplatform/ocp-desktop/tree/a806cccf4632c2ce902b2ba7860e218139a9d2f8)
- [Code Signing & Release Integrity policy](CODE_SIGNING.md)

For v0.1.0, Windows x64 and ARM64 release artifacts have published SHA-256 digests and the Stable update manifest uses the established Ed25519 trust key. The installer executables themselves are **not Authenticode-signed**. Performance soak was not run for this exact release (owner-accepted); see the release notes for scope and limitations.

```powershell
Get-FileHash .\ocp-windows-x86_64-0.1.0-setup.exe -Algorithm SHA256
Get-AuthenticodeSignature .\ocp-windows-x86_64-0.1.0-setup.exe |
  Select-Object Status, SignerCertificate
```

Compare the exact filename and digest with the release asset metadata. A checksum verifies file integrity, not publisher identity. Do not treat an unsigned manifest or installer as signed.

## About this project

This is the official **release distribution repository**, not the application source repository.

- [Desktop source (Apache-2.0)](https://github.com/opencompanionplatform/ocp-desktop) — application and runtime source, build scripts and public release contracts.
- [OCP Store](https://ocp-store-prd.pages.dev/) — separately hosted companion catalog.
- [Report an issue](https://github.com/opencompanionplatform/ocp-desktop/issues) — include your exact release, architecture, Windows version and reproducible steps. Remove private data from shared logs.
- [Security policy](https://github.com/opencompanionplatform/ocp-desktop/blob/main/SECURITY.md) · [Privacy policy](https://ocp-store-prd.pages.dev/privacy/) · [Source license](https://github.com/opencompanionplatform/ocp-desktop/blob/main/LICENSE)

Bundled third-party software and character content may have separate license and attribution requirements; consult the included notices. Report security vulnerabilities privately via the security policy or `opencompanionplatform@gmail.com`.

<p align="center"><strong>Open Companion Platform</strong> · Open source desktop companions, built for an extensible future.</p>
