# About using RVX Music on Android 5.0 - 7.1

This fork doesn't have patches for YT Music.

For YT Music, use the RVX anddea Patches.  
https://github.com/anddea/revanced-patches

It supports YT Music `v6.20.51` (Last version for Android 5-6), and `v6.42.55` (Last version for Android 7).

> [!NOTE]
> The inotia00's original RVX patches are no longer working.  
> In August 2026, YouTube began restricting the use of older YT Music app versions (6.xx.x–7.xx.x). To work around this, you need to switch to anddea, which has "Spoof app version" feature.

## YouTube Music support status

As of September 2024, the latest YouTube Music is supporting Android 8.0+.

Android 5.0-6.0 was supported up to **v6.20.51**.  
Android 7.x was supported up to **v6.42.55**.

Therefore, you have to download this version of YouTube Music APK for these old Android versions.

# How to patch

How to patch RVX anddea Music for Android 5.0-7.1 devices?  
There are several methods.

## Method 1. Use Morphe Manager on Android 8.0+ devices

Use Morphe Manager on other Android 8.0+ devices to patch YT Music APK (v6.20.51 or v6.42.55).

Download Morphe Manager  
https://morphe.software/

Add anddea patches to the manager.  
Press the [Patch sources] button at the bottom left of the screen, then add `https://github.com/anddea/revanced-patches` as a remote source URL.

Then patch the YT Music APK.

After patching is completed, press the save [💾] button to save a apk, and move it to the target device.

## 2. Revancify-Xisr or Enhancify
Termux supports Android 7.0+, so those Revancify might be usable for patching on Android 7.x devices.

Enhancify  
https://github.com/Graywizard888/Enhancify

Revancify-Xisr  
https://github.com/Xisrr1/Revancify-Xisr

(I don't know if it supports the latest version of the Morphe CLI.)

> `Android-5` version of Termux cannot be used because it doesn't have a Java JDK package!

## 3. Morphe Desktop
Use Morphe Desktop CUI or GUI on a PC.  
https://github.com/MorpheApp/morphe-desktop

Termux also can run Morphe Desktop (CUI Only).