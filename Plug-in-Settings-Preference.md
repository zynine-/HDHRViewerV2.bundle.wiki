Not all clients have access to plugin settings/preferences. I usually use ***Plex/Web*** to set the settings/preferences.

Clients that can't access settings/preferences:
- Plex for iOS
- Plex for Roku

#HDHomeRun IP

Enter the HDHomeRun IP address. It is recommended to set a static IP address for the HDHomeRun device.

You can set a static IP for your homerun device by configuring DHCP Static Leases in your router. If you do not have this option, increasing the Client Lease Time to a large number. Refer to your Router’s Manual.

## version 0.9.0 +
Set it to auto to let HDHR Viewer 2 automatically discover the tuners.
> auto

You can manually specify multiple tuners. Field is space delimited.
> 192.168.1.111 192.168.1.122

#Tuner Preference

## up to version 0.8.x

**Default option/recommended:** auto

**Options**
- auto
- tuner0
- tuner1
- tuner2

Leave this at auto...

#XMLTV Mode

**Option**

- disable

  No channel guide.

- restapi

  Requires a xmltv file created using [mc2xml](http://mc2xml.awardspace.info/) or [zap2xml](http://zap2xml.awardspace.info/).  [Channel-Guide-App](http://hdhrviewer.zynine.net/hdhrviewerv2-initial-setup/xmltv-zap2xml/) required.

- file

  Requires a xmltv file created using [mc2xml](http://mc2xml.awardspace.info/) or [zap2xml](http://zap2xml.awardspace.info/).  

- hdhomerun

  Automatically pulls 4hr of guide data from SiliconDust server/service. May require latest HDHomeRun firmware. May not support all regions.

**Additional Recommended Settings**
* **XMLTV Match by channel:** number
* **Channel Logo match by channel:** hdhomerun, number

##version 0.9.0 +

**disable** applies to all tuners. **RestAPI** and **file** only applies to Manual Tuners (Tuner listed in HDHomeRun IP)
 
#XMLTV File Location

**Default option**: xmltv.xml

Option is active if *XMLTV Mode = file*

Generate (using mx2xml or zap2xml) and save the xmltv.xml data to a location on the computer (eg. C:\HDHRViewer\xmltv.xml).

#XMLTV API URL

**Default option**: http://localhost:8998/programs

Option is active if *XMLTV Mode = restapi*

#XMLTV Max Listing per channel

**Default option:** 3

**Options:**
- 1
- 2
- 3
- 4
- 5

Maximum number of listing per channel.

#XMLTV Match by channel

**Default option:** name

**Options:**
- name
- number

Match XMLTV by channel name or number. Useful if channel name or number is different from lineup.xml.

#Channel Logo match by channel

## version 0.05 to 0.8.0

**Default option:** name

**Options: (primary, backup)**
- name
- number
- restapi, name
- restapi, number
- hdhomerun, name
- hdhomerun, number

**name/number**
Store channel logos in Contents\Resources folder. Best to use square 256×256 image.
Remove non-alphanumerical characters except “-“,”_” and “.”. Case sensitive depending on OS.

name example:
Channel 2! = logo-Channel2.png
Channel-X.GFD%$#/a? = logo-Channel-X.GFDa.png

number example:
50 = logo-50.png
51.1 = logo-51.1.png

#Pre-Transcode (HDTC-2US only)

**Default option:** none

**Options:**
- none
- auto
- heavy
- mobile
- internet540
- internet480
- internet360
- internet240

Set this setting to none if you are using non-H.264 capable HDHomeRun (DUAL Gen4, PRIME) tuners, otherwise, the plug-in might not work.

Setting Pre-transcode can help in reducing CPU usage if the pre-transcode resolution is lower than the TV channel resolution.