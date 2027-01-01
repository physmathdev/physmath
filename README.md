<p align="center">
  <img src="CydiaIcon.png" width="128" alt="physmath repository icon">
</p>

<h1 align="center">physmath</h1>

<p align="center">
  <b>A small, hand-built Cydia / Sileo repository for old iOS.</b><br>
  Rebuilt apps and tweaks for iOS 5–10, made to look and feel at home on old hardware.
</p>

<p align="center">
  <img alt="iOS 5–10" src="https://img.shields.io/badge/iOS-5.0%E2%80%9310-ff375f?style=for-the-badge&logo=apple&logoColor=white">
  <img alt="7 packages" src="https://img.shields.io/badge/packages-7-6c5ce7?style=for-the-badge">
  <img alt="GitHub Pages" src="https://img.shields.io/badge/hosted%20on-GitHub%20Pages-2ea44f?style=for-the-badge&logo=github&logoColor=white">
</p>

---

## Add the source

<p align="center">
  <a href="https://physmathdev.github.io/physmath/"><img alt="Open the repo site" src="https://img.shields.io/badge/Open%20the%20repo%20site-%E2%86%92-8e44ad?style=for-the-badge"></a>
</p>

```text
https://physmathdev.github.io/physmath/
```

Open **Cydia**, **Sileo**, **Zebra** or **Installer** → **Sources** → **Edit** → **Add**,
paste the URL above, then install anything from the list below.

> The repository is unsigned, so Cydia/Sileo will show a “missing signature”
> warning. That is expected for a personal source — packages still install.

---

## Packages

| | Package | Version | What it is |
|:--:|:--|:--:|:--|
| <img src="assets/anitime6.png" width="40" alt=""> | [**AniTime6**](https://physmathdev.github.io/physmath/depictions/anitime6/)<br><sub>iOS 6</sub> | `1.1.1` | AniTime 1.0.3 ported to the iOS 6 lock screen: four pixel-art anime girls hold the clock digits with the original GIF animations. Keeps the iOS 6 top bar, wallpaper, notifications and camera grabber, plus live Settings options for style, size, spacing, date and 12/24-hour time. 1.1.1 fixes the SpringBoard respring loop and keeps the clock fitted below the lock-screen media controls. |
| <img src="assets/dynamicisland6.png" width="40" alt=""> | [**Dynamic Island 6**](https://physmathdev.github.io/physmath/depictions/dynamicisland6/)<br><sub>iOS 6</sub> | `0.1.0` | Floating Dynamic Island capsule for iOS 6 with three live island styles (Classic Flat, Material 3 Expressive, Skeuomorphic), real icon-only Prev / Pause-Play / Next media controls, recording and charging-only battery integrations, Split Island, per-app visibility filtering, interactive reduced lock-screen mode and a localhost bridge. Includes live Settings with style picker, HSV/HSL color wheel and X/Y position offsets; changes apply without respring. |
| <img src="assets/iconcrop6.png" width="40" alt=""> | [**IconCrop6**](https://physmathdev.github.io/physmath/depictions/iconcrop6/)<br><sub>iOS 6</sub> | `1.0.0` | Custom app icons and labels on the iOS 6 Home Screen: choose a photo or crop the current icon directly without picking a photo, pan and pinch inside the rounded iOS 6 icon frame, save at full native cropped resolution, rename Home Screen labels, reset to default, and respring SpringBoard from Settings. Changes apply live without respring. |
| <img src="assets/m3keyboard6.png" width="40" alt=""> | [**Material 3 Keyboard 6**](https://physmathdev.github.io/physmath/depictions/m3keyboard6/)<br><sub>iOS 6</sub> | `1.0.0` | Material 3 Expressive keyboard for iOS 6: all system languages and the Emoji keyboard restyled with tonal rounded keys, press animations, a full hue-wheel custom accent colour, translucent glass keys over a custom photo background, falling snowflakes and Boykisser cats, plus live Settings. |
| <div align="center" style="font-size:26px">🔇</div> | **NoVibrate**<br><sub>iOS 6</sub> | `1.0.0` | Silences every vibration on iOS 6 — ring, silent, alerts, apps, charging and calls — while all sounds keep working. |
| <img src="assets/volumehud26.png" width="40" alt=""> | [**VolumeHUD26**](https://physmathdev.github.io/physmath/depictions/volumehud26/)<br><sub>iOS 6</sub> | `1.0.0` | Replaces the old square volume and ring/silent HUDs with the compact iOS 13–18 pill next to the volume buttons: translucent track, speaker/headphone/bell glyph, slide-in animation, collapses into a thin bar after a second. Portrait and landscape. |
| <img src="assets/hayday.png" width="40" alt=""> | [**Hay Day Offline**](https://physmathdev.github.io/physmath/depictions/hayday/)<br><sub>iOS 5.1.1+</sub> | `1.31.2-3` | Hay Day 1.31.2 running fully offline on old iOS: persistent farm, name, tutorial, inventory and level saves; local Greg farm visit with tutorial progress saved; Facebook login UI and push notifications removed; rounded cropped app icons. Tested on iPhone 4S (iOS 6.1.3). [IPA download](https://github.com/physmathdev/physmath/raw/main/ipa/Hay_Day_1.31.2_ios_5.1.1_offline.ipa) |

<sub>Older versions stay available in Cydia’s version picker.</sub>

---

## Install in 30 seconds

1. **Sources → Edit → Add** and paste `https://physmathdev.github.io/physmath/`.
2. Pick a package and tap **Install**.
3. **Respring** when prompted.

---

## Good to know

- **Made for old devices.** Everything here is tested on an iPhone 5 running iOS 6.1.4.
- **MobileSubstrate** is required for tweaks (`AniTime6`, `Dynamic Island 6`, `IconCrop6`, `Material 3 Keyboard 6`, `NoVibrate`, `VolumeHUD26`) and is pulled in automatically.
- **No tracking, no accounts, no ads.** Just packages served from GitHub Pages.
- **Old versions are kept** so you can downgrade if a new build misbehaves.

---

<details>
<summary><b>Repository layout</b></summary>

```text
├── CydiaIcon.png        # repo icon shown in Cydia/Sileo
├── Packages             # package index (generated)
├── Packages.gz          # compressed index (generated)
├── Packages.bz2         # compressed index (generated)
├── Release              # repo metadata (generated)
├── debs/                # .deb packages
├── depictions/          # package description pages
├── assets/              # icons used by this README
├── index.html           # web landing page with “Add to …” links
└── update_repo.py       # index generator
```

</details>

<details>
<summary><b>Adding or updating a package</b></summary>

1. Drop the `.deb` into `debs/`.
2. Regenerate the indexes:

   ```sh
   python3 update_repo.py
   ```

3. Commit and push:

   ```sh
   git add -A
   git commit -m "Update packages"
   git push
   ```

`update_repo.py` reads the `control` file from each `.deb` and writes
`Packages`, `Packages.gz`, `Packages.bz2` and `Release` with the correct
sizes and checksums. Only the Python 3 standard library is required.

</details>

---

<p align="center">
  <sub>Made with care for old devices · <a href="https://physmathdev.github.io/physmath/">physmathdev.github.io/physmath</a></sub>
</p>