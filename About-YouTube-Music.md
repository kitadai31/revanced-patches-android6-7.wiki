# About using RVX Music on Android 5.0 - 7.1

This fork doesn't have patches for YT Music.

For YT Music, use the inotia00's original latest RVX Patches.  
https://github.com/inotia00/revanced-patches

It works well on Android 5.0+.

Since from RVX Patches [v.4.14.1](https://github.com/inotia00/revanced-patches/releases/tag/v4.14.1) (2024-09-29), YT Music `v6.20.51` (Final version for Android 5.0-6.0) is supported by RVX again.  
So RVX Music now supports Android 5.0-6.0.

## YouTube Music support status

As of September 2024, the latest YouTube Music is supporting Android 8.0+.

Android 5.0-6.0 was supported up to **v6.20.51**.  
Android 7.x was supported up to **v6.42.55**.

Therefore, you have to download this version of YouTube Music APK for these old Android versions.

## How to patch YT Music APK for Android 5.0-7.1 devices?

Currently, RVX Manager only supports Android 8.0+.

> **kitadai31/revanced-manager-android5-7 is not compatible with official RVX Patches!**

So, there are several ways.

### 1. Use RVX Manager on Android 8.0+ devices

Use RVX Manager on other Android 8.0+ devices to patch YT Music APK (v6.20.51 or v6.42.55).

https://github.com/inotia00/revanced-manager/releases

Before start patching, turn off **"Require suggested app version"** from settings.  
This is needed to select old supported versions APK such as `v6.20.51` or `v6.42.55`.

Then patch RVX to v6.20.51 or v6.42.55.

After patching is completed, press the save [💾] button to save a apk, and move it to the target device.

### 2. Revancify or RVX Builder
Termux supports Android 5.0+, so Revancify or RVX Builder are available on Android 5.0-7.1 devices.

Revancify  
https://github.com/decipher3114/Revancify

RVX Builder  
https://github.com/inotia00/rvx-builder/wiki/How-to-use-rvx-builder-on-Android

For Android 5.0-6.0, download Termux from here:  
https://github.com/termux/termux-app/releases

RVX Builder also supports PC, so patching on PC is an option.  
https://github.com/inotia00/rvx-builder/releases/latest

### 3. ReVanced CLI
Of course, you can patch with revanced-cli manually.