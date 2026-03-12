If you are rooted, you can use the "Mount" install method.  
This method can avoid all Google's ReVanced detections.  
No MicroG needed.

You must exclude the following patches for Mount install:

- `GmsCore support`
- `Spoof streaming data`

### ReVanced Manager for Android 6-7

1. Install YouTube 17.34.36 apk
2. Open Manager
3. Tap "Select an application"
4. **Select "YouTube" directly (Don't use [Storage] button)**
5. Exclude two patches
6. Patch

### Revancify and RVX Builder
It is easy. Just use it.  
If you are using RVX Builder on PC, connect the device with ADB before launch RVX Builder.

### ReVanced CLI
First, install YouTube 17.34.36 apk on your device normally.  
Connect with ADB before use CLI (run "adb devices"), then patch with `--mount` option  
Use `-d` option to disable the two patches

## After mount installed:
You have to detach YouTube from Play Store updates. (Play store brakes mounted apps)

Use one of these.  
https://github.com/j-hc/zygisk-detach  
https://github.com/Xposed-Modules-Repo/ru.mike.updatelocker  
https://github.com/Dr-TSNG/Hide-My-Applist (Hide YouTube app from Play Store)

## Troubleshooting
If you faced a trouble, reset the mounting in this way.

- remove all YouTube / YT Music related modules
- remove directories: `/data/adb/revanced`, `/data/adb/vanced`
- remove all files in directories: `/data/adb/service.d`, `/data/adb/post-fs-data.d`
- reboot device
