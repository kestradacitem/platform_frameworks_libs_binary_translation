# kbandroid — Digitalis on a Linux desktop

Run and install Android apps, including **ARM64-only** ones, on an x86_64 Linux laptop.
It uses the same open translator that [OpenBook](https://github.com/Mhsbrian/OpenBook) ships,
Digitalis (this repository, Apache-2.0), as the native bridge of a stock AOSP Android 17 x86_64
emulator image. The image has no ARM support of its own.

Tested on 2026-11-28: CachyOS with Hyprland on an ASUS ROG Zephyrus G14 GA403 (Ryzen AI 9 HX 370, Radeon 890M).
The bundle is `android17-2026-11-23-5d66dd11` from DigitalisX64/digitalis_prebuilts.

| ARM64-only app | Result |
|---|---|
| VLC 3.7.1 (arm64-v8a) | runs (welcome screen, JIT translating) |
| KOReader 2026.07.1 (arm64, LuaJIT + MuPDF) | runs, renders documents |
| Termux 0.118.3 (arm64) | app runs; its bootstrap's `id -u` via `$PATH` fails (`Unable to get realpath of id`). The same happens on Google's libndk_translation. |

## Setup
1. Android SDK in `~/Android/Sdk`: `cmdline-tools/latest`, `emulator`, `platform-tools`,
   `system-images;android-37.0;default;x86_64`.
2. `avdmanager create avd -n kbandroid -k "system-images;android-37.0;default;x86_64" -d medium_tablet`
3. Unpack the prebuilt bundle to `~/Android/digitalis/digitalis-prebuilts`, then run `kbandroid-setup-bridge`.
4. Use `kbandroid` to open Android, and `kbandroid-install app.apk` or double-click an `.apk` to install.

## Gotchas found
- **umask 027 hosts:** the unpacked bundle files end up 0640, so zygote children (app uids) abort with
  `native_bridge_initialize: unable to open "/system/bin/arm64/app_process64": Permission denied`.
  The setup script now forces them world-readable.
- **ABI list:** init takes `ro.product.cpu.abilist` from the *first* partition in property_source_order,
  which is odm. Patching only vendor leaves `x86_64`, and ARM APKs fail with `INSTALL_FAILED_NO_MATCHING_ABIS`.
  Patch odm, vendor/odm, system and vendor.
- **Graphics on emulator 37.3.x with the 37.0 image:** without `-feature GLDirectMem,HasSharedSlotsHostMemoryAllocator`
  the guest mapper asserts `!hasReadColorBufferDma`. That crashes `screencap`, apps and system_server
  (TaskSnapshot), which in turn kills every app.
- Always boot with `-writable-system`. The bridge lives in the system overlay, and a `-wipe-data` removes it.
- No 32-bit ARM (armeabi-v7a) guest. Apps that ship only armeabi-v7a cannot be installed.

## Update: window, rotation and Google Play
- **Window:** the emulator runs headless and the display is **scrcpy**, a native Wayland window. Mouse clicks don't reliably reach the emulator's own XWayland window under Hyprland.
- **Rotation:** on tablet-size screens Android 16+ ignores the orientation an app asks for and fixed-rotates the display. Fixed with `wm set-ignore-orientation-request false` and `wm fixed-to-user-rotation disabled`. The launcher also resizes the window whenever scrcpy logs a new texture size. Run scrcpy under `stdbuf -oL` so it logs line by line.
- **Google Play:** `kbandroid-play` runs a second AVD from Google's `google_apis_playstore` image, which uses Google's libndk_translation. That image can't be rooted, so Digitalis can't be added to it.
- More ARM-only apps verified: TapTap 3.56.9 and a Unity game installed through TapTap.

## Update: Google sign-in in the Digitalis Android
- The AVD now uses `system-images;android-37.0;google_apis;x86_64` instead of `default`. It's a userdebug build, so root
  and `-writable-system` still work, and it carries Google Play Services (GMS 26.11) and a Google account authenticator.
  The setup script replaces the image's `libndk_translation` with Digitalis, as OpenBook's install.sh does.
- Play Store on this image is only a 1.8 stub. Google Play Games was installed through Aurora Store, for games that sign in with Play Games.
- Shutdowns are now clean (`sync` + `reboot -p`). `emu kill` straight after `adb install` lost the freshly installed apps.
