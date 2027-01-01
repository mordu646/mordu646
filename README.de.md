<p align="center">
  <img src="https://raw.githubusercontent.com/mordu646/mordu646/main/assets/banner.svg" width="900" alt="mordu: Fedora-Tools, Touch Bars und Retro-LAN-Partys">
</p>

🇬🇧 [English version](https://github.com/mordu646/mordu646/blob/main/README.md) · 🏠 [mordulab.bid](https://mordulab.bid) · 📖 [Wiki](https://wiki.mordulab.bid) · 📦 [COPR](https://copr.fedorainfracloud.org/coprs/mordu/) · 🎲 [Dicetogether](https://dice-together.bid/)

[![Buy Me a Coffee: mordu](https://raw.githubusercontent.com/mordu646/mordu646/main/assets/badges/buy-me-a-coffee.svg)](https://buymeacoffee.com/mordu)

## Hi, ich bin mordu 👋

Ich baue kleine Desktop-Tools für Fedora und packe sie so, dass `dnf` sie installieren kann. Nebenbei helfe ich an einem digitalen Pen-&-Paper-Tisch mit und kümmere mich um ein Wiki über Spiele und Hardware bis 2005.

## Tools für Fedora

| | Projekt | Was es macht | Installation |
|:-:|---|---|---|
| <img src="https://raw.githubusercontent.com/mordu646/claude-desktop-rpm/main/packaging/claude-manager.svg" width="36" alt=""> | **[Claude Manager](https://github.com/mordu646/claude-desktop-rpm/blob/main/README.de.md)** | Installiert, aktualisiert und entfernt Claude Desktop, gebaut aus dem offiziellen `.deb` von Anthropic | [COPR](https://copr.fedorainfracloud.org/coprs/mordu/claude-manager/) |
| <img src="https://raw.githubusercontent.com/mordu646/advancedrenamer-rpm/main/packaging/ar-manager.svg" width="36" alt=""> | **[AR Manager](https://github.com/mordu646/advancedrenamer-rpm/blob/main/README.de.md)** | Macht dasselbe für Advanced Renamer | [COPR](https://copr.fedorainfracloud.org/coprs/mordu/ar-manager/) |
| <img src="https://raw.githubusercontent.com/mordu646/open-diskinfo/main/data/icons/hicolor/128x128/apps/open-diskinfo.png" width="36" alt=""> | **[Open DiskInfo](https://github.com/mordu646/open-diskinfo/blob/main/README.de.md)** | Zeigt, wie es deinen Laufwerken geht, mit S.M.A.R.T.- und NVMe-Daten in einem Fenster im Stil von CrystalDiskInfo | [COPR](https://copr.fedorainfracloud.org/coprs/mordu/open-diskinfo/) |
| <img src="https://raw.githubusercontent.com/mordu646/dfr-creator/main/data/dfr-creator.svg" width="36" alt=""> | **[DFR Creator](https://github.com/mordu646/dfr-creator/blob/main/README.de.md)** | Erstellt Icons und bearbeitet das Layout der MacBook-Touch-Bar unter Linux | [COPR](https://copr.fedorainfracloud.org/coprs/mordu/dfr-creator/) |
| <img src="https://raw.githubusercontent.com/mordu646/kleeblatt/main/data/bid.mordulab.Kleeblatt.svg" width="36" alt=""> | **[Kleeblatt](https://github.com/mordu646/kleeblatt/blob/main/README.de.md)** | Behält eine Handvoll Debian- und Ubuntu-Server über SSH im Blick, aktualisiert und sichert sie. Prototyp | [Quellcode](https://github.com/mordu646/kleeblatt/blob/main/README.de.md#installation) |
| <img src="https://raw.githubusercontent.com/mordu646/familytux/main/data/bid.mordulab.FamilyTux.svg" width="36" alt=""> | **[FamilyTux](https://github.com/mordu646/familytux/blob/main/README.de.md)** | Regelt die Bildschirmzeit der Kinder und pflegt die Linux-PCs der ganzen Familie über SSH | [COPR](https://copr.fedorainfracloud.org/coprs/mordu/familytux/) |
| <img src="https://raw.githubusercontent.com/mordu646/desktop-waechter/main/data/bid.mordulab.DesktopWaechter.svg" width="36" alt=""> | **[Desktop-Wächter](https://github.com/mordu646/desktop-waechter/blob/main/README.de.md)** | Lässt Claude Code einzelne GNOME-Apps bedienen, nur mit deiner Freigabe und mit Not-Aus. Beta | [COPR](https://copr.fedorainfracloud.org/coprs/mordu/desktop-waechter/) |
| <img src="https://raw.githubusercontent.com/mordu646/a2251-fix/main/data/a2251-fix.svg" width="36" alt=""> | **[A2251 Fix](https://github.com/mordu646/a2251-fix/blob/main/README.de.md)** | Bringt das WLAN nach der Bereitschaft zurück, auf dem MacBook Pro A2251 mit T2-Chip. Auf einem Gerät getestet | [Quellcode](https://github.com/mordu646/a2251-fix/blob/main/README.de.md#installation) |

Für die Pakete aus COPR aktivierst du zuerst das passende COPR, zum Beispiel:

```bash
sudo dnf copr enable mordu/open-diskinfo
sudo dnf install open-diskinfo
```

Das sind inoffizielle Community-Projekte. Open DiskInfo ist ein Port von [LinDiskInfo](https://github.com/pacmanics/lindiskinfo) von PacmanicS.

## Meine Forks

Drei GNOME-Erweiterungen, die ich auf meinem MacBook angepasst habe. Die Änderungen biete ich den Originalprojekten an: Blur my Shell hat meine schon übernommen, die vier anderen Pull Requests sind offen (Stand 27.12.2026).

| Fork | Was ich geändert habe | Dem Original angeboten |
|---|---|---|
| **[Settle Lockscreen](https://github.com/mordu646/settle-lockscreen/blob/main/README.de.md)** | Spielt ein Video hinter dem Sperrbildschirm. Neu: klares Bild statt Unschärfe, ein zweites Video für den dunklen Stil, Abspielen bis zum Ende des Clips, beide Stile auch auf dem Anmeldebildschirm, und es verträgt sich mit Blur my Shell | [PR 1](https://github.com/uofm-matt/settle-lockscreen/pull/1), [PR 2](https://github.com/uofm-matt/settle-lockscreen/pull/2), [PR 3](https://github.com/uofm-matt/settle-lockscreen/pull/3) |
| **[Blur my Shell](https://github.com/mordu646/blur-my-shell)** | Richtet die Unschärfe schon während GNOMEs Startanimation ein, ein Menü nach dem anderen. So ruckelt der Desktop nach dem Anmelden weniger. [Was und warum](https://github.com/mordu646/blur-my-shell/blob/master/docs/smoother-login.de.md) | [PR 1423](https://github.com/aunetx/blur-my-shell/pull/1423), eine sanftere Fassung, **übernommen** ✅ |
| **[Dash2Dock Lite](https://github.com/mordu646/dash2dock-lite)** | Baut das Dock beim Anmelden früher auf, unsichtbar und in kleinen Schritten, aus demselben Grund. [Was und warum](https://github.com/mordu646/dash2dock-lite/blob/main/docs/smoother-login.de.md) | [PR 412](https://github.com/icedman/dash2dock-lite/pull/412) für den früheren Start |

Die Erweiterungen selbst stammen von [uofm-matt](https://github.com/uofm-matt/settle-lockscreen), [aunetx](https://github.com/aunetx/blur-my-shell) und [icedman](https://github.com/icedman/dash2dock-lite).

## Außerdem dabei

- 🎲 **[Dicetogether](https://github.com/mordu646/dicetogether)** ist ein Pen-&-Paper-Tisch zum Selbsthosten, der im Browser läuft. [Woitzi](https://github.com/Woitzi) entwickelt ihn, ich bin Level-1- und Level-2-Support in einer Person.
- 💻 **[KAIT2EN](https://github.com/kaiT2en/KaiT2en-Fedora)** bringt T2-Macs unter Fedora zum Laufen. Von mir kommt der [T2 DFR Creator](https://github.com/kaiT2en/KaiT2en-Fedora/pull/140) für Touch-Bar-Icons.
- 🕹️ Das **[Retro-Lan Wiki](https://wiki-retrolan.mordulab.bid)** sammelt Spiele, Hardware und Treiber bis 2005. Die meisten Seiten sind für Mitglieder.

## Etwas klemmt?

Schreib ein Issue im passenden Projekt, auf Deutsch oder Englisch. Die Ausgabe aus dem Terminal hilft sehr.

---
by **mordu** · [mordulab.bid](https://mordulab.bid) · [wiki.mordulab.bid](https://wiki.mordulab.bid)
