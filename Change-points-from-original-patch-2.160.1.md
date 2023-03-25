- Support YouTube 17.34.36
- No music patches (please use original RVX. It is available on Android 5.0+)

### fixes
- hide-create-button is rollbacked to 2.152.0 one
- enable-minimized-playback error is fixed (Integrated disable-shorts-pip patch is removed because Android 8.0 or below are don't support PiP.)
- disable-haptic-feedback patch does not disables zoom haptic
- Renamed hide-pip-notification to hide-firsttime-background-notification
- Removed double-back-to-close patch because it does not work on 17.34.36
- Removed `enable-old-layout`

### Backported features
- Restore `Restore add-missing-translation-patch` from 2.152.1
- `enable-open-links-directly` patch now applies to all URLs, not just video descriptions (backport from 2.162.1)
- Add `switch-create-notification` patch (backport from 2.164.15)

### New features
- Add `enable-new-layout` 
  - This patch sppofs app version to 18.05.40.
  - I got inspired by https://github.com/cuynu/ytvanced/wiki/17.34.36-(Android-6-and-7) . Thank you @cuynu !
- Add `hide-shorts-pivot-bar` (backport from 2.164.21, Experimental)