If you are rooted, you can use the "Mount" install method.  
This method can avoid all Google's ReVanced detections.

You must exclude the following patches for Mount install:

- `spoof-client`
- `microg-support`

### ReVanced Manager for Android 6-7

1. Install YouTube 17.34.36 apk
2. Open Manager
3. Tap "Select an application"
4. **Select "YouTube" directly (Don't use [Storage] button)**
5. Exclude two patches
6. Patch

### Revancify and RVX Builder
It is easy. Just use it.  
If you are using RVX Builder on PC, connect device with ADB before launch RVX Builder.

### ReVanced CLI
connect with ADB before use CLI, then patch with `--mount` option  
use `-e` to exclude patches

## After mount installed
You have to detach YouTube from Play Store updates. (Play store brakes mounted apps)

Use one of these.  
https://github.com/j-hc/zygisk-detach  
https://github.com/Xposed-Modules-Repo/ru.mike.updatelocker