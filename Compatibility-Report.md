## High Compatibility
| Client | Server | Notes | Tested By |
| --- | --- | --- | --- |
| Android: Plex5.7.2 (HTC10) | PMS 1.4.0 HTP2(W10) |  | *[zynine](http://github.com/zynine-)* |
| Chrome57 (W10)  | PMS 1.4.0 HTP2(W10)  |  | *[zynine](http://github.com/zynine-)* |
| Chromium57 (Ubuntu16.10) | PMS 1.4.0 HTP2(W10) | [\[5\]](#notes) | *[zynine](http://github.com/zynine-)* |
| Edge38 (W10) | PMS 1.4.0 HTP2(W10) | | [zynine](http://github.com/zynine-)* |
| Firefox52 (Ubuntu16.10) | PMS 1.4.0 HTP2(W10) | [\[5\]\[6\]](#notes) | *[zynine](http://github.com/zynine-)* |
| Firefox52 (W10) | PMS 1.4.0 HTP2(W10) | | *[zynine](http://github.com/zynine-)* |
| IE11.0 (W10) | PMS 1.4.0 HTP2(W10) | | *[zynine](http://github.com/zynine-)* |
| IE11.953 (W10) | PMS 1.4.0 HTP2(W10) | | *[zynine](http://github.com/zynine-)* |
| iOS: Plex4.4 (iPad2 iOS9) | PMS 1.4.0 HTP2(W10) | | *[zynine](http://github.com/zynine-)* |
| W10 Plex3.2.19 | PMS 1.4.0 HTP2(W10) | | *[zynine](http://github.com/zynine-)* |


## Limited Compatibility
| Client | Server | Notes | Tested By |
| --- | --- | --- | --- |
| OpenPHT 1.5.0 (W10) | PMS 1.4.0 HTP2(W10) | [\[8\]](#notes) | *[zynine](http://github.com/zynine-)* |
| PMP 1.5.0 (W10) | PMS 1.4.0 HTP2(W10) | [\[7\]](#notes) | *[zynine](http://github.com/zynine-)* |
| PMP 1.5.0 (W10) | PMS 1.4.0 HTP2(W10) | [\[7\]](#notes) | *[zynine](http://github.com/zynine-)* |
| W10aPlex 3.2.19 | PMS 1.5.3 (Ubuntu16.10) | [\[4\]](#notes) | *[zynine](http://github.com/zynine-)* |

## Not Compatible
| Client | Server | Notes | Tested By |
| --- | --- | --- | --- |

## Notes

**[0]:** You may need to add a short recorded live TV feed to generate the required codecs for the first time.

**[1]:** PMS 0.9.17.x and above with Android devices without AC3 code, AAC codec doesn't seem to decode AC3 codec. Android.xml profile was editing and AAC was replaced with MP3.
<https://github.com/zynine-/PlexDeinterlaceProfiles>

**[2]:** Disable HTML5 player in Plex/Web Settings

**[3]:** Slow loading time with video quality is set too low

**[4]:** https://github.com/zynine-/HDHRViewerV2.bundle/issues/57

**[5]:** Adobe Flash plugin to be installed manually for FlashPlayer.

**[6]:** Codecs to be installed manually for HTML5 player.

**[7]:** Can't transcode/stream to remote clients.

**[8]:** Enable **Force Transcode** in client settings to transcode/stream.

## Acronym
| Acronym | Definition|
| --- | --- |
| HTP2 | Hardware Transcoding Preview 2 |
| PMP | Plex Media Player |
| PMS | Plex Media Server |
| W10 | Windows 10 |
| W10aPlex | Windows 10 Appstore Plex |