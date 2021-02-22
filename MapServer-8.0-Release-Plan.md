## New feature ideas for 8.0:
* refresh the website (Jeff)
  * possibly new Sphinx theme
  *  change from .txt to .rst as browsers now display rst
  *  possibly add an "Edit in Github" link to every page
* rename shp2img utility to map2img (Jeff)
* fully support PROJ 6+ ([#5888](https://github.com/MapServer/MapServer/pull/5888)) (Even)
* initial support for the upcoming "OGC API" standard, also called "WFS 3" ([#6180](https://github.com/MapServer/MapServer/pull/6180)) (Steve) ([Initial plan](https://github.com/mapserver/mapserver/wiki/OGC-API-implementation)) ([draft RFC](https://github.com/mapserver/mapserver/wiki/OGC-API-RFC-Draft))
* MapML Support / [RFC 123](https://mapserver.org/development/rfc/ms-rfc-123.html) ([#6024](https://github.com/mapserver/mapserver/issues/6024)) (Daniel)
* change WMS GetMap STYLES parameter to mandatory ([#6012](https://github.com/mapserver/mapserver/issues/6012))
* add metadataurl_list metadata parameter for WMS/WFS/WCS ([#6031](https://github.com/mapserver/mapserver/issues/6031)) (Even)
* improve label conformance for SLD ([#6017](https://github.com/mapserver/mapserver/pull/6017)) (Jérome)
* add option for point queries to find the closest feature in a layer. Currently finds first feature but may not be the closest when using tolerance values for points and lines. (Steve)
* add option to output error messages through text templates. For example, if you're returning JSON you'd like errors (principally "no features found") to also be returned in JSON. (Steve)
* resolve MVT issues identified with complex features with holes ([#5877](https://github.com/mapserver/mapserver/issues/5877)) (Steve)
* PHP 8.x supported through SWIG MapScript ([#6201](https://github.com/mapserver/mapserver/issues/6201)) (Jeff)
* enable users to set geometry precision for data served through WFS, with new metadata `wfs_geometry_precision` ([#6208](https://github.com/MapServer/MapServer/issues/6208)) (Orbit-GT team)

## Other notable enhancements include:
* Use GDAL large file API (UTF-8), handle umlauts in filenames and paths for example ([#6037](https://github.com/mapserver/mapserver/issues/6037)) (Even)
* handle "experimental" pixman support, which when enabled kills opacity ([#5343](https://github.com/mapserver/mapserver/issues/5343)) (need lead)
  * either enhance pixman support, or, remove it as an option (as too many people hit this problem)

## Deprecated Features
* Remove various Mapfile keywords which have been deprecated for several versions. A working document (to become a finalised RFC) is currently at [[Mapfile-Syntax-Changes-for-8.0]]. 
* Native PHP MapScript will be removed from the 8.0 release.
                                                              
## Planned Dates
* Feature freeze: Fri. March 5, 2021
* 8.0-beta1: Fri. March 12, 2021
* 8.0-beta2: Fri. March 19, 2021
* 8.0-rc1: Fri. March 26, 2021
* 8.0 (final): Fri. April 2, 2021

## Release Manager (see http://mapserver.org/development/rfc/ms-rfc-34.html) 

jeff
                                                          
## Git Tags/Branches


## Managing HISTORY.TXT and Release Changelogs


 
## Ticket Conventions

                                                                          
## QA
TBD

## Open Tasks

