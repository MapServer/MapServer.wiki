This page is a draft outline of a proposed new MapServer workshop for 2024. The aim would be to run through the workshop for a first time at https://2024.europe.foss4g.org/ and it can then be refined and reused for FOSS4G 2024 in  Belém (Brazil). 

The current tutorials at https://mapserver.org/tutorial/section1.html focus on CGI interface, for example https://demo.mapserver.org/cgi-bin/mapserv?map=/mapserver/apps/tutorial/htdocs/example1-9.map&layer=states&layer=modis&program=https://demo.mapserver.org/cgi-bin/mapserv
The new workshop will focus on OGC standards - both WxS and the new OGC APIs. The basics such as CLASSes and STYLEs can be reused from the original turorials. 

## Approach

- Create a new repository to store the tutorials
- Create a Docker image to host the tutorials
- Also create the tutorials so they can be added to OSGeoLive and run on the OSGeoLive MapServer instance
- Integrate with an OpenLayers front-end, with interactive examples
- Use the Natural Earth dataset which has a variety of data formats
- Jupyter Notebooks will also be considered, although this may complicate matters, as the majority of MapServer configuration requires a text editor and Mapfiles

## Other OSGeo Workshop Examples

These can be used as templates for a MapServer workshop. 

- https://dive.pygeoapi.io/
- Uses MkDocs - https://github.com/geopython/diving-into-pygeoapi
- https://geostyler.github.io/geostyler-beginner-workshop/

## Workshop Content

- Mapfile basics
  - LAYERs, CLASSes, STYLEs
  - map2img
- Creating a WMS service
- Creating a WFS service
- Working with API Features
- Next steps and Installing MapServer

## Advanced / Future content

- Creating OGC Features API templates
- WCS
- MapScript
- mappyfile
