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
* add new MapServer Config file requirement ([RFC draft](https://github.com/sdlime/mapserver/wiki/MapServer-8.0-Config-File)) (Steve)
* require Limiting Mapfile Access ([RFC draft](https://github.com/sdlime/mapserver/wiki/MapServer-8.0-Require-Limiting-Mapfile-Access)) (Steve)

## Other notable enhancements include:
* Use GDAL large file API (UTF-8), handle umlauts in filenames and paths for example ([#6037](https://github.com/mapserver/mapserver/issues/6037)) (Even)
* handle "experimental" pixman support, which when enabled kills opacity ([#5343](https://github.com/mapserver/mapserver/issues/5343)) (need lead)
  * either enhance pixman support, or, remove it as an option (as too many people hit this problem)

## Deprecated Features
* Remove various Mapfile keywords which have been deprecated for several versions. ([RFC133](https://mapserver.org/development/rfc/ms-rfc-133.html)) (Seth)
* Native PHP MapScript will be removed from the 8.0 release.
                                                              
## Planned Dates
* Feature freeze: Fri. September 3, 2021
* 8.0-beta1: Fri. September 10, 2021
* 8.0-beta2: Fri. September 17, 2021
* 8.0-rc1: Fri. September 24, 2021
* 8.0 (final): Fri. October 1, 2021

## Associated GitHub Milestone
* full list of associated tickets for 8.0: [milestone](https://github.com/MapServer/MapServer/milestone/54)

## Release Manager (following [RFC 34](http://mapserver.org/development/rfc/ms-rfc-34.html)) 

@jmckenna
                                                          

