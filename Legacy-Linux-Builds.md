This page outlines some of the difficulties in trying to compile MapServer 7.2 on older versions on Linux. 

## Centos6

### Cairo

The default version of Cairo is 1.8.8-6.el6_6 (from 2009 based on release dates at https://www.cairographics.org/releases/)
As of 2018-08-27 from the website the cairo 1.15.12 release is available and cairo 1.14.12 is the stable release. 

Trying to compile with 1.8.8 results in the following errors (and several other identifiers are listed as undeclared e.g. CAIRO_OPERATOR_ATOP, CAIRO_OPERATOR_SCREEN, CAIRO_OPERATOR_SOURCE:

```
[ 21%] Building C object CMakeFiles/mapserver.dir/mapcairo.c.o
/mapserver-build/mapserver/mapcairo.c: In function ‘ms2cairo_compop’:
/mapserver-build/mapserver/mapcairo.c:809:14: error: ‘CAIRO_OPERATOR_MULTIPLY’ undeclared (first use in this function); did you mean ‘CAIRO_OPERATOR_ATOP’?
       return CAIRO_OPERATOR_MULTIPLY;
              ^~~~~~~~~~~~~~~~~~~~~~~
```
From https://forum.kde.org/viewtopic.php?f=269&t=114120:

> go to http://cairographics.org/releases/ and download a recent pixman and cairo.
> Build both and try to build frei0r (rerun build-kdenlive.sh if you use this script).
> I have used http://cairographics.org/releases/pixman-0.30.2.tar.gz and http://cairographics.org/releases/cairo-1.12.0.tar.gz and it solved the problem.

### GDAL

The default version installed on Centos6 is 1.7.3-15.el6
Trying to compile with this and MapServer 7.2 results in the following error:

```
[ 76%] Building CXX object CMakeFiles/mapserver.dir/mapogr.cpp.o
/mapserver-build/mapserver/mapogr.cpp: In function ‘msOGRFileInfo* msOGRFileOpen(layerObj*, const char*)’:
/mapserver-build/mapserver/mapogr.cpp:1354:20: error: ‘OGR_L_GetName’ was not declared in this scope
                    OGR_L_GetName(hLayer), OGR_L_GetGeometryColumn(hLayer));
                    ^~~~~~~~~~~~~
/mapserver-build/mapserver/mapogr.cpp:1354:20: note: suggested alternative: ‘OGR_Dr_GetName’
                    OGR_L_GetName(hLayer), OGR_L_GetGeometryColumn(hLayer));
                    ^~~~~~~~~~~~~
                    OGR_Dr_GetName
/mapserver-build/mapserver/mapogr.cpp: In function ‘int msOGRFileWhichShapes(layerObj*, rectObj, msOGRFileInfo*)’:
/mapserver-build/mapserver/mapogr.cpp:2200:33: error: ‘OGR_L_GetGeomType’ was not declared in this scope
                                 OGR_L_GetGeomType( psInfo->hLayer ) != wkbNone;
                                 ^~~~~~~~~~~~~~~~~
/mapserver-build/mapserver/mapogr.cpp:2200:33: note: suggested alternative: ‘OGR_FD_GetGeomType’
                                 OGR_L_GetGeomType( psInfo->hLayer ) != wkbNone;
                                 ^~~~~~~~~~~~~~~~~
                                 OGR_FD_GetGeomType
/mapserver-build/mapserver/mapogr.cpp:2560:13: error: ‘OGR_L_GetGeomType’ was not declared in this scope
         if( OGR_L_GetGeomType( psInfo->hLayer ) != wkbNone && bIsValidRect ) {
             ^~~~~~~~~~~~~~~~~
```

## Centos5

### CMake

The default version is 2.6. This is currently also listed as the minimum version required to build MapServer 7.2 at https://github.com/mapserver/mapserver/blob/branch-7-2/CMakeLists.txt

Trying to configure with CMake results in:

```
CMake Error at CMakeLists.txt:1039 (export):
  export Unknown arguments.
```

CMake 2.8 can be installed using ```yum install -y cmake28``` and overcomes this problem. 

  
