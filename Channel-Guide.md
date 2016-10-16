There are 3 options for setting up Channel Guide:
- [Option 1 - HDHomeRun (preferred)](#option-1---hdhomerun)
- [Option 2 - File](#option-2---file)
- [Option 3 - Restapi / Channel-Guide-App](#option-3---restapi)

With version 0.9.0, all automatically discovered tuners are using **hdhomerun** if XMLTV Mode is set to **restapi**, **file** or **hdhomerun**. Manually added tuners will follow the settings defined.

# Options

## Option 1 - HDHomeRun

**Difficulty:** Easy

### Plug-in settings
- **XMLTV Mode** = hdhomerun
- **XMLTV Match by channel** = number 
- **Channel Logo match by** = hdhomerun, number

## Option 2 - File

**Difficulty:** Medium-Hard

Requires zap2xml or mc2xml, running as scheduled task.

### General steps
1. Generate XMLTV.xml with zap2xml or mc2xml. Set it as scheduled task.
2. Set **XMLTV Mode** = File
3. Set **XMLTV File Location** to the path of xmltv.xml.

## Option 3 - Restapi

**Difficulty:** Hard

**Requires:**
- JAVA
- Channel-Guide-App
- zap2xml or mc2xml, running as scheduled task.

### General steps
1. Generate XMLTV.xml with zap2xml or mc2xml. Set it as scheduled task.
2. **Channel-Guide-App**: modify **xmlTvPath** in **app-config.yml** to point to the xmltv.xml file.
3. **Channel-Guide-App**: Run the Channel-Guide-App using

> java -jar channel-guide-app.jar server app-config.yml


# Generating XMLTV [in progress]
## zap2xml

1. Download the latest [zap2xml](http://zap2xml.awardspace.info/)

## mc2xml

1. Download the latest [mc2xml](http://mc2xml.hosterbox.net/)

# Scheduled Task [in progress]