<div align="center">

# 🌌 G A L A C T I C M A N A G E R &nbsp;`v1.2`

**Low-Latency Windows 10/11 Kernel Optimizer & `.LBAX` Playbook Engine**

[![Release](https://shields.io)]([https://github.com](https://github.com/r498862-del/GalacticManager/releases/tag/v1.2-Manager))
[![Platform](https://shields.io)](https://github.com)
[![Engine](https://shields.io)](https://github.com)
[![Language](https://shields.io)](https://github.com)

[**⬇ Скачать GalacticManager.exe**](https://github.com) • [**📦 Скачать Galactic v 1.2.lbax**](https://github.com) • [**🌐 Открыть сайт проекта**](https://github.io)

</div>

---

## ⚡ О проекте / Overview

**GalacticManager** — это лёгкий нативный оптимизатор ядра Windows 10/11 (написанный на C++20 / Win32 GDI) с собственной архитектурой Playbook-пакетов **`.lbax`** (в духе AME Beta). Программа повышает привилегии до уровня **`TrustedInstaller`**, устраняет системные и сетевые задержки, отключает телеметрию и позволяет в один клик развернуть готовый игровой профиль.

---

## 🔥 Ключевые возможности

* 🛡️ **Движок `TrustedInstaller`** — прямой захват токена безопасности системной службы для изменения защищённых параметров ядра, планировщика и служб Windows.
* 📦 **Интеграция с GitHub Releases (`.lbax`)** — автоматическая загрузка и распаковка **`Galactic v 1.2.lbax`** прямо из GitHub Releases или с локального диска.
* 🎯 **Тонкая настройка ядра + живой поиск** — индивидуальные переключатели для CPU Quantum, Power Plan, GPU HAGS, DirectX, Raw 1:1 Input, 128-Tick Network, RAM/NVMe и Debloat.
* 🎨 **Менеджер обоев и тем** — установка собственных обоев (`JPG / PNG / BMP`) или фирменного космического фона **Galactic v1.2** (1920×1080).
* 🧹 **Обслуживание и откат** — встроенная очистка ОЗУ, `TEMP` и кэша шейдеров NVIDIA/DirectX, а также автоматическое создание скриптов возврата в `C:\GalacticManager\Rollback`.

---

## 🎮 Игровые пресеты (`Galactic v 1.2.lbax`)

| Пресет | Назначение | Что включает |
| :--- | :--- | :--- |
| **01. Esports Extreme** | Максимальный FPS и минимальный Input Lag | Все твики CPU/GPU/128-Tick/Input + отключение Defender и автообновлений |
| **02. Competitive Pro** | Соревновательный гейминг с защитой | Полная оптимизация FPS и пинга с сохранением Windows Defender |
| **03. Streaming & Gaming** | Стримы и запись видео (OBS / ShadowPlay) | Буст CPU/GPU/Сети без блокировки служб захвата и кодеков |
| **04. Balanced Lite** | Лёгкая очистка системы | Отключение телеметрии, фоновых UWP и ускорение интерфейса |
| **05. Laptop Gaming Max** | Игровые ноутбуки | Снижение задержек и буст GPU с сохранением термоконтроля CPU |

---

## 🚀 Быстрый старт

1. Перейдите в раздел [**Releases**](https://github.com) и скачайте **`GalacticManager.exe`**.
2. Запустите файл от имени Администратора.
3. Нажмите **«Скачать с GitHub Releases»**, выберите нужный пресет во вкладке **«Пресеты Galactic»** и нажмите **«Установить»**.
4. Перезагрузите ПК, чтобы изменения планировщика ядра вступили в силу.

---

## 🛠️ Сборка из исходного кода (MinGW-w64 / GCC C++20)

```powershell
g++ -std=c++20 -O3 -static -municode -mwindows -finput-charset=UTF-8 `
    Main.cpp Engine_TI.cpp LbaxEngine.cpp WallpaperEngine.cpp `
    TweaksPart1.cpp TweaksPart2.cpp CompactUI.cpp galactic_res.o `
    -o GalacticManager.exe -lgdi32 -luser32 -lpsapi -lshell32 -ladvapi32 -lcomdlg32
