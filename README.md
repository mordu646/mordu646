<p align="center">
  <img src="https://raw.githubusercontent.com/mordu646/mordu646/main/assets/banner.svg" width="900" alt="mordu: Fedora tools, Touch Bars and retro LAN parties">
</p>

🇩🇪 [Deutsche Version](https://github.com/mordu646/mordu646/blob/main/README.de.md) · 🏠 [mordulab.bid](https://mordulab.bid) · 📖 [Wiki](https://wiki.mordulab.bid) · 📦 [COPR](https://copr.fedorainfracloud.org/coprs/mordu/) · 🎲 [Dicetogether](https://dice-together.bid/)

## Hi, I'm mordu 👋

I build small desktop tools for Fedora and package them so that `dnf` can install them. When I'm not doing that, I help out at a digital pen-and-paper table or look after a wiki about games and hardware up to 2005.

## Tools for Fedora

| | Project | What it does | Install |
|:-:|---|---|---|
| <img src="https://raw.githubusercontent.com/mordu646/claude-desktop-rpm/main/packaging/claude-manager.svg" width="36" alt=""> | **[Claude Manager](https://github.com/mordu646/claude-desktop-rpm)** | Installs, updates and removes Claude Desktop, built from Anthropic's official `.deb` | [COPR](https://copr.fedorainfracloud.org/coprs/mordu/claude-manager/) |
| <img src="https://raw.githubusercontent.com/mordu646/advancedrenamer-rpm/main/packaging/ar-manager.svg" width="36" alt=""> | **[AR Manager](https://github.com/mordu646/advancedrenamer-rpm)** | Does the same for Advanced Renamer | [COPR](https://copr.fedorainfracloud.org/coprs/mordu/ar-manager/) |
| <img src="https://raw.githubusercontent.com/mordu646/open-diskinfo/main/data/icons/hicolor/128x128/apps/open-diskinfo.png" width="36" alt=""> | **[Open DiskInfo](https://github.com/mordu646/open-diskinfo)** | Shows the health of your drives, with S.M.A.R.T. and NVMe data in a CrystalDiskInfo-style window | [COPR](https://copr.fedorainfracloud.org/coprs/mordu/open-diskinfo/) |
| <img src="https://raw.githubusercontent.com/mordu646/dfr-creator/main/data/dfr-creator.svg" width="36" alt=""> | **[DFR Creator](https://github.com/mordu646/dfr-creator)** | Creates icons and edits the layout for the MacBook Touch Bar on Linux | [COPR](https://copr.fedorainfracloud.org/coprs/mordu/dfr-creator/) |
| <img src="https://raw.githubusercontent.com/mordu646/kleeblatt/main/data/bid.mordulab.Kleeblatt.svg" width="36" alt=""> | **[Kleeblatt](https://github.com/mordu646/kleeblatt)** | Watches, updates and backs up a handful of Debian and Ubuntu servers over SSH. Prototype | [Source](https://github.com/mordu646/kleeblatt#install) |
| <img src="https://raw.githubusercontent.com/mordu646/desktop-waechter/main/data/bid.mordulab.DesktopWaechter.svg" width="36" alt=""> | **[Desktop-Wächter](https://github.com/mordu646/desktop-waechter)** | Lets Claude Code use single GNOME apps, only with your approval and with an emergency stop. Beta | [COPR](https://copr.fedorainfracloud.org/coprs/mordu/desktop-waechter/) |

To install one of the COPR packages, enable its COPR first. For example:

```bash
sudo dnf copr enable mordu/open-diskinfo
sudo dnf install open-diskinfo
```

These are unofficial community projects. Open DiskInfo is a port of [LinDiskInfo](https://github.com/pacmanics/lindiskinfo) by PacmanicS.

## Also on my plate

- 🎲 **[Dicetogether](https://github.com/mordu646/dicetogether)** is a self-hosted pen-and-paper table that runs in the browser. [Woitzi](https://github.com/Woitzi) develops it, and I'm level 1 and level 2 support in one person.
- 💻 **[KAIT2EN](https://github.com/kaiT2en/KaiT2en-Fedora)** brings T2 Macs to Fedora. I contributed the [T2 DFR Creator](https://github.com/kaiT2en/KaiT2en-Fedora/pull/140) for Touch Bar icons.
- 🕹️ **[Retro-Lan Wiki](https://wiki-retrolan.mordulab.bid)** collects games, hardware and drivers up to 2005. It's in German, and most pages are for members.

## Something broken?

Open an issue in the project it belongs to, in English or German. Terminal output helps a lot.

---
by **mordu** · [mordulab.bid](https://mordulab.bid) · [wiki.mordulab.bid](https://wiki.mordulab.bid)
