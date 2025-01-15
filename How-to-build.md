Last update 2025-01-15: Support Patches v5.x.x

## Contents

- [Method 1. Using ReVanced Manager (Android)](#method-1-using-revanced-manager-android)
- [Method 2. Using Revancify (Android)](#method-2-using-revancify-android)
- [Method 3. Using RVX Builder (PC/Android)](#method-3-using-rvx-builder-pcandroid)
- ~~Method 4. Using auto-cli (PC)~~
- [Method 5. Using ReVanced CLI (PC)](#method-5-using-revanced-cli-pc)
- [Rooted](#rooted)

## Method 1. Using ReVanced Manager (Android)

Any of these manager are available:

• ReVanced Manager (Android 8.0+)  
https://github.com/ReVanced/revanced-manager/releases/latest

• RVX Manager (Android 8.0+)  
https://github.com/inotia00/revanced-manager/releases/latest

• ~~ReVanced Manager for Android 5-7 (fork)~~  
~~https://github.com/kitadai31/revanced-manager-android5-7~~  
↑ This is Currently unavailable. See [this announcement](https://github.com/kitadai31/revanced-patches-android6-7/releases/tag/v5.2.1).  
Please wait for update.

Using official/RVX Manager on other Android 8.0+ devices is an option.  
Change alternative source to `kitadai31` and `revanced-patches-android6-7`, and patch on Android 8.0+, then save the patched apk, and move it to the Android 6-7 device.

### Steps

1. Download YouTube 17.34.36 APK from APKMirror. (Just download. DO NOT install it.)  
https://www.apkmirror.com/apk/google-inc/youtube/youtube-17-34-36-release/youtube-17-34-36-2-android-apk-download/
2. Download and install ReVanced Manager
3. (Only if you are not using kitadai31's fork manager) Open [Settings] tab and open [Alternative source] settings
3. (Only if you are not using kitadai31's fork manager) Set `Patches organization` to `kitadai31` and `Patches source` to `revanced-patches-android6-7`
3. (Only if you are not using kitadai31's fork manager) Wait several seconds for completing a patches download, then restart the app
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

## Method 2. Using Revancify (Android)
Revancify is a TUI wrapper for Revanced CLI, developed by decipher3114.  
It's available on Android device.

https://github.com/decipher3114/Revancify

For Android 7.x, use the official Termux (GitHub or F-droid), not Termux Monet.

> **How to use Termux on Android 6.0?**  
Use official Termux 0.119.0-beta.1 above.  
There are Android 5 versions.  
https://github.com/termux/termux-app/releases

## Method 3. Using RVX Builder (PC/Android)
RVX Builder is a GUI software to build ReVanced apps. Originally developed by reisxd, and forked by inotia00.

See "How to use" section of this page:  
https://github.com/inotia00/rvx-builder

Before press "Start Patching" button, Press the Settings button and change the source settings according to this image.

<img src="https://github.com/user-attachments/assets/9dd31650-e6e4-4369-a4ce-b18b1ef058a4" width="480">

In patches selection screen, [Select All] button means "Select all default patches".  
So you should click this button at first.

<img src="https://github.com/kitadai31/revanced-patches-android6-7/assets/90122968/e3bd2cd1-2bf3-4dec-9755-010fbfcfefb6" width="360">

## ~~Method 4. Using auto-cli (PC)~~
~~A bat file to run ReVanced CLI easily.~~

~~auto-cli: ReVanced CLI Automation~~  
~~https://github.com/taku-nm/auto-cli~~

auto-cli was deprecated. For PC, Use RVX Builder instead.

## Method 5. Using ReVanced CLI (PC)

The manual patching method on PC.

kitadai31 CLI fork is discontinued. Use official or inotia00's ReVanced CLI.

https://github.com/ReVanced/revanced-cli/releases/latest  
https://github.com/inotia00/revanced-cli/releases/latest

Download these:

- CLI
- Patches .rvp file
- YouTube APK (https://www.apkmirror.com/apk/google-inc/youtube/youtube-17-34-36-release/youtube-17-34-36-2-android-apk-download/)

※ At patches v5.2.1, revanced-patcher (internal library) has been migrated to v20+ and ReVanced Integrations is merged into Patches.  
So, Integrations are no longer needed.

Then, run the command like this:

```
java -jar revanced-cli-5.x.x-all.jar patch youtube_17.34.36.apk -p patches-5.x.x.jar
```

See option `-h` for other available options.

## Rooted
If you are using a rooted device: [How to build (Rooted)](https://github.com/kitadai31/revanced-patches-android6-7/wiki/How-to-build-(Rooted))