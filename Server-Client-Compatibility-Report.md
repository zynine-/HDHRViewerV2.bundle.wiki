Reporting Format:
- PMS _ServerVersion_ (_Platform_) + _Client_ _ClientVersion_ (_Platform_) [_notes_] _Tested By_

##Compatible
- PMS 1.1.4 (Win10) + PMP 1.1.4 (Win10) *[zynine](http://github.com/zynine-)*
- PMS 1.1.4 (Win10) + Plex 4.32.2 (HTC 10 Android 6) *[zynine](http://github.com/zynine-)*
- PMS 1.1.4 (Win10) + Chrome (Win10) *[zynine](http://github.com/zynine-)*

##Limited Compatibility
- PMS 1.1.4 (Win10) + Firefox (Win10) [\[2\]](#2) *[zynine](http://github.com/zynine-)*
- PMS 1.1.4 (Win10) + Plex 4.32.2 (HTC M7 Android 5) [\[1\]](#1) *[zynine](http://github.com/zynine-)*
- PMS 1.1.4 (XPEnology DSM 5.2) + Chrome (Win10) [\[3\]](#3) *[zynine](http://github.com/zynine-)*
- PMS 1.1.4 (XPEnology DSM 5.2) + Plex 4.32.2 (HTC 10 Android 6) [\[3\]](#3) *[zynine](http://github.com/zynine-)*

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