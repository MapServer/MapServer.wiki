**Date:** 2020-11-04<br>
**Author:** Steve Lime<br>
**Contact:** steve.lime@state.mn.us<br>
**Status:** In progress<br>
**Last update:** 2020-11-04<br>
**Version:** MapServer 8.0<br>

## Overview
OGC is undergoing a revolutionary effort around modernizing their API specifications to align with current technology and design patterns:

* REST
* JSON
* OpenAPI (and Swagger)

These updates also represent a clean break from the WxS specifications. This RFC is an attempt describe MapServer support for (initially) the OGC API Core and Feature server specifications.

## Proposed Approach


### New Source Files
* _mapogcapi.cpp/mapogcapi.h:_ core implementation.
* _third-party/include_nlohmann_json.hpp:_ wrapper for nhlohmann/json library.
* _third-party/include_pantor_inja.hpp:_ wrapper for Inja library.

### Source Files Changed
* _mapserv.c/mapserv.h:_ add call to msCGIIsAPIRequest() to main CGI workflow. Added function prototypes for msIsAPIRequest() and msCGIDispatchAPIRequest().
* _mapservutil.c:_ add msIsAPIRequest() and msCGIDispatchAPIRequest() functions. Update msCGILoadMap() to load a mapfile defined by API - basically the environment variable use case.
* _cgiutil.c:_ updated to use msSetError() rather than writing error messages directly.
* _maperror.c/maperror.h:_ added OGC API support to msGetVersion(). Added new error code and error message.
* _maptemplate.c/maptemplate.c:_ add api_path and api_path_length attributes to mapservObj - and alloc/free sections as appropriate.

### Build Files Changed
* _CMakeLists.txt:_ typical integration of new functionality.
* _mapserver-config.h.in:_ added USE_OGCAPI_SVR.

## Limitations/Caveats
TBD

## Backwards Compatibility Issues
None anticipated - new functionality.

## Security Implementations
TBD

## Performance Implications
There should be very little performance impact. A single function is added to the mapserv.c workflow to detect an API request. The function inspects the PATH_INFO environment variable to see if the value (if any) matches the minimum pattern for an API call as described earlier. If so, two elements  in the mapservObj are set and the request is quickly pushed into the OGC API processing workflow once a mapfile is loaded.

## Ticket ID and References

* [POC Branch](https://github.com/sdlime/mapserver/tree/ogcapi)
* [OGC API Background](https://github.com/mapserver/mapserver/wiki/OGC-API)
* [OGC API Implementation Notes](https://github.com/mapserver/mapserver/wiki/OGC-API-implementation)
* [nlohmann/json](https://github.com/nlohmann/json)
* [Inja C++ Templating Library](https://github.com/pantor/inja)

