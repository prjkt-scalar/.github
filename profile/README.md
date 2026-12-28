<div align="center">

<a href="https://prjkt-scalar.github.io/"><img src="https://raw.githubusercontent.com/prjkt-scalar/manifest/17/assets/scalar.jpg" alt="Project Scalar" width="100%"></a>

[![Android](https://raw.githubusercontent.com/prjkt-scalar/.github/main/profile/badges/android.svg)](https://github.com/prjkt-scalar/manifest/tree/17)
[![LineageOS](https://raw.githubusercontent.com/prjkt-scalar/.github/main/profile/badges/lineageos.svg)](https://github.com/LineageOS)
[![Downloads](https://raw.githubusercontent.com/prjkt-scalar/.github/main/profile/badges/downloads.svg)](https://github.com/prjkt-scalar/ota/releases)
[![Devices](https://raw.githubusercontent.com/prjkt-scalar/.github/main/profile/badges/devices.svg)](https://github.com/prjkt-scalar/official_devices)

</div>

Project Scalar
--------------

Custom ROM based on LineageOS, built without Google apps. The current version is Lawrence,
based on Android 17.

Website: [prjkt-scalar.github.io](https://prjkt-scalar.github.io/)

Features
--------

Most of the work is under the screen:

- Speed: the Android runtime and the C library are built with O3, and every processor core gets its
  own memory pool
- Security: memory and kernel protections from GrapheneOS, and an Updater that refuses packages for
  another phone
- Privacy: no Google apps, Cloudflare instead of Google DNS, and no statistics for LineageOS
- Stability: fixes for memory leaks and crashes across the system

On the screen there is Magnitude, our settings for the clock, look, screen, sound and privacy, along
with per-app volume, icon packs, face unlock and a freeform sidebar.

[Read more about the features](https://prjkt-scalar.github.io/features/)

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

- [Website](https://prjkt-scalar.github.io/)
- [Devices and downloads](https://prjkt-scalar.github.io/devices/)
- [Manifest](https://github.com/prjkt-scalar/manifest)
- [Magnitude](https://github.com/prjkt-scalar/android_packages_apps_Magnitude)
- [Become a maintainer](https://github.com/prjkt-scalar/official_devices#adding-a-device)
- [Credits](https://github.com/prjkt-scalar/manifest#credits)
