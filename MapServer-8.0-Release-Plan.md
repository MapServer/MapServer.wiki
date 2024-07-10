## New feature ideas for 8.0:

> :warning: MapServer 8.0.0 was released on 2022-09-12

* refresh the website (Jeff)
  * possibly new Sphinx theme
  *  change from .txt to .rst as browsers now display rst
  *  possibly add an "Edit in Github" link to every page
* rename shp2img utility to map2img [RFC 136](https://mapserver.org/development/rfc/ms-rfc-136.html) ([#6409](https://github.com/mapserver/mapserver/issues/6409)) (Jeff) :heavy_check_mark:
* fully support PROJ 6+ ([#5888](https://github.com/MapServer/MapServer/pull/5888)) (Even) :heavy_check_mark:
* initial support for the upcoming "OGC API" standard, also called "WFS 3" / [RFC 134](https://mapserver.org/development/rfc/ms-rfc-134.html) ([#6180](https://github.com/MapServer/MapServer/pull/6180)) (Steve) :heavy_check_mark:
* MapML Support / [RFC 123](https://mapserver.org/development/rfc/ms-rfc-123.html) ([#6024](https://github.com/mapserver/mapserver/issues/6024)) (Daniel: **defer to 8.1**)
* change WMS GetMap STYLES parameter to mandatory ([#6012](https://github.com/mapserver/mapserver/issues/6012)) :heavy_check_mark:
* add metadataurl_list metadata parameter for WMS/WFS/WCS ([#6031](https://github.com/mapserver/mapserver/issues/6031)) (Even) :heavy_check_mark:
* improve label conformance for SLD ([#6017](https://github.com/mapserver/mapserver/pull/6017)) (Jérome) :heavy_check_mark:
* add option for point queries to find the closest feature in a layer. Currently finds first feature but may not be the closest when using tolerance values for points and lines. (Steve: **needs more research but I don't think this is actually an issue, defer**)
* add option to output error messages through text templates. For example, if you're returning JSON you'd like errors (principally "no features found") to also be returned in JSON. (Steve: **defer**)
* resolve MVT issues identified with complex features with holes ([#5877](https://github.com/mapserver/mapserver/issues/5877)) (Steve: defer)
* PHP 8.x supported through SWIG MapScript ([#6201](https://github.com/mapserver/mapserver/issues/6201)) (Jeff) :heavy_check_mark:
* enable users to set geometry precision for data served through WFS, with new metadata `wfs_geometry_precision` ([#6208](https://github.com/MapServer/MapServer/issues/6208)) (Orbit-GT team) :heavy_check_mark:
* add new MapServer Config file requirement ([RFC 135](https://mapserver.org/development/rfc/ms-rfc-135.html)) ([#6303](https://github.com/MapServer/MapServer/pull/6303)) (Steve) :heavy_check_mark:
* add new GEOMTRANSFORM "centerline" labeling method for polygons (labels that follow the shape of the feature, along the center of the feature) ([#6417](https://github.com/MapServer/MapServer/pull/6417)) (Steve) :heavy_check_mark:
* improved numerical validation of mapfile entries ([#6458](https://github.com/MapServer/MapServer/pull/6458)) (Steve) :heavy_check_mark:
* remove ability to modify mapfile parameters through url ([#6426](https://github.com/MapServer/MapServer/pull/6426)) (Steve) :grey_question:
* handle PROJ>=6 invalid coordinates errors filling up the MapServer log ([#6485](https://github.com/MapServer/MapServer/pull/6485)) (Jeff) :heavy_check_mark:
* upgrade Travis & GitHub CI to Ubuntu-Focal (Jeff) :heavy_check_mark:
* revive PHP MapScript unit testing, through PHPUnit and SWIG (Jeff) :heavy_check_mark:
* new `coshp` utility ([#6518](https://github.com/MapServer/MapServer/pull/6518)) (Paul) :heavy_check_mark:

## Other notable enhancements include:
* Use GDAL large file API (UTF-8), handle umlauts in filenames and paths for example ([#6037](https://github.com/mapserver/mapserver/issues/6037)) (Even) :heavy_check_mark:
* handle "experimental" pixman support, which when enabled kills opacity ([#5343](https://github.com/mapserver/mapserver/issues/5343)) (need lead)
  * either enhance pixman support, or, remove it as an option (as too many people hit this problem) :x:

## Security Fixes
* Prevent use of malicious shapefiles ([#6419](https://github.com/MapServer/MapServer/pull/6419)) (@MaxKellermann ) :heavy_check_mark:

## Deprecated Features
* Remove various Mapfile keywords which have been deprecated for several versions. ([RFC133](https://mapserver.org/development/rfc/ms-rfc-133.html)) (Seth) :heavy_check_mark:
* Remove native PHP MapScript from the 8.0 release. ([#6430](https://github.com/MapServer/MapServer/pull/6430)) (Jeff) :heavy_check_mark:
                                                              
## Planned Dates
* 8.0-beta: Mon. June 27, 2022
* 8.0-rc1: Fri. July 8, 2022
* 8.0 (final): Fri. July 15, 2022

## Associated GitHub Milestone
* full list of associated tickets for 8.0: [milestone](https://github.com/MapServer/MapServer/milestone/54)

## Followup Releases Planned

* 8.0.1 -> 8.0.2 -> 8.2.0 -> 8.2.1

## Release Manager (following [RFC 34](http://mapserver.org/development/rfc/ms-rfc-34.html)) 

@jmckenna
                                                          

