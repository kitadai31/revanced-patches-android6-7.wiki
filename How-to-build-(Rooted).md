If you are rooted, you can use the "Mount" install method.  
This can avoid all Google's ReVanced detections.

You must exclude "client-spoof" and "microg-support" patch for Mount install.

### ReVanced Manager for Android 6-7

1. Install YouTube 17.34.36 apk
2. Open Manager
3. Tap "Select an application"
4. **Select "YouTube" directly (Don't use [Storage] button)**
5. Exclude two patches
6. Patch

### Revancify and RVX Builder
It is easy. Just use it.

### After mount installed
You have to detach YouTube from Play Store updates. (Play store brakes mounted apps)

Use one of these.  
https://github.com/j-hc/zygisk-detach  
https://github.com/Xposed-Modules-Repo/ru.mike.updatelocker

<!--
## Contents

- [Method 1. Using "ReVanced Manager builds for Android 6-7"](#method-1-using-revanced-manager-builds-for-android-6-7)
- [Method 2. Using Revancify (Android)](#method-2-using-revancify-android)
- [Method 3. Using RVX Builder (PC/Android)](#method-3-using-rvx-builder-pcandroid)
- [Method 4. Using ReVanced CLI (PC)](#method-4-using-revanced-cli-pc)

## Method 1. Using "ReVanced Manager builds for Android 6-7"

### Steps

1. Download YouTube 17.34.36 APK and **install it.**  
https://www.apkmirror.com/apk/google-inc/youtube/youtube-17-34-36-release/youtube-17-34-36-2-android-apk-download/
2. Download ReVanced Manager for A6-7  
https://github.com/kitadai31/revanced-manager-android6-7
3. Open [Settings] > [Sources]
4. Change three items

| Setting | value |
| ---- |---- |
| Patches organization | kitadai31 |
| Patches source | revanced-patches-**root** |
| Integrations organization | kitadai31 |
| Integrations source | *(no change)* |

<img src="https://user-images.githubusercontent.com/90122968/230283820-dd55a454-6267-43dc-a6c0-eb1b6f5f4e15.png" width="240"><br>

5. Restart Manager (important)
6. Open [Patcher]
7. Tap [Select an application] and choose YouTube directly. (Don't tap [Storage] button)

<img src="https://user-images.githubusercontent.com/90122968/231641318-56b4bf51-b828-4ad3-b7fd-f59f8e14bb67.png" width="240"><br>

8. Open [Select patches]

9. Tap **[Default]** button at first. Then you must unselect these patches:  
- **Client Spoof**
- **MicroG Support**
- **Spoof Player Parameter**

10. Tap [Patch] button.

cf. https://github.com/inotia00/revanced-documentation/wiki/Method-3.-Using-official-ReVanced-Manager-(Android)

> If you got `(exit code = 135)` error while patching, your device is ARMv7 (32bit) and not supported.

## Method 2. Using Revancify (Android)

Same as nonroot, besides you must remove three patches.  
https://github.com/decipher3114/Revancify

Make sure to Revancify shows "Rooted: true" at the top of screen.

## Method 3. Using RVX Builder (PC/Android)

(PC) https://github.com/inotia00/rvx-builder/releases/latest  
(Android) https://github.com/inotia00/rvx-builder/wiki/How-to-use-rvx-builder-on-Android

Change source settings as this image.

<img src="https://github.com/kitadai31/revanced-patches-android6-7/assets/90122968/cb3a9223-65e7-4165-b8f5-ff84e23ba92a" width="360">

※ Original Reis's ReVanced Builder is not compatible with the latest patches. Use RVX Builder!

## Method 4. Using ReVanced CLI (PC)
https://github.com/revanced/revanced-cli

- 📲 Install YouTube 17.34.36 apk on your device as normally

- ⚡ Setup ADB

1. Ensure that ADB is working and you have root permissions

   ```bash
   adb shell su -c exit
   ```

2. Get your device's serial

   ```bash
   adb devices
   ```

- 👾 Use ReVanced CLI to patch an APK file but install with root permissions

  ```bash
  java -jar revanced-cli-3.x.x-all.jar \
   patch youtube_17.34.36.apk
   -b revanced-patches-2.160.x.jar \
   -m revanced-integrations-0.96.x.apk \
   -e client-spoof \
   -e microg-support \
   -e spoof-player-parameters \
   -o patched-output.apk \
   --device-serial <device-serial> \
   --mount
  ```
-->