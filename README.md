# physmath — Cydia repository

<p align="center"><img src="CydiaIcon.png" width="240" alt="physmath repository icon"></p>

Personal Cydia / Sileo repository hosted on GitHub Pages. The icon is a little
tribute to Tesla and Einstein — science and curiosity.

## Add the source

Source URL:

```
https://physmathdev.github.io/physmath/
```

Add it in Cydia, Sileo, Zebra or Installer.

## Packages

| Package | Version | Description |
| --- | --- | --- |
| [FemboyTerminal](depictions/femboyterminal/) | 1.0.4 | Pink **Material 3 Expressive** terminal for **iOS 6–10**, rebuilt from MobileTerminal 520-2. The pink boykisser cat sits behind the console in both themes (1.0.1 makes it clearly visible on the dark theme too), the 16-colour ANSI palette and all chrome use tonal M3 surfaces with pill-shaped rows, and the bundled **JetBrains Mono** typeface renders the terminal and the UI — now registered at runtime and forced through the terminal's font hook (1.0.1+). Includes a cropped pink icon, matching iPhone/iPad launch screens, and a **Theme** row under Preferences → Theme (dark by default, light optional, applied live). Conflicts with and replaces `mobileterminal` / `mobileterminal-applesdk`, and needs MobileSubstrate. 1.0.4 is a diagnostic build: it adds sandbox-bypass entitlements so the shell can fork a PTY on iOS 6–10. |
| [oldtube](depictions/oldtube/) | 2.1.1 | Full YouTube client for **iOS 7–10**, built on the classic YouTube app 2.0.0, with sign-in, home feed, subscriptions, search, playlists, comments and up to 1080p. 2.1.1 finishes the **Material 3 Expressive** theme: the watch screen and the in-player settings sheet are now full M3 (tonal metadata panel, circular tonal like/dislike/report buttons, flat share bar, rounded related cards, and a 28pt bottom sheet with a drag handle), and the accent is **YouTube red** in both light and dark instead of violet (the Dark Theme switch picks light or dark). It keeps 2.1.0's pinch-to-zoom on the video (up to 4×) and the 0.25×–2× playback-speed menu in the in-player gear (including slow motion), the pre-cropped rounded icon, the bundled LightKit sign-in browser and the app name **OldTube**. Watch history still does not work. |
| [oldtube (iOS 6)](depictions/oldtube/) | 2.1.3 | Full client for **iOS 6**, built on the classic YouTube app 1.4.0. 2.1.3 makes playback reliable while YouTube is rejecting the SABR attestation token: the default video stream is the **Android client** (clean 360p, no token), and the tap-to-show control bar with the gear no longer gets stuck hidden. Choose “HQ (web)” in Settings → OldTube → Video Stream to try the SABR/HD path. It keeps 2.1.0's playback-speed menu (0.25×–2×, including slow motion), skeuomorphic light/dark themes, pinch-to-zoom, the skeuomorphic in-player gear, a pre-cropped rounded icon, the bundled LightKit browser and the light/dark switch in Settings → OldTube. 2.1.2, 2.1.1, 2.1.0 and 2.0.0 for iOS 6 stay available in the repository. Conflicts with the other oldtube packages; install the one that matches your iOS version. |
| [oldtube (iOS 5)](depictions/oldtube/) | 2.1.3 | The **iOS 5** build. The classic YouTube 1.4.0 app was linked against the iOS 6 SDK and crashed on launch on iOS 5; its executable is patched (flat-namespace imports, a stack-based entry point, non-PIE) and shipped with a small compatibility shim that supplies the iOS 6 runtime pieces iOS 5 lacks (dispatch/ARC, subscripting, NSUUID, the AVAudioSession constants). 2.1.3 makes playback reliable while YouTube is rejecting the SABR attestation token (default stream is now the token-free Android 360p client) and fixes the tap-to-show control bar with the gear, on top of 2.1.0's skeuomorphic light/dark themes, pinch-to-zoom and playback-speed menu. It also renames the app to **OldTube**, shows the oldtube icon on the launch screen, and drops the in-app Dark Theme row (the Settings-app switch remains). Conflicts with the other oldtube packages. |
| NoVibrate | 1.0.0 | Disables all vibration on **iOS 6** (iPhone 5, iPhone5,1/iPhone5,2). Blocks the vibrator inside `mediaserverd`, so ring, silent, alert, app, ring/silent-switch, charging and call vibrations are all suppressed while every sound keeps working. Requires MobileSubstrate; `mediaserverd` is restarted on install. |

## Adding or updating packages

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

## Layout

```
├── CydiaIcon.png        # repo icon shown in Cydia/Sileo
├── Packages             # package index (generated)
├── Packages.gz          # compressed index (generated)
├── Packages.bz2         # compressed index (generated)
├── Release              # repo metadata (generated)
├── debs/                # .deb packages
├── depictions/          # package description pages
├── index.html           # web landing page with "Add to ..." links
└── update_repo.py       # index generator
```

The repository is unsigned. Cydia/Sileo will show a warning about a missing
signature, which is normal for a personal source; packages still install.
