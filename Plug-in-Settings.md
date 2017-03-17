Not all clients have access to plugin settings/preferences. I usually use ***Plex/Web*** to set the settings/preferences.

Clients that can't access settings/preferences:
- Plex for iOS
- Plex for Roku

# Table of Content

- [HDHomeRun IP](#HDHomeRun-IP)
- [XMLTV Mode (Manual Tuners Only)](#XMLTV-Mode-Manual-Tuners-Only-)
- [XMLTV API URL](#XMLTV-API-URL)
- [XMLTV Max Listing per channel](#XMLTV-Max-Listing-per-channel)
- [XMLTV Match by channel](#XMLTV-Match-by-channel)
- [Pre-Transcode (HDTC-2US only)](#Pre-Transcode-HDTC-2US-only)
- [VideoCodec Rule/Override](#VideoCodec-RuleOverride)
- [AudioCodec Rule/Override](#audiocodec-ruleoverride)


# HDHomeRun IP

Enter the HDHomeRun IP address. It is recommended to set a static IP address for the HDHomeRun device.

You can set a static IP for your homerun device by configuring DHCP Static Leases in your router. If you do not have this option, increasing the Client Lease Time to a large number. Refer to your Router’s Manual.

Set it to auto to let HDHR Viewer 2 automatically discover the tuners.
> auto

You can manually specify multiple tuners. Field is space delimited.
> 192.168.1.111 192.168.1.122

# XMLTV Mode (Manual Tuners Only)

**Option**

- disable

  No channel guide.

- restapi

  Requires a xmltv file created using [mc2xml](http://mc2xml.awardspace.info/) or [zap2xml](http://zap2xml.awardspace.info/).  [Channel-Guide-App](http://hdhrviewer.zynine.net/hdhrviewerv2-initial-setup/xmltv-zap2xml/) required.

- file

  Requires a xmltv file created using [mc2xml](http://mc2xml.awardspace.info/) or [zap2xml](http://zap2xml.awardspace.info/).  

- hdhomerun

  Automatically pulls 4hr of guide data from SiliconDust server/service. May require latest HDHomeRun firmware. May not support all regions.

**disable** applies to all tuners. **RestAPI** and **file** only applies to Manual Tuners (Tuner listed in HDHomeRun IP)
 
# XMLTV File Location

**Default option**: xmltv.xml

Option is active if *XMLTV Mode = file*

Generate (using mx2xml or zap2xml) and save the xmltv.xml data to a location on the computer (eg. C:\HDHRViewer\xmltv.xml).

# XMLTV API URL

**Default option**: http://localhost:8998/programs

Option is active if *XMLTV Mode = restapi*

# XMLTV Max Listing per channel

**Default option:** 3

**Options:**
- 1
- 2
- 3
- 4
- 5

Maximum number of listing per channel.

# XMLTV Match by channel

**Default option:** name

**Options:**
- name
- number

Match XMLTV by channel name or number. Useful if channel name or number is different from lineup.xml.

# Pre-Transcode (HDTC-2US only)

**Default option:** none

**Options:**
- **default** 
- **none** - No transcoding. Ignores HDHomeRun's ***Default Transcode Profile***
- **auto** - Plug-in + Plex decides the h264 transcoding profile. Highly experimental option.
- **heavy** - H.264 1080i (interlaced)
- **mobile** - H.264 720p (progressive)
- **internet540** - H.264 540p (progressive)
- **internet480** - H.264 480p (progressive)
- **internet360** - H.264 360p (progressive)
- **internet240** - H.264 240p (progressive)

# VideoCodec Rule/Override

# AudioCodec Rule/Override

