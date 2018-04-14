This wiki page lists development tasks relating to updating Python MapScript to work with the latest MapServer API and with Python3. See discussions at
http://lists.osgeo.org/pipermail/mapserver-dev/2018-April/thread.html for more details. 

## Task List

- [x] Fix full test suite for Python2. See [Fixing MapScript unit tests for Python2](https://github.com/mapserver/mapserver/pull/5569)
- [x] Fix full test suite for Python3. See [Fix Python3 syntax issues in Python tests](https://github.com/mapserver/mapserver/pull/5572)
- [x] Run full Python test suite on Appveyor (Windows)
- [x] Update MapScript to work with Python3. See [Add MapScript support for Python 3.x](https://github.com/mapserver/mapserver/pull/5561)
- [ ] Run full Python test suite on Travis (Linux)
- [ ] Run full test suite for both Python 2.7 and Python 3.6
- [ ] Remove redundant pygdioctx library and related code
- [ ] Update setup.py 
- [ ] Update README.txt
- [ ] Create wheels for MS 7.0.7 and upload to PyPI
- [ ] Update C# MapScript to build with SWIG 3.x. See [SWIG 3 and C# Bindings not compiling](https://github.com/mapserver/mapserver/issues/5575) and [WIP Pull Request](https://github.com/mapserver/mapserver/pull/5583)
- [ ] Update Python MapScript examples
- [ ] Update Python MapScript documentation
- [ ] Update generic MapScript API documentation
- [ ] Review outstanding Python MapScript issues

## Versioning Notes

In PyPI you can only change deployment packages by changing version number. 

I propose versioning following MapServer versioning (as the package will need to match the binaries), with an additional descriptor at the end to allow for some beta releases and patches. This follows [PEP 440 guidelines](https://packaging.python.org/tutorials/distributing-packages/#standards-compliance-for-interoperability).

e.g. 7.0.7a1, 7.0.7rc1, 7.0.7, 7.0.7.post1 etc. 

## Possible Tasks

- PEP8 compliance of all Python code (similar to suggested for GDAL at https://lists.osgeo.org/pipermail/gdal-dev/2018-April/048381.html)
- Update python/CMakeLists.txt to use SWIG_ADD_MODULE. Currently warnings about SWIG_ADD_LIBRARY is deprecated.  Use SWIG_ADD_LIBRARY instead (for CMake 3.8+ - see https://cmake.org/cmake/help/v3.8/release/3.8.html). 
- Update hashTableObj API - see https://github.com/mapserver/mapserver/issues/5582
## Related Pull Requests

See above. 