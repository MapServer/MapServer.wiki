```
#
# Start of map file
#
#
MAP
NAME "postgis"
STATUS ON
SIZE 400 300
SYMBOLSET "../etc/symbols.txt"
## ESPG:3978 extents:
EXTENT -2200000 -712631 3072800 3840000
UNITS METERS
SHAPEPATH "../data"
IMAGECOLOR 255 255 255
FONTSET "../etc/fonts.txt"

#CONFIG "CPL_DEBUG" "ON"
#CONFIG "MS_ERRORFILE" "/ms4w/tmp/ms_error.txt"
#DEBUG 5

#
# Start of web interface definition
#
WEB
  IMAGEPATH "/ms4w/tmp/ms_tmp/" 
  IMAGEURL "/ms_tmp/"
  TEMPLATE "../htdocs/viewer-template.html"  
  METADATA
    'ows_title'           'Test WMS service'
    'wms_onlineresource'  'http://127.0.0.1/cgi-bin/mapserv.exe?MAP=D:/ms4w/apps/fastcgi/map/postgis-wms.map'
    'wms_feature_info_mime_type' 'text/html'
    'ows_enable_request'  '*'    
  END
END

PROJECTION
  "init=epsg:3978"
END

#
# Start of legend
#
LEGEND
  KEYSIZE 18 12
  LABEL
    TYPE BITMAP
    SIZE MEDIUM
    COLOR 0 0 89
  END
  STATUS ON
  TEMPLATE "../htdocs/html-legend.html"  
END

#
# Start of layer definitions
#


LAYER
  NAME provinces
  METADATA
    "wms_title" "Land"
    "wms_extent" "-2340603.750000 -719746.062500 3009430.500000 3836605.250000"
  END
  TYPE POLYGON
  STATUS ON
  CONNECTIONTYPE postgis
  CONNECTION "host=127.0.0.1 user=postgres password=postgres port=5432 dbname=gmap"
  DATA "geom FROM province USING unique gid using srid=3978"
  PROJECTION
    "init=epsg:3978"
  END
  CLASS
    NAME "Land"
    STYLE
      COLOR 240 240 240
      OUTLINECOLOR 199 199 199
    END
  END
  PROCESSING "CLOSE_CONNECTION=DEFER"
  TEMPLATE "ttt"
END # layer

LAYER
  NAME popplace
  METADATA
    "wms_title"    "Cities"
  END
  TYPE POINT
  STATUS ON
  CONNECTIONTYPE postgis
  CONNECTION "host=127.0.0.1 user=postgres password=postgres port=5432 dbname=gmap"
  DATA "geom FROM popplace USING unique gid using srid=3978"
  PROJECTION
    "init=epsg:3978"
  END
  LabelItem "name"  
  CLASSITEM "capital" 
  CLASS
    EXPRESSION "1"  
    SYMBOL 2
    SIZE 8

    NAME "Cities"
    LABEL
      COLOR  255 0 0
      FONT sans-italic
      TYPE truetype
      SIZE 8
      POSITION AUTO     
      PARTIALS FALSE
      OUTLINECOLOR 255 255 255      
    END 
    COLOR 0 0 0
  END
  CLASS
    EXPRESSION /2|3/
    SYMBOL 7
    SIZE 6
    NAME "Cities"
    LABEL
     COLOR  0 0 0
     FONT sans
     TYPE truetype
     SIZE 8
     POSITION AUTO      
     PARTIALS FALSE
     OUTLINECOLOR 255 255 255     
    END 
    COLOR 0 0 0
  END
  PROCESSING "CLOSE_CONNECTION=DEFER"  
  TOLERANCE 50
  TOLERANCEUNITS PIXELS
  TEMPLATE "ttt"
END # Layer



END # Map File
```