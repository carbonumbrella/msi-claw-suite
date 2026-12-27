[English](README.md) | [Русский](README_RU.md)

> **[Open Online Portal](https://carbonumbrella.github.io/msi-claw-suite/)** | **[Русская версия](https://carbonumbrella.github.io/msi-claw-suite/)**

# MSI Claw Suite

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://carbonumbrella.github.io/msi-claw-suite/)

Documentation portal and guides for **MSI Claw 8 AI+ (A2VM / Intel Lunar Lake)** and **MSI Claw 8 EX AI+ (CG3EM / Intel Panther Lake)**.

The stack is streamlined to two in-house projects and one third-party tool:

- **CarbonLake**: `.NET 10` background service, Xbox Game Bar widget, built-in OSD, optional `RTSS` and `ViGEmBus` integration (`HidHide` for Desktop mode, TDP, fan curve >75%, charge limit, VRR 48..120 / LFC, 16:10 resolutions, Intel IGCL, Ambilight, MSI button, keyboard haptics).
- **Optimize-Handheld**: safe Windows 10/11 cleanup and baseline tuning script (16 GB static pagefile, GPU Maintain Aspect Ratio, BitLocker disable, Check savings, optional WindowsWorkload / DSA / audio). Power timers and button actions are configured via `CarbonLake` and Windows settings.
- **OptiClick** (third-party utility): `OptiScaler` installation for Intel `XeSS` and `XeFG`.

> **Sleep recommendation:** use **Hibernation (S4)** instead of `S0 Modern Standby`. The Intel graphics driver does not reliably keep running games stable in S0 sleep.

## Links

- Portal: [https://carbonumbrella.github.io/msi-claw-suite/](https://carbonumbrella.github.io/msi-claw-suite/)
- [CarbonLake-Releases](https://github.com/carbonumbrella/CarbonLake-Releases) ([latest release](https://github.com/carbonumbrella/CarbonLake-Releases/releases/latest))
- [Optimize-Handheld](https://github.com/carbonumbrella/optimize-handheld) ([latest release](https://github.com/carbonumbrella/optimize-handheld/releases/latest))
- Third-party utility: [OptiClick](https://github.com/onehoon/OptiClick)

## License

MIT License, see [LICENSE](LICENSE).
