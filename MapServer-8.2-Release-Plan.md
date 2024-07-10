## Issues to tackle for 8.2:

> :warning: MapServer 8.2.0 was released on 2024-07-08

_(see [milestone](https://github.com/MapServer/MapServer/milestone/60))_
* restructure repository, to move all source code into /src folder ([#6837](https://github.com/MapServer/MapServer/issues/6837)) :heavy_check_mark:
* remove sym2img.c from codebase ([#6593](https://github.com/MapServer/MapServer/issues/6593)) :heavy_check_mark:
* handle templates + Includes ([#6113](https://github.com/MapServer/MapServer/issues/6113)) :heavy_check_mark:
* handle EMPTY query response ([#6907](https://github.com/MapServer/MapServer/issues/6907)) :heavy_check_mark:
* remove support for GDAL < 3 ([#6901](https://github.com/MapServer/MapServer/pull/6901)) :heavy_check_mark:
* remove support for PROJ < 6 ([#6900](https://github.com/MapServer/MapServer/pull/6900)) :heavy_check_mark:
* OGC API Features: implement Part 2 - CRS ([#6893](https://github.com/MapServer/MapServer/pull/6893)) :heavy_check_mark:
* allow custom projections to be requested via WMS ([#6795](https://github.com/MapServer/MapServer/pull/6795)) :heavy_check_mark:
* allow mapfiles to be accessed via URL Keys ([#6862](https://github.com/MapServer/MapServer/pull/6862)) :heavy_check_mark:
* allow expressions in LABEL PRIORITY ([#6884](https://github.com/MapServer/MapServer/pull/6884)) :heavy_check_mark:
* RFC 138 Implementation - Reference SLD files in Mapfiles ([#7034](https://github.com/MapServer/MapServer/pull/7034)) :heavy_check_mark:

### Release Schedule
* Feature freeze:  Fri. March 8, 2024
* 8.2-beta1: Thurs. June 6, 2024
* 8.2-beta2: Sat. June 8, 2024
* 8.2-rc1: Fri. June 14, 2024
* 8.2-rc2: Thurs. June 27, 2024
* 8.2-rc3: Fri. June 28, 2024
* 8.2 (final): Fri. July 5, 2024