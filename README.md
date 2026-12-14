# Corezzle Imager

Corezzle Imager is a desktop application that prepares Corezzle boards. You pick your board,
pick what to install, connect the board or its SD card, and press **FLASH!**

> **Beta.** Versions ending in `-betaN` (for example `v0.1.0-beta1`) are early releases.
> They are published as *Pre-release* on the Releases page. Please report problems to
> info@corezzle.com.

## What it can do

- **SD card images** for Corezzle boards that boot from an SD card.
- **NarRTOS firmware** for the NAR-ESP32S3R16 board, written over USB. Versions come from the
  [NarRTOS releases](https://github.com/corezzle/NarRTOS-Wear/releases); every downloaded
  file is checked against the release's checksums before anything is written.
- **nRF9151 modem firmware** (Nordic modem core firmware 2.0.4) for boards with the cellular module.
- **eSIM profile download** with the activation code from your provider (macOS and Windows).

## Download

Open the [Releases](https://github.com/corezzle/corezzle-imager/releases) page and download the
file for your computer from the newest release:

| Computer | File |
|---|---|
| Windows 10 / 11 (64-bit) | `Corezzle-Imager-<version>-windows-x64-setup.exe` |
| Mac with Apple silicon (M1, M2, M3, …) | `Corezzle-Imager-<version>-macos-arm64.dmg` |
| Mac with Intel processor | `Corezzle-Imager-<version>-macos-x64.dmg` |
| Linux: Ubuntu, Debian | `Corezzle-Imager-<version>-linux-x64.deb` |
| Linux: Fedora, RHEL | `Corezzle-Imager-<version>-linux-x64.rpm` |

Not sure which Mac you have? Apple menu → **About This Mac**: "Chip: Apple M…" means Apple
silicon, "Processor: Intel" means Intel.

## Install

The installers are not signed with a paid code-signing certificate yet, so the operating
system shows a warning the first time.

**Windows**
1. Run the `.exe`.
2. If you see "Windows protected your PC", click **More info** → **Run anyway**.
3. Corezzle Imager installs and opens; it is then in the Start menu.

**macOS**
1. Open the `.dmg` and drag **Corezzle Imager** into **Applications**.
2. Open Corezzle Imager. The first time, macOS says it cannot verify the app. Click **Done**.
   Do **not** click *Move to Trash*.
3. Open **System Settings → Privacy & Security**, scroll down to **Security**, and click
   **Open Anyway** next to "Corezzle Imager was blocked…". Confirm with your password or Touch ID.
4. In the window that appears, click **Open Anyway** again.

This is needed only once per version. On macOS 14 and older you can also right-click the app →
**Open** → **Open**.

**Linux**
```bash
sudo apt install ./Corezzle-Imager-<version>-linux-x64.deb   # Ubuntu / Debian
sudo dnf install ./Corezzle-Imager-<version>-linux-x64.rpm   # Fedora / RHEL
```
Writing to boards over USB needs access to serial ports; on most distributions add your user
to the `dialout` group (`sudo usermod -aG dialout $USER`) and log in again.

## Check your download (optional)

Each release has a `SHA256SUMS` file. To check a file:

```bash
shasum -a 256 Corezzle-Imager-<version>-macos-arm64.dmg      # macOS
sha256sum Corezzle-Imager-<version>-linux-x64.deb             # Linux
certutil -hashfile Corezzle-Imager-<version>-windows-x64-setup.exe SHA256   # Windows
```

The result must match the line for that file in `SHA256SUMS`.

## Versions

- `vX.Y.Z-betaN`: beta releases, marked *Pre-release*.
- `vX.Y.Z`: stable releases.

The version is shown in the application, under the list of setup steps.

> **Before you flash**
>
> Writing to a board or an SD card replaces what is on it. Keep a copy of anything you need.
> Use the board, cable and power supply recommended for your board, and do not disconnect the
> board while it is being written. Corezzle Imager is provided as is, without warranty.

## Source code and license

Corezzle Imager is closed-source software. Copyright © 2026 Corezzle. All rights reserved.
This repository only hosts the installers and this page.

Third-party software included in the installers and its licenses:
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

## Türkçe

Corezzle Imager, Corezzle kartlarını hazırlayan bir masaüstü uygulamasıdır: SD kart imajı yazar,
NAR-ESP32S3R16 kartına USB ile NarRTOS yazılımı yükler, nRF9151 modem yazılımını günceller ve
eSIM profili indirir. Bilgisayarınıza uygun dosyayı
[Releases](https://github.com/corezzle/corezzle-imager/releases) sayfasındaki en yeni sürümden
indirin (tablo yukarıda). `-betaN` ile biten sürümler deneme sürümüdür. Kurulum dosyaları henüz
ücretli bir imzayla imzalanmadığı için ilk açılışta Windows'ta "Yine de çalıştır", macOS'ta Sistem
Ayarları → Gizlilik ve Güvenlik → **Yine de Aç** gerekir. Karta ya da SD karta yazmak üzerindeki her şeyi siler; gerekli verilerinizi önceden
yedekleyin. İletişim: info@corezzle.com.
