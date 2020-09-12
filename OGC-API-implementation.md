# Some ramblings about OGC API Implementation for MapServer

[OGC API Background Documentation](https://github.com/mapserver/mapserver/wiki/OGC-API)

## WebServer Issues

At least for new versions of Apache you can specify a path beyond the CGI script and the script itself is executed so it should be possible to pick up that additional path information (via PATH_INFO) and parse it. For example, https://maps1.dnr.state.mn.us/cgi-bin/mapserv74/mymapfile/api/route executes MapServer.

## API Form

Seems to me that we need to support potentially multiple API end points - so OGC API and perhaps others, even a simple wrapper around the native MapServer CGI interface.

* Base path needs to encapsulate a reference to a mapfile, most likely via an environment variable or some other type of mapfile registry (/etc/mapfile.conf).
* Base path needs to encapsulate a reference to the broader API type, e.g. ogcapi.
* Exact order of these elements TBD...

So, you'd end up with a basic form of http(s)://myserver.org/cgi-bin/mapserv/{mapfile env}/{api type}/{api/pathing/machinery}

## Functional Implementation Needs

* A function in the core CGI to detect and grab the PATH_INFO content. The function needs enough capability to access the mapfile and API type information and then call the appropriate API router.
* A collection of functions/methods to handle a particular API type - so Tom's mapogcapi.c consisting of:
  * A router that handles path parsing and delegation.
  * Functions/methods that handle actual processing and wrap core MapServer functionality.
* Primary output format is JSON (required) and would use a JSON library internally. 
* Additional formats could use the OUTPUTFORMATs already supported. 
* There are some special cases associated with metadata and HTML that could be handled using HTML templates that we provide. The templates would require only a reference to the mapfile being used and would themselves consume the JSON equivalents of the data. Something like underscore.js and Bootstrap could be used to present the data in a MapServer-branded template. These templates would be distributed with MapServer and referenced by metadata but would be completely external to the source code and could be easily updated by a user. HTML templates also support includes (similar to SSI) so we can have common headers, footers, CSS, etc...

## Questions...

* Should this be done in C++ from the start? **YES!**
* Any good libraries for:
  * parsing routes
  * constructing JSON - see https://github.com/nlohmann/json
* Role of ows_* metadata, might need additional namespace specific to OGC API
* Scope - just basic Features support or something broader?
* Timing - there seems to be interest in some level of support being introduced as part of 8.0, even if just experimental in nature.
* HTML support is [recommended](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html#_requirements_class_html), along with schema.org annotations

## Next Steps

* Draft RFC development
* Proof-of-concept development (informs RFC)
* Level of effort estimate (code, documentation, demo)
 