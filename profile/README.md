<div align="center">

<a href="https://github.com/prjkt-scalar/manifest"><img src="https://raw.githubusercontent.com/prjkt-scalar/manifest/17/assets/scalar.png" alt="Project Scalar" width="100%"></a>

[![Android](https://raw.githubusercontent.com/prjkt-scalar/.github/main/profile/badges/android.svg)](https://github.com/prjkt-scalar/manifest/tree/17)
[![LineageOS](https://raw.githubusercontent.com/prjkt-scalar/.github/main/profile/badges/lineageos.svg)](https://github.com/LineageOS)
[![Downloads](https://raw.githubusercontent.com/prjkt-scalar/.github/main/profile/badges/downloads.svg)](https://github.com/prjkt-scalar/ota/releases)
[![Devices](https://raw.githubusercontent.com/prjkt-scalar/.github/main/profile/badges/devices.svg)](https://github.com/prjkt-scalar/official_devices)

</div>

Project Scalar
--------------

Custom ROM based on LineageOS, built without Google apps.

Features
--------

- Magnitude, our settings for the clock, look, screen, sound and privacy
- Dot matrix lock screen clock that moves with music and charging
- Music cover on the lock screen
- Access map of the apps that used your location, camera or microphone
- Per-app volume
- Icon packs and themed icons
- Screen-off animations
- Face unlock
- Freeform sidebar
- Clipboard auto clear

Branches
--------

| Branch | Android | Codename | Status |
|---|---|---|---|
| [`17`](https://github.com/prjkt-scalar/manifest/tree/17) | 17 | Lawrence | Active |

Build
-----

```
repo init -u https://github.com/prjkt-scalar/manifest -b 17 --git-lfs
repo sync
source build/envsetup.sh
brunch <codename>
```

Device bringup and signing are covered in the [manifest](https://github.com/prjkt-scalar/manifest#bringing-up-a-device).

Links
-----

- [Manifest](https://github.com/prjkt-scalar/manifest)
- [Magnitude](https://github.com/prjkt-scalar/android_packages_apps_Magnitude)
- [Become a maintainer](https://github.com/prjkt-scalar/official_devices#adding-a-device)
- [Credits](https://github.com/prjkt-scalar/manifest#credits)
