## Contents

- [Method 1. Using "ReVanced Manager for Android 5-7" (Android)](#method-1-using-revanced-manager-for-android-5-7-android)
- ~~Method 2. Using official ReVanced Manager on Android 8.0+ device~~
- ~~[Method 3. Using Revancify (Android)](#method-3-using-revancify-android)~~
- [Method 4. Using RVX Builder (PC/Android)](#method-4-using-rvx-builder-pcandroid)
- ~~Method 5. Using auto-cli (PC)~~
- [Method 6. Using ReVanced CLI (PC)](#method-6-using-revanced-cli-pc)
- [Rooted](#rooted)

## Before building
Install ReVanced GmsCore for non-root users. [Details](https://github.com/kitadai31/revanced-patches-android6-7/releases/tag/v2.160.9)


## Method 1. Using "ReVanced Manager for Android 5-7" (Android)

ReVanced Manager for Android 5-7 (fork)  
https://github.com/kitadai31/revanced-manager-android5-7

### Steps

1. Download YouTube 17.34.36 APK from APKMirror. (Just download. DO NOT install it.)  
https://www.apkmirror.com/apk/google-inc/youtube/youtube-17-34-36-release/youtube-17-34-36-2-android-apk-download/
2. Download ReVanced Manager for Android 5-7
3. Open [Patcher] tab
4. Open [Select an application]
5. Tap [Storage] button and choose the APK which you downloaded in step 1.

<img src="https://user-images.githubusercontent.com/90122968/231641318-56b4bf51-b828-4ad3-b7fd-f59f8e14bb67.png" width="240"><br>

After selected APK, make sure it is displayed like this.

<img src="https://user-images.githubusercontent.com/90122968/232420305-6822b17c-0adc-470e-9d99-457463909d32.png" width="240"><br>
6. Tap [Patch] button.

After patching is completed, I recommend saving the patched APK from [💾] button.

### Troubleshooting

Q. Can I patch on ARMv7 (32bit) devices?  
A. Yes.  Since v1.17.5, ARMv7 is supported.

Q. After patched, while installing the patched APK, the installer dialog suddenly disappear and install failed.  
A. The new patched apk may be conflicting with already installed version of RVX.   
Save the patched APK -> close Manager -> uninstall installed RVX -> install saved new apk

## ~~Method 2. Using official ReVanced Manager on Android 8.0+ device~~
Deprecated.  
Because my patch is not compatible with the latest official ReVanced Manager. (v1.9.5 was the last compatible version)

Please use the Method 1 regardless of whether the device used for patching is below Android 8.0.  
Our "ReVanced Manager for Android 5-7" supports the latest Android versions (even Android 15).

Patching on newer devices is a good option if your A6-7 device is low-end.  
Let's patch fast on newer devices, and move the patched APK to your A6-7 device.

## Method 3. Using Revancify (Android)
~~Revancify is a TUI wrapper for Revanced CLI developed by decipher3114.~~  
~~It's available on Android device.~~

~~https://github.com/decipher3114/Revancify~~

**Not compatible now!!!**  
**Use RVX Builder instead!**

Advantages:

- Patching time is faster than ReVanced Manager
- User-friendly process (Auto download apk, auto save patched apk, ...)
- less errors
- Better rooted install support

Disadvantages:

- it uses 1GB of storage (including Termux itself). Manager takes only 100MB.

## Method 4. Using RVX Builder (PC/Android)
RVX Builder is a GUI software to build ReVanced apps. Originally developed by reisxd, and forked by inotia00.

(PC) https://github.com/inotia00/rvx-builder/releases/latest  
(Android) https://github.com/inotia00/rvx-builder/wiki/How-to-use-rvx-builder-on-Android

Before press "Start Patching ->" button, Press the Settings button and change the source settings according to this image.

<img src="https://github.com/kitadai31/revanced-patches-android6-7/assets/90122968/3801cf29-1fe4-427f-ac39-5a0bc218a206" width="360">

※ Original Reis's ReVanced Builder is not compatible with the latest patches. Use RVX Builder!

In patches selection screen, [Select All] button means "Select all default patches".  
So you should click this button at first.

<img src="https://github.com/kitadai31/revanced-patches-android6-7/assets/90122968/e3bd2cd1-2bf3-4dec-9755-010fbfcfefb6" width="360">

## ~~Method 5. Using auto-cli (PC)~~
~~A bat file to run ReVanced CLI easily.~~

~~auto-cli: ReVanced CLI Automation~~  
~~https://github.com/taku-nm/auto-cli~~

auto-cli was deprecated. For PC, Use RVX Builder instead.

## Method 6. Using ReVanced CLI (PC)

ReVanced CLI (fork)  
https://github.com/kitadai31/revanced-cli

This fork is recommended for my patches. (It fixed some issues.)

Download these:

https://github.com/kitadai31/revanced-cli/releases  
https://github.com/kitadai31/revanced-patches-android6-7/releases  
https://github.com/kitadai31/revanced-integrations/releases  
https://www.apkmirror.com/apk/google-inc/youtube/youtube-17-34-36-release/youtube-17-34-36-2-android-apk-download/

Then, run the command like this:

```
java -jar revanced-cli-3.x.x-all.jar patch youtube_17.34.36.apk -b revanced-patches-2.160.x.jar -m revanced-integrations-0.96.x.apk -p -o youtube_revanced_17.34.36.apk
```

See option `-h` for other available options.

## Rooted
If you are using a rooted device: [How to build (Rooted)](https://github.com/kitadai31/revanced-patches-android6-7/wiki/How-to-build-(Rooted))