## High Compatibility
| Client | Server | Notes | Tested By |
| --- | --- | --- | --- |
| Firefox + JWPlayer (Win10)  | PMS 1.1.4 (Win10) | [\[0\]](#notes) | *[zynine](http://github.com/zynine-)*
| Plex 4.32.2 (HTC 10 Android 6) | PMS 1.1.4 (Win10) | [\[0\]](#notes) | *[zynine](http://github.com/zynine-)* |
| Plex 4.32.2 (HTC 10 Android 6) | PMS 1.1.4 (XPEnology DSM 5.2) | [\[0\]](#notes) | *[zynine](http://github.com/zynine-)*
| PMP 1.1.4 (Win10) | PMS 1.1.4 (Win10) | [\[0\]](#notes) | *[zynine](http://github.com/zynine-)* |
| Chrome + JWPlayer (Win10)  | PMS 1.1.4 (Win10)  | [\[0\]](#notes) | *[zynine](http://github.com/zynine-)* |
| Chrome (Win10)  | PMS 1.4.2 (Win10)  |  | *[zynine](http://github.com/zynine-)* |
| Chrome + JWPlayer (Win10)  | PMS 1.1.4 (XPEnology DSM 5.2) | [\[0\]](#notes) | *[zynine](http://github.com/zynine-)* |
| Chromium57 (Ubuntu16.10) | PMS 1.4.0 HTP2(Win10) | [\[5\]](#notes) | *[zynine](http://github.com/zynine-)* |
| Firefox52 (Ubuntu16.10) | PMS 1.4.0 HTP2(Win10) | [\[5\]\[6\]](#notes) | *[zynine](http://github.com/zynine-)* |
| Firefox52 (Win10) | PMS 1.4.0 HTP2(Win10) | | *[zynine](http://github.com/zynine-)* |
| Plex 4.2 (iPad 2 iOS 9) | PMS 1.1.4 (Win10) | [\[0\]](#notes) |  *[zynine](http://github.com/zynine-)*

## Limited Compatibility
| Client | Server | Notes | Tested By |
| --- | --- | --- | --- |
| Plex 4.32.2 (HTC M7 Android 5) | PMS 1.1.4 (Win10) | [\[1\]](#notes) | *[zynine](http://github.com/zynine-)*
| Chrome + HTML5 (Win10) | PMS 1.1.4 (Win10)  | [\[3\]](#notes) | *[zynine](http://github.com/zynine-)* |
| Chrome + HTML5 (Win10) | PMS 1.1.4 (XPEnology DSM 5.2) | [\[3\]](#notes) | *[zynine](http://github.com/zynine-)*
| Plex 4.4 (iPad 2 iOS 9) | PMS 1.1.4 (Win10) | [\[4\]](#notes) | *[zynine](http://github.com/zynine-)*

## Not Compatible
| Client | Server | Notes | Tested By |
| --- | --- | --- | --- |
| Firefox + HTML5 (Win10) | PMS 1.1.4 (Win10) | [\[2\]](#notes) | *[zynine](http://github.com/zynine-)*
| Firefox (Ubuntu 16.04 64-bit) | PMS 1.4.2 (Win10) |  | *[zynine](http://github.com/zynine-)*
| PMP 1.5.0 (Win10) | PMS 1.4.0 HTP2(Win10) | [\[7\]](#notes) | *[zynine](http://github.com/zynine-)* |


- Firefox (Linux)


## Notes

**[0]:** You may need to add a short recorded live TV feed to generate the required codecs for the first time.

**[1]:** PMS 0.9.17.x and above with Android devices without AC3 code, AAC codec doesn't seem to decode AC3 codec. Android.xml profile was editing and AAC was replaced with MP3.
<https://github.com/zynine-/PlexDeinterlaceProfiles>

**[2]:** Disable HTML5 player in Plex/Web Settings

**[3]:** Slow loading time with video quality is set too low

**[4]:** iOS Client issue, tempfix in HDHR ViewerV2 0.8.1

**[5]:** Adobe Flash plugin to be installed manually for FlashPlayer.

**[6]:** Codecs to be installed manually for HTML5 player.

**[7]:** No transcoding available. Can't transcode to remote clients.