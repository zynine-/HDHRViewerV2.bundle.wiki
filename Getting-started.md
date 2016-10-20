## Installation
### Method 1 : Unsupported AppStore V2 (UAS V2)
This is the best method. By installing **UAS V2**, **HDHR Viewer 2** can be updated easily through the **UAS V2** web interface.
**UAS V2** is available at <https://forums.plex.tv/discussion/202282/unsupported-appstore-v2-as-in-totally-unsupported/p1>

### Method 2 : Manual Installation
Copy **HDHRViewerV2.bundle** to Plex Plug-in Directory. 
[How do I find the Plug-Ins folder?](https://support.plex.tv/hc/en-us/articles/201106098-How-do-I-find-the-Plug-Ins-folder-)

### Method 3 : Scripts
Run install scripts included. (Limited OS)

## Initial Plug-in Settings/Preferences

Most Plex clients can't access the Plug-in Settings/Preferences. Use **Plex/Web** to configure it.

### 0.9.x and above:
Multiple tuners are supported, and tuners are automatically discovered. Tuners can be manually define in **HDHomeRun IP**. You can manually list multiple tuners, with space delimited. See examples below.

For full automatic discover (requires internet connection). Set **HDHomeRun IP:**
>auto

Example of manual discover + multiple tuner + automatic discovery. Set **HDHomeRun IP:**
>192.168.1.111 192.168.1.112 192.168.1.113



### Up to 0.8.x:
Supports only 1 tuner, and tuner IP address have to be manually specified in settings. Set **HDHomeRun IP:**
> 192.168.1.111