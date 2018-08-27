This page outlines some of the difficulties in trying to compile MapServer on older versions on Linux. 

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

## Centos5

