## Contents

- [Method 1. Using "ReVanced Manager builds for Android 6-7"](#method-1-using-revanced-manager-builds-for-android-6-7)
- [Method 2. Using official ReVanced Manager on Android 8.0+ device](#method-2-using-official-revanced-manager-on-android-80-device)
- [Method 3. Using Revancify (Android)](#method-3-using-revancify-android)
- [Method 4. Using RVX Builder (PC/Android)](#method-4-using-rvx-builder-pcandroid)
- [Method 5. Using ReVanced CLI (PC)](#method-5-using-revanced-cli-pc)

## Method 1. Using "ReVanced Manager builds for Android 6-7"
I have successfully made ReVanced Manager work on Android 6 & 7!

ReVanced Manager builds for Android 6-7 by kitadai31  
https://github.com/kitadai31/revanced-manager-android6-7

Using this modified version of ReVanced Manager, you can build YouTube ReVanced easily on your A6/7 device alone.

> [For Android 6.0]   
When running Manager on A6.0, please exclude **`Overlay Buttons`** patch.  
This patch causes `(exit code = 1)` error while compiling resources.
>
> If you want the overlay buttons feature, please use another build method.

### Steps

1. Download YouTube 17.34.36 APK from APKMirror. (Just download. DO NOT install it.)  
https://www.apkmirror.com/apk/google-inc/youtube/youtube-17-34-36-release/youtube-17-34-36-2-android-apk-download/
2. Download ReVanced Manager
3. Open [Settings] > [Sources]
4. Change three items

| Setting | value |
| ---- |---- |
| Patches organization | kitadai31 |
| Patches source | revanced-patches-android6-7 |
| Integrations organization | kitadai31 |
| Integrations source | *(no change)* |

<img src="https://user-images.githubusercontent.com/90122968/230283820-dd55a454-6267-43dc-a6c0-eb1b6f5f4e15.png" width="240"><br>

5. **Restart Manager (important)**
6. Open [Patcher]
7. Tap [Storage] button and choose the APK which you downloaded in step 1.

<img src="https://user-images.githubusercontent.com/90122968/231641318-56b4bf51-b828-4ad3-b7fd-f59f8e14bb67.png" width="240"><br>

After selected APK, make sure it is displayed like this.

<img src="https://user-images.githubusercontent.com/90122968/232420305-6822b17c-0adc-470e-9d99-457463909d32.png" width="240"><br>

8. Open [Select patches]

9. Tap **[Default]** button at first. Then customize the patches as you want.  

10. Tap [Patch] button.

cf. https://github.com/inotia00/revanced-documentation/wiki/Method-3.-Using-official-ReVanced-Manager-(Android)

> If you got `(exit code = 135)` error while patching, your device is ARMv7 (32bit) and not supported.

## Method 2. Using official ReVanced Manager on Android 8.0+ device
If you have other Android 8.0+ device, you can use official ReVanced Manager in order to build ReVanced for Android 6 or 7.  
If your device is high-spec, this is much faster than building on old device.

The procedure is the same as Method 1.  
After patch is completed, tap "Export APK" or "Share APK" in 3-dots menu and transfer it to your A6/7 device.

※ Compatible ReVanced Manager: latest (As of August 5)  
https://github.com/revanced/revanced-manager/releases/latest

## Method 3. Using Revancify (Android)
Revancify is a TUI wrapper for Revanced CLI developed by decipher3114.  
It's available on Android device.

https://github.com/decipher3114/Revancify

Advantages:

- Patching time is faster than ReVanced Manager
- Edit patch options (customize package name, app name, background color, ...)
- User-friendly process (Automatically download apk, auto save patched apk, ...)
- Reduce APK size (only leave arm64 native binary by --rip-lib)
- less errors

Disadvantages:

- it uses 1GB of storage (including Termux itself), though Manager takes only 100MB. This is painful for poor storage devices.

## Method 4. Using RVX Builder (PC/Android)
RVX Builder is a GUI software to build ReVanced apps. Originally developed by reisxd, and forked by inotia00.

(PC) https://github.com/inotia00/rvx-builder/releases/latest  
(Android) https://github.com/inotia00/rvx-builder/wiki/How-to-use-rvx-builder-on-Android

Change source settings as this image.

<img src="https://github.com/kitadai31/revanced-patches-android6-7/assets/90122968/cb3a9223-65e7-4165-b8f5-ff84e23ba92a" width="360">

※ Original Reis's ReVanced Builder is not compatible with the latest patches. Use RVX Builder!

## Method 5. Using ReVanced CLI (PC)
https://github.com/revanced/revanced-cli

```
java -jar revanced-cli-3.x.x-all.jar patch youtube_17.34.36.apk -b revanced-patches-2.160.x.jar -m revanced-integrations-0.96.x.apk -p -o youtube_revanced_17.34.36.apk
```