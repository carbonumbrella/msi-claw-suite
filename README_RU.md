[English](README.md) | [Русский](README_RU.md)

> **[Открыть онлайн-портал](https://carbonumbrella.github.io/msi-claw-suite/)** | **[English Portal](https://carbonumbrella.github.io/msi-claw-suite/en/)**

# MSI Claw Suite

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://carbonumbrella.github.io/msi-claw-suite/)

Сайт-руководство и база знаний для **MSI Claw 8 AI+ (A2VM / Intel Lunar Lake)**.

Весь стек сведён к двум собственным проектам и одной сторонней утилите:

- **CarbonLake** (исходники `0.9.0.1`, публичный релиз готовится): модульная служба `.NET 10`, нативный виджет Xbox Game Bar и встроенный безрамочный OSD (TDP, кривая кулеров >75%, лимит заряда, VRR 48..120 / LFC, разрешения 16:10, Intel IGCL, Ambilight, кнопка MSI, виброотклик клавиатуры).
- **Optimize-Handheld**: скрипт безопасной очистки и базовой настройки Windows 10/11 (фиксированный pagefile 16 ГБ, GPU Maintain Aspect Ratio, отключение BitLocker, Check savings, опциональные WindowsWorkload / DSA / аудиоэффекты). Режим сна S0/S4 больше не переключает автоматически.
- **OptiClick** (единственная сторонняя утилита): автоматическая установка `OptiScaler` для нативного Intel `XeSS` и генерации кадров `XeFG`.

> **Рекомендация по сну:** используйте **гибернацию (S4)** вместо `S0 Modern Standby`, так как графический драйвер Intel нестабильно держит запущенные игры во сне.

## Ссылки

- Сайт проекта: [https://carbonumbrella.github.io/msi-claw-suite/](https://carbonumbrella.github.io/msi-claw-suite/)
- [Optimize-Handheld](https://github.com/carbonumbrella/optimize-handheld) ([HandheldTune.zip](https://github.com/carbonumbrella/optimize-handheld/releases/latest/download/HandheldTune.zip))
- Сторонняя утилита: [OptiClick](https://github.com/onehoon/OptiClick)

## Лицензия

MIT License, см. [LICENSE](LICENSE).
