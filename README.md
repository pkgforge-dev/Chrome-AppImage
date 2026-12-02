<div align="center">

# Chrome-AppImage 🐧

[![GitHub Downloads](https://img.shields.io/github/downloads/pkgforge-dev/Chrome-AppImage/total?logo=github&label=GitHub%20Downloads)](https://github.com/pkgforge-dev/Chrome-AppImage/releases/latest)
[![CI Build Status](https://github.com/pkgforge-dev/Chrome-AppImage/actions/workflows/appimage.yml/badge.svg)](https://github.com/pkgforge-dev/Chrome-AppImage/releases/latest)
[![AnyLinux](https://img.shields.io/badge/AnyLinux-compatible-green?logo=linux&logoColor=white)](https://pkgforge-dev.github.io/Anylinux-AppImages/)
[![Latest Stable Release](https://img.shields.io/github/v/release/pkgforge-dev/Chrome-AppImage?display_name=release)](https://github.com/pkgforge-dev/Chrome-AppImage/releases/latest)

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/walkxcode/dashboard-icons/png/google-chrome.png" width="128" />
</p>


| Architecture | Stable | Beta | Canary | Upstream URL |
| :---: | :---: | :---: | :---: | :---: |
| x86_64 (64-bit Intel/AMD) | [Download](https://github.com/pkgforge-dev/Chrome-AppImage/releases/latest/download/Google_Chrome-158.0.8127.107-anylinux-x86_64.AppImage) | [Download](https://github.com/pkgforge-dev/Chrome-AppImage/releases/latest/download/Google_Chrome_Beta-159.0.8154.33-anylinux-x86_64.AppImage) | [Download](https://github.com/pkgforge-dev/Chrome-AppImage/releases/latest/download/Google_Chrome_Canary-160.0.8195.7-anylinux-x86_64.AppImage) | [Click here](https://www.google.com/chrome/) |
| aarch64 (64-bit ARM) | [Download](https://github.com/pkgforge-dev/Chrome-AppImage/releases/latest/download/Google_Chrome-158.0.8127.107-anylinux-aarch64.AppImage) | [Download](https://github.com/pkgforge-dev/Chrome-AppImage/releases/latest/download/Google_Chrome_Beta-159.0.8154.33-anylinux-aarch64.AppImage) | [Download](https://github.com/pkgforge-dev/Chrome-AppImage/releases/latest/download/Google_Chrome_Canary-160.0.8195.7-anylinux-aarch64.AppImage) | [Click here](https://www.google.com/chrome/) |

Improved AppImage of Google Chrome, **independent of the host libc** making it able to work on very very old distros as well as musl-libc distros like alpine linux.

</div>

---

> [!NOTE]
> Because Google Chrome's license prohibits redistribution, the Chrome binary itself is not bundled inside the AppImage. On first launch, you will be prompted for permission to automatically download and set up the official binary directly from Google (you can set `CHROME_AUTO_DOWNLOAD=1` to skip the prompt).

AppImage made using [quick-sharun](https://github.com/pkgforge-dev/Anylinux-AppImages/blob/main/useful-tools/quick-sharun.sh), which makes it extremely easy to turn any binary into a portable package reliably without using containers or similar tricks. 

**This AppImage bundles everything and it should work on any Linux distro, including old and musl-based ones.**

This AppImage doesn't require FUSE to run at all, thanks to the [uruntime](https://github.com/VHSgunzo/uruntime).

This AppImage is also supplied with a self-updater by default, so any updates to this application won't be missed, you will be prompted for permission to check for updates and if agreed you will then be notified when a new update is available.

Self-updater is disabled by default if AppImage managers like [am](https://github.com/ivan-hc/AM), [soar](https://github.com/pkgforge/soar) or [dbin](https://github.com/xplshn/dbin) exist, which manage AppImage updates.

<details>
  <summary><b><i>raison d'être</i></b></summary>
    <img src="https://github.com/user-attachments/assets/d40067a6-37d2-4784-927c-2c7f7cc6104b" alt="Inspiration Image">
  </a>
</details>

---

More at: [AnyLinux-AppImages](https://pkgforge-dev.github.io/Anylinux-AppImages/)
