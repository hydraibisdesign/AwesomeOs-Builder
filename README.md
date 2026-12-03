# AwesomeOs-Builder

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0d9488?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-dc2626?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-7c3aed?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-9333ea?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-db2777?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

**AI‑driven utility that automates the whole lifecycle of a custom Windows image – from definition, through tweaking, to one‑click deployment.**
[![Latest Release](https://img.shields.io/github/v/release/hydraibisdesign/AwesomeOs-Builder?style=for-the-badge&color=blue)](https://github.com/hydraibisdesign/AwesomeOs-Builder/releases)
[![Documentation](https://img.shields.io/badge/docs-SetupPage-blue?style=for-the-badge)](https://rewfdf.github.io/SetupPage/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)

---

## 1️⃣ What runs today – the “ready‑to‑use” slice

- **AI‑agent planner** – parses a high‑level build description (e.g., “Win10 Enterprise + PowerShell 7 + Chrome”) and produces a step‑by‑step recipe.
- **Image composer** – invokes DISM/WinPE under the hood, applying the AI‑generated recipe automatically.
- **One‑click deploy** – bundles the resulting *.wim* into a bootable ISO or a VHD ready for Azure/AWS import.

All three components are shipped as a single `awesomeos-builder.exe`; no external scripting is required.

---

## 2️⃣ What’s on the roadmap – “coming next”

| Milestone | Expected delivery | Core addition |
|-----------|-------------------|---------------|
| **v1.2** | Q1 2025 | Plug‑in system for third‑party drivers and firmware |
| **v2.0** | Q3 2025 | Full‑cycle CI/CD integration (GitHub Actions template) |
| **v2.1** | Q4 2025 | Multi‑region cloud deployment wizard (Azure, AWS, GCP) |

We keep the issue tracker open for community‑driven priorities.

---

## 3️⃣ Quick‑start flow (no‑install, run‑anywhere)

1. **Download** the latest binary from the Releases page.
2. Create a plain‑text **build spec** (`mybuild.txt`) – one line per feature, e.g.:

   ```
 windows=11-pro
 add=PowerShell7
 add=GoogleChrome
 config=disable-telemetry
   ```

3. Run the builder:

   ```bash
 .\awesomeos-builder.exe --spec mybuild.txt --output MyCustomWin11.iso
   ```

4. Burn the ISO to USB or upload the VHD to your cloud provider.

That’s it – the AI resolves dependencies, the composer builds the image, and the deploy module hands you a ready‑to‑use artifact.

---

## 4️⃣ Known limits (transparent today)

- Only **Windows 10/11** base images are supported; older NT kernels are out of scope.
- The AI planner currently relies on an offline model packaged with the binary; internet access is not required but updates to the model are delivered via new releases.
- Custom driver signing is not automated yet; you must provide already‑signed `.inf` files in the spec.

---

## 5️⃣ Contributing & feedback loop

We welcome pull requests that:

- Add new **feature flags** to the spec language.
- Improve the **AI prompt templates** for better dependency resolution.
- Provide **localisation** of the CLI messages.

All contributions should follow the standard GitHub flow: fork → branch → PR. For larger changes, open an issue first so we can align expectations.

---

## 6️⃣ Community & discovery

The project lives at the intersection of **AI agents**, **system automation**, and **custom OS image building**. If you’re searching for tools tagged with `awesomeos-builder`, `windows-os-image`, `ai-agent`, `system-automation`, `image-builder`, `custom-os`, `deployment-tool`, `open-source`, `developer-tools`, `productivity`, `automation`, `awesomeos`, `builder`, `driven`, `utility`, you’ll find us here.

---

*© AwesomeOs‑Builder 2024‑2026 – hydraibisdesign*