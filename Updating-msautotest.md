Below is an outline of a possible update to MapServer's msautotest testing library. Comments/feedback welcome, and if deemed a good idea it can be turned into a RFC. 

Create msautotest code running as a separate Python library. Creating a separate library (hosted within the MapServer org GitHub) would allow it to be updated independently of MapServer releases, pushed to pypi etc. 
It could also be used for testing user's projects as part of CI - they would be able to create their own reference images for project releases to carry out regression testing. 
The new msautotest would aim to build on other Python libraries and reduce the amount of custom Python2 code (which would need to be udpated to Python3 at some stage). 

Features would include:

- Python2 and Python3 compatible
- allow msautotest to be run on both Linux and Windows
- allow the test suite to be pointed at different sets of reference images - this could be used for both OS (e.g. Trusty, Bionic, Windows 10, Windows 32-bit etc.) and for different MapServer versions e.g. 7.2.2, 7.4
- build the test suite around [pytest](https://docs.pytest.org/en/latest/). This would take care of lots of the test running code and test reporting (currently all custom Python code). It also has plugins such as https://pypi.python.org/pypi/pytest-html/ - this  could be used to put test results online for review as part of the CI testing
- XML validation using lxml (currently it is custom Python code), using schemas (e.g. WFS XSD files etc.) where possible
- msautotest command parsing module e.g. to parse the `# RUN_PARMS: polygon-vector.png [SHP2IMG] -m [MAPFILE] -i png -o [RESULT]` snippets
- move away from [perceptualdiff](https://github.com/myint/perceptualdiff) - this only seems to work on Linux and produces lots of false results. I was getting good results with https://github.com/JohannesBuchner/imagehash. Also pillow could be used to save the difference in outputs to a new result. 
