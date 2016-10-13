There are multiple options for channel logo
- name
- number
- restapi, name
- restapi, number
- hdhomerun, name
- hdhomerun, number

# name

Channel icon/logo are matched to png files in Plug-in Resources folder with the following format:
>  logo-_Channel-Name_.png

Permitted characters are – (dash), _ (underscore) and . (dot). Another other characters removed. Example:
> My Channel -X.GFD%$#/a? = logo-MyChannel-X.GFDa.png


# number

Channel icon/logo are matched to png files in Plug-in Resources folder with the following format:
>  logo-_Channel-Number_.png

# restapi, name/number

Use with XMLTV Mode = restapi with Channel-Guide-App. Use with zap2xml -I option. Name/Number are backup option if no image is found.

# hdhomerun, name/number

Use with XMLTV Mode = hdhomerun. Name/Number are backup option if no image is found.
