##High Compatibility
| Client | Server | Notes | Tested By |
| --- | --- | --- | --- |
| PMP 1.1.4 (Win10) | PMS 1.1.4 (Win10) | | *[zynine](http://github.com/zynine-)* |
| Plex 4.32.2 (HTC 10 Android 6) | PMS 1.1.4 (Win10) | | *[zynine](http://github.com/zynine-)* |
| Chrome (Win10) | PMS 1.1.4 (Win10)  | | *[zynine](http://github.com/zynine-)* |

##Limited Compatibility
| Client | Server | Notes | Tested By |
| --- | --- | --- | --- |
| Firefox (Win10) | PMS 1.1.4 (Win10) | [\[2\]](#2) | *[zynine](http://github.com/zynine-)*
| Plex 4.32.2 (HTC M7 Android 5) | PMS 1.1.4 (Win10) | [\[1\]](#1) | *[zynine](http://github.com/zynine-)*
| Chrome (Win10) | PMS 1.1.4 (XPEnology DSM 5.2) | [\[3\]](#3) | *[zynine](http://github.com/zynine-)*
| Plex 4.32.2 (HTC 10 Android 6) | PMS 1.1.4 (XPEnology DSM 5.2) | [\[3\]](#3) | *[zynine](http://github.com/zynine-)*

##Not Compatible
- none yet...


## Special Notes

### 1

PMS 0.9.17.x and above with Android devices without AC3 code, AAC codec doesn't seem to decode AC3 codec. Android.xml profile was editing and AAC was replaced with MP3.
<https://github.com/zynine-/PlexDeinterlaceProfiles>

### 2

Disable HTML5 player in Plex/Web Settings

### 3

Direct Play works, but not Transcoding. Transcoding only works, after adding and playing a recorded Live TV file through Plex.