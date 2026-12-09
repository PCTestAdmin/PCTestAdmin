<div align="center">

<img src="./assets/hero.svg" alt="PCTestAdmin — Software Engineering, Open Source and Developer Tools" width="100%" />

### Building software that makes complex things clear.

Software development · Binary analysis · Automotive engineering tools · Open source

I build practical desktop applications and developer tools with a focus on evidence-based analysis, reliable software and reproducible testing.

[**Explore my projects**](https://github.com/PCTestAdmin?tab=repositories) &nbsp;·&nbsp; [**ECU Studio AI**](https://github.com/PCTestAdmin/ECU-Studio-AI) &nbsp;·&nbsp; [**Latest stable release**](https://github.com/PCTestAdmin/ECU-Studio-AI/releases/latest)

</div>

---

## Featured project · ECU Studio AI

<div align="center">

<a href="https://github.com/PCTestAdmin/ECU-Studio-AI">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PCTestAdmin/ECU-Studio-AI/ef6f425c01eea3553a60d8fa5cb18969a4839126/docs/brand/hero-en-dark.png">
    <img src="https://raw.githubusercontent.com/PCTestAdmin/ECU-Studio-AI/ef6f425c01eea3553a60d8fa5cb18969a4839126/docs/brand/hero-en-light.png" alt="ECU Studio AI — Intelligent ECU Calibration. Engineered for Precision." width="100%">
  </picture>
</a>

**Open-source, AI-assisted ECU calibration workbench**

<sub>Windows 10 / 11 · English &amp; German · GPL-3.0-only · Offline-first</sub>

**[Get ECU Studio AI ›](https://github.com/PCTestAdmin/ECU-Studio-AI/releases/latest)** &nbsp;&nbsp; [Explore the project ›](https://github.com/PCTestAdmin/ECU-Studio-AI) &nbsp;&nbsp; [Deutsch ›](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/README.de.md)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PCTestAdmin/ECU-Studio-AI/ef6f425c01eea3553a60d8fa5cb18969a4839126/docs/brand/screens/en-dark-workspace.png">
  <img src="https://raw.githubusercontent.com/PCTestAdmin/ECU-Studio-AI/ef6f425c01eea3553a60d8fa5cb18969a4839126/docs/brand/screens/en-light-workspace.png" alt="ECU Studio AI 1.21.0 workspace showing a detected calibration map as a heatmap" width="100%">
</picture>

<sub>Actual v1.21.0 software, shown with synthetic demonstration data.</sub>

</div>

### From firmware to a reviewable calibration

| Capability | What it offers |
|:---|:---|
| **Intelligent map discovery** | Locate map, curve and axis candidates using code references, record structures and data patterns. |
| **Local AI** | Two local learning models assist candidate ranking; technical evidence and user review remain in control. |
| **Calibration workspace** | Tables, heatmaps, 2D and 3D views, a hex editor and XDF, A2L/DAMOS and other definition imports. |
| **Firmware comparison & transfer** | Compare ORI/MOD files and software versions, and preview changes between compatible, reviewed maps with Smart Map Transfer. |
| **Integrity & traceability** | Guarded edits, unchanged original firmware, checksum verification for supported algorithms, undo and recovery. |

<table>
<tr>
<td width="50%" valign="top" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PCTestAdmin/ECU-Studio-AI/ef6f425c01eea3553a60d8fa5cb18969a4839126/docs/brand/screens/en-dark-3d.png">
  <img src="https://raw.githubusercontent.com/PCTestAdmin/ECU-Studio-AI/ef6f425c01eea3553a60d8fa5cb18969a4839126/docs/brand/screens/en-light-3d.png" alt="Three-dimensional calibration map visualization" width="100%">
</picture>
<br><b>3D calibration analysis</b>
</td>
<td width="50%" valign="top" align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PCTestAdmin/ECU-Studio-AI/ef6f425c01eea3553a60d8fa5cb18969a4839126/docs/brand/screens/en-dark-transfer.png">
  <img src="https://raw.githubusercontent.com/PCTestAdmin/ECU-Studio-AI/ef6f425c01eea3553a60d8fa5cb18969a4839126/docs/brand/screens/en-light-transfer.png" alt="Smart Map Transfer cell-by-cell preview" width="100%">
</picture>
<br><b>Smart Map Transfer</b>
</td>
</tr>
</table>

### Latest stable · v1.21.0

**Released 3 December 2026** · Windows installer and portable ZIP · No separate Python installation required.

The 1.21 release introduces expanded code-backed recognition, shared-axis tracking, guarded editing, improved recovery and a revised ECU support matrix. Experimental function hypotheses are off by default; findings based on the new TriCore code evidence are explicitly labelled.

[**Download for Windows**](https://github.com/PCTestAdmin/ECU-Studio-AI/releases/latest) · [Release notes](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/RELEASE_NOTES_1.21.0.md) · [Supported ECUs](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/v1.21.0/docs/ECU_SUPPORT_MATRIX.md)

### Engineering results

| v1.21.0 recognition benchmark | Development data | Historical regression data |
|:---|---:|---:|
| Firmware images | 58 | 105 |
| Verifiable 2D maps | 52,508 | 91,370 |
| Exact 2D matches | **35,276** | **56,688** |
| Recall | 67.2% | 62.0% |
| Correct data type among exact matches | 96.2% | 93.1% |

**Release quality:** 1,645 tests passed (22 skipped); installer and update QA on Windows Server 2022 and 2025.

<sub>Recognition results are unchanged from rc2 on the measured datasets. The data are from one provider; the historical holdout is used for regression checks only, not independent validation. Exact matches refer to geometry, not necessarily a correct physical interpretation. Results vary by ECU family and image type.</sub>

[Benchmark methodology &amp; results](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/STABLE_1.21.0.md#41-ergebnisse-der-erkennungsprüfung-benchmarks) · [Model card](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/docs/MODELLKARTE.md) · [CI](https://github.com/PCTestAdmin/ECU-Studio-AI/actions)

> **Engineering principle:** Evidence is not a guarantee of correctness. AI suggestions do not authorize writes, and the workbench does not certify modified firmware as ready to flash.

---

## Engineering focus

| Area | Technologies & practices |
|:---|:---|
| Desktop applications | Python, C++, C#, Qt / PySide6 |
| Data & analysis | NumPy, machine learning, binary formats, firmware analysis |
| Software quality | Automated regression tests, CI, Windows installer and update testing |
| Open-source development | Git, GitHub Actions, transparent benchmarks, technical documentation |

## More from my workbench

| Project | Description |
|:---|:---|
| [**ECU Studio AI**](https://github.com/PCTestAdmin/ECU-Studio-AI) | AI-assisted ECU calibration and firmware analysis for Windows. |
| [**TV Blocklist**](https://github.com/PCTestAdmin/tv-blocklist) | Focused DNS blocklist for smart TVs, aiming to reduce advertising and tracking while preserving essential services. |

[Browse all public repositories →](https://github.com/PCTestAdmin?tab=repositories)

## What's next

Continuing to improve ECU Studio AI's local recognition, data-type analysis, performance and calibration workflows. Development priorities and validation status are documented in the [project roadmap](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/ROADMAP.md).

[Contribute](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/CONTRIBUTING.md) · [Report an issue](https://github.com/PCTestAdmin/ECU-Studio-AI/issues) · [Security reporting](https://github.com/PCTestAdmin/ECU-Studio-AI/blob/main/SECURITY.md)

---

<div align="center">

### Build carefully. Test honestly. Keep improving.

<sub>Thanks for visiting. Feel free to explore, contribute or share feedback.</sub>

</div>
