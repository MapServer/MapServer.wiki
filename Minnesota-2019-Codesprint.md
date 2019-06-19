This page details activities and discussions that are part of the [OSGeo Community Sprint 2019](https://wiki.osgeo.org/wiki/OSGeo_Community_Sprint_2019). 

## Development Focus

+ new Proj.4 API support - focus on Proj.4 version 6 and up only...
+ new GDAL, GEOS, PostGIS opportunities - our use of those C APIs is dated and should be reviewed
+ removing unused or unmaintained features (e.g. drop mode=browse, mode=indexquery)

## MapServer RoadMap Ideas

### 7.6 Release Ideas

_Note: any of these could be delayed until an 8.0 release but are generally non-breaking changes or enhancements from an end-user perspective._

+ SLD updates - RFC 124 underway (Jérôme Boué)
+ Paul Ramsey's suggestions for PostGIS driver performance improvements [ticket](https://github.com/mapserver/mapserver/issues/5803)
+ Implementing [#5754 POINT_Z_M by default](https://github.com/mapserver/mapserver/pull/5754)
+ [OGC WFS 3](https://github.com/opengeospatial/WFS_FES) implications
+ Autogenerating MapScript API documentation using the [autodoc approach outlined here](https://github.com/mapserver/mapserver/wiki/Python-MapScript-Updates-2018#autogenerating-mapscript-api-documentation)
+ msautotest review and possible compatibility with Python3 and pytest - see [draft wiki page](/mapserver/mapserver/wiki/Updating-msautotest)

### 8.0 Release Ideas

_Note: these could involve breaking changes of one sort another (e.g. mapfile syntax change)._

+ Mapfile syntax review and cleanup (see http://osgeo-org.1560.x6.nabble.com/Mapfile-keywords-questions-td5325378.html)
+ Formalising the Mapfile syntax in a JSONSchema used by [mappyfile](https://mappyfile.readthedocs.io/en/latest/schemas.html) and in the [draft RFC](https://mappyfile.readthedocs.io/en/latest/rfc.html#rfc123)
+ msautotest review and possible compatibility with Python3 and pytest - see [draft wiki page](/mapserver/mapserver/wiki/Updating-msautotest)
+ tile generation friendly layer controls (minzoom, maxzoom, zoom-level definition) [draft RFC](https://raw.githubusercontent.com/sdlime/docs/rfc-125/en/development/rfc/ms-rfc-125.txt)
+ MapML generation (DM) [draft RFC](https://mapserver.org/development/rfc/ms-rfc-123.html)
+ rename shp2img utility to map2img

## Project Related

+ PSC meeting
+ 7.4 release plans
+ MapServer sponsorship options / discussions

## PSC Meeting Agenda

**10am Thursday morning on IRC - so 10am CDT/GMT-5 on IRC.**

`Server: irc.freenode.net`
`Channel: #mapserver`

1. Sprint news
2. 7.4.0 release status
   * release done, website updated
   * Steve to send link to [announcement](https://mapserver.org/development/announce/7-4.html) to mapserver-users 
3. MapCache release plan
   * more than [2 years of commits](https://github.com/mapserver/mapcache/compare/rel-1-6-1...master) since last release (1.6.1)
4. v8 roadmap and release plan
5. Budget / sponsorship options
6. State of MapServer FOSS4G talk
7. AOB
