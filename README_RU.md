[English](README.md) | [Русский](README_RU.md)

> **[Открыть онлайн-портал](https://carbonumbrella.github.io/msi-claw-suite/)** | **[English Portal](https://carbonumbrella.github.io/msi-claw-suite/en/)**

# MSI Claw Suite

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://carbonumbrella.github.io/msi-claw-suite/)

Сайт-руководство и база знаний для **MSI Claw 8 AI+ (A2VM / Intel Lunar Lake)** и **MSI Claw 8 EX AI+ (CG3EM / Intel Panther Lake)**.

Весь стек сведён к двум собственным проектам и одной сторонней утилите:

- **CarbonLake**: служба `.NET 10`, виджет Xbox Game Bar, встроенный OSD, опциональная интеграция с `RTSS` и `ViGEmBus` (`HidHide` для режима Desktop, TDP, кривая кулеров >75%, лимит заряда, VRR 48..120 / LFC, разрешения 16:10, Intel IGCL, Ambilight, кнопка MSI, виброотклик клавиатуры).
- **Optimize-Handheld**: скрипт безопасной очистки и базовой настройки Windows 10/11 (фиксированный pagefile 16 ГБ, GPU Maintain Aspect Ratio, отключение BitLocker, Check savings, опциональные WindowsWorkload / DSA / аудиоэффекты). Таймеры питания и действия кнопок настраиваются в `CarbonLake` и параметрах Windows.
- **OptiClick** (сторонняя утилита): установка `OptiScaler` для Intel `XeSS` и `XeFG`.

> **Рекомендация по сну:** используйте **гибернацию (S4)** вместо `S0 Modern Standby`, так как графический драйвер Intel нестабильно держит запущенные игры во сне.

## Ссылки

- Сайт проекта: [https://carbonumbrella.github.io/msi-claw-suite/](https://carbonumbrella.github.io/msi-claw-suite/)
- [CarbonLake-Releases](https://github.com/carbonumbrella/CarbonLake-Releases) ([последний релиз](https://github.com/carbonumbrella/CarbonLake-Releases/releases/latest))
- [Optimize-Handheld](https://github.com/carbonumbrella/optimize-handheld) ([последний релиз](https://github.com/carbonumbrella/optimize-handheld/releases/latest))
- Сторонняя утилита: [OptiClick](https://github.com/onehoon/OptiClick)

## Лицензия

MIT License, см. [LICENSE](LICENSE).
