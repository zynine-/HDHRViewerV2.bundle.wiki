# 0.9.0 and above

Starting with version 0.9.0, plugin scans for icons based on this sequence:

1. Program Icon (HDHomeRun/RestAPI/XMLTV)

2. Channel Icon (HDHomeRun/RestAPI/XMLTV)

3. _Channel-Name_.png ([Plug-in Resources Folder](https://github.com/zynine-/HDHRViewerV2.bundle/wiki/FAQ#where-is-the-plug-in-resources-folder))

4. logo-_Channel-Name_.png ([Plug-in Resources Folder](https://github.com/zynine-/HDHRViewerV2.bundle/wiki/FAQ#where-is-the-plug-in-resources-folder))

5. _Channel.Number_.png ([Plug-in Resources Folder](https://github.com/zynine-/HDHRViewerV2.bundle/wiki/FAQ#where-is-the-plug-in-resources-folder))

6. logo-_Channel.Number_.png ([Plug-in Resources Folder](https://github.com/zynine-/HDHRViewerV2.bundle/wiki/FAQ#where-is-the-plug-in-resources-folder))

**Example:**
Channel Number = `2.1`
Channel Name = `WGBH-HD`
If Program/Channel icon not available via EPG, plug-in looks for these files in this order: `WGBH-HD.png`, `logo-WGBH-HD.png`, `2.1.png`, `logo-2.1.png`

Permitted characters are – (dash), _ (underscore) and . (dot). Another other characters removed.

**Example:** `My - Channel Name` becomes `My-ChannelName.png`

## Note: RestAPI/Channel-Guide-App and XMLTV
If using zap2xml, make sure you are using the **-I** (capital **i**, not **L**) option.

# 0.06 to 0.8.x

There are multiple options for channel logo
- name
- number
- restapi, name
- restapi, number
- hdhomerun, name
- hdhomerun, number

## name

Channel icon/logo are matched to png files in Plug-in Resources folder with the following format:
>  logo-_Channel-Name_.png

Permitted characters are – (dash), _ (underscore) and . (dot). Another other characters removed. Example:
> My Channel -X.GFD%$#/a? = logo-MyChannel-X.GFDa.png


## number

Channel icon/logo are matched to png files in Plug-in Resources folder with the following format:
>  logo-_Channel-Number_.png

## restapi, name/number

Use with XMLTV Mode = restapi with Channel-Guide-App. Use with zap2xml -I option. Name/Number are backup option if no image is found.

## hdhomerun, name/number

Use with XMLTV Mode = hdhomerun. Name/Number are backup option if no image is found.

***

# Location of HDHRViewerV2.bundle Resources Folder

###Windows

`%LOCALAPPDATA%\Plex Media Server\Plug-ins\HDHRViewerV2.bundle\Contents\Resources\`

###OSX

`~/Library/Application Support/Plex Media Server/Plug-ins/HDHRViewerV2.bundle/Contents/Resources`

###Linux

`$PLEX_HOME/Library/Application Support/Plex Media Server/Plug-ins/HDHRViewerV2.bundle/Contents/Resources`

source: https://support.plex.tv/hc/en-us/articles/201106098-How-do-I-find-the-Plug-Ins-folder-
