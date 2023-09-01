**• Cannot close app with back button** (2023/04/16)

This is because `double-back-to-close` patch does not work on 17.34.36.  
**Workaround**: Turning on `Switching the create button and notification button` allows you to close app with back button.

**• Default video speed does not work** (2023/04/19)

This function is broken. sorry.

**• Seekbar thumbnails are not shown** (2023/08/06)

This is caused by `spoof-player-parameter` patch. (incognito type)  
Switching the "Spoof player parameter type" to Shorts solves this issue, but this may causes buffering at 1:09.

**• When you autoplay a video in the home feed, the video is recorded in your watch history** (2023/08/06)

This is caused by `spoof-player-parameter` patch. (incognito type)  
Switching "Spoof player parameter type" to Shorts solves this issue, but this may causes buffering at 1:09.

**• When patched with the official ReVanced Manager and tap the "Install" button on the Manager, it says "Non-root install is not possible", though the MicroG patch is selected correctly** (2023/08/06)

This is because my patches has not yet followed ReVanced's new naming convention.  
You can export the APK from 3-dots menu, so this is not a problem.  
(Android 6-7 Manager is not effected by this issue.)

**• Hide braking news setting does not work** (2023/09/01)

YouTube changed braking news component.