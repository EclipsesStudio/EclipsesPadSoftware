# 🌌 EclipsesPad Software

![Downloads](https://shields.io/github/downloads/EclipsesStudio/EclipsesPadSoftware/total?color=7C3AED&style=for-the-badge)

**EclipsesPad Software** — лёгкий ремаппер с минимальной задержкой для кейпадов **EclipsesPad** (и любых HID-кейпадов/мышей) от **Eclipses Studio**.  
Работает на базе драйвера **Interception**: переназначает кнопки и колесо кейпада, не затрагивая основную мышь.

### ✨ Возможности
- **Изоляция устройства:** работает строго по `HardwareId` кейпада, основная мышь работает как обычно.
- **5 каналов бинда:** ЛКМ, ПКМ, нажатие колеса, колесо вверх и колесо вниз.
- **Любые действия:** одиночные клавиши (включая `Esc` и медиа-кнопки), сочетания клавиш или запуск `.exe` файлов.
- **Пресеты и трей:** быстрое переключение профилей, сворачивание в трей и автозапуск с Windows.

### 🚀 Как пользоваться
1. Скачайте **`EclipsesPadSoftware.exe`** из раздела [Releases](../../releases) и запустите.
2. При первом запуске программа сама предложит установить драйвер **Interception** — нажмите **«Да»** и **перезагрузите ПК**.
3. После перезагрузки нажмите **«Определить устройство»** и кликните любой кнопкой на кейпаде.
4. Назначьте клавиши (двойным нажатием для подтверждения) или выберите `.exe` через `📁`.

### 🛠️ Сборка из исходников
Требуется **.NET 10.0 SDK (x64)**, а также `interception.dll` (x64) и `install-interception.exe` из [oblitum/Interception](https://github.com "oblitum Interception releases github") в корне проекта.
```bash
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true
```

---

# 🇬🇧 English Version

**EclipsesPad Software** is a lightweight, low-latency remapper for **EclipsesPad** keypads (and any HID keypads/mice) developed by **Eclipses Studio**.  
Powered by the **Interception** driver, it remaps keypad buttons and scroll wheel actions without affecting your primary mouse.

### ✨ Features
- **Device Isolation:** Targets only your keypad's `HardwareId`, leaving your primary mouse untouched.
- **5 Remappable Channels:** LMB, RMB, Middle Click, Wheel Up, and Wheel Down.
- **Flexible Actions:** Single keys (including `Esc` and media keys), key combinations, or launching `.exe` files.
- **Presets & Tray:** Quick profile switching, minimize to system tray, and Windows autostart.

### 🚀 Quick Start
1. Download **`EclipsesPadSoftware.exe`** from the [Releases](../../releases) page and run it.
2. On first launch, the app will prompt you to install the **Interception** driver — click **Yes** and **reboot your PC**.
3. After rebooting, click **"Определить устройство"** (*Detect Device*) and press any button on your keypad.
4. Bind your keys (press twice to confirm) or select an `.exe` file via `📁`.

### 🛠️ Build from Source
Requires **.NET 10.0 SDK (x64)** along with `interception.dll` (x64) and `install-interception.exe` from [oblitum/Interception](https://github.com "oblitum Interception releases github") placed in the project root.
```bash
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true
```
