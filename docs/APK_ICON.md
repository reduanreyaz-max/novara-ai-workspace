# APK launcher icon — developer instructions (IMPORTANT)

## Why the logo may not show in a converted APK
Many website-to-APK converters **ignore `manifest.webmanifest`**, and some
ignore SVG icons. If the converter does not read the web manifest, the APK
keeps the converter's default icon. That is the most likely cause if the
NextGen logo does not appear — it does not mean the logo files are missing.
Fix: set the icon natively in the Android project as below (do not rely on
the web manifest alone). The web manifest now also lists PNG icons
(192/512, maskable) for converters that do read it.

## Ready-made Android resources (copy as-is)
Copy the included `android/app/src/main/res/` folders into the Android
project's `app/src/main/res/` (merge, replace same-named files):
- `mipmap-mdpi/hdpi/xhdpi/xxhdpi/xxxhdpi/ic_launcher.png` + `ic_launcher_round.png`
  (48/72/96/144/192 px legacy icons)
- same folders: `ic_launcher_foreground.png` + `ic_launcher_background.png`
  (108/162/216/324/432 px adaptive layers, safe-zone padding included —
  circle/squircle/box launcher masks will not cut the emblem)
- `mipmap-anydpi-v26/ic_launcher.xml` + `ic_launcher_round.xml`
  (adaptive-icon definitions pointing at the layers above)

## AndroidManifest.xml (app module)
```xml
<application
    android:icon="@mipmap/ic_launcher"
    android:roundIcon="@mipmap/ic_launcher_round"
    ... >
```
If the project uses Capacitor/Cordova/TWA, still set these attributes and
copy the res folders into the generated Android project, then rebuild —
regenerating the platform can overwrite them, so re-copy after `cap sync`
if the icon reverts. Uninstall the old APK before testing (launchers cache
icons), then install fresh and check the home screen.

## Source files
- Color logo: `assets/nextgen-logo.png` / `.svg`
- White on black: `assets/logo-white.png` / `.svg`
- Black on white: `assets/logo-black.png` / `.svg`
- Adaptive layers: `assets/icons/adaptive-foreground-*.png`,
  `assets/icons/adaptive-background-*.png` (432x432)
- PWA icons: `assets/icons/icon-192.png`, `icon-512.png`,
  `maskable-192.png`, `maskable-512.png`
