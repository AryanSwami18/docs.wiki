# Packages list (A~G)

Here are all the verified Python packages listed in alphabetical order from A to G. All the packages are tested on Linux on IBM Z for the following distributions:

*   Ubuntu (16.04)
*   RHEL (7.3)
*   SLES (12 SP2)

_**General Notes**_
* Complete the build procedures by using a user role with standard permissions, unless otherwise specified.

* All the fixes are verified using their latest working version recipes acquired at porting time. 

_**Table Legends**_
* **"yes"** _means the package can be installed directly without being built from recipes. Or it can be built and installed using a recipe and doesn't require additional changes._
* **"N/A"** _means the package is not applicable. If "N/A" is in the version column, it means the whole package is not applicable for Linux on IBM Z; otherwise it means the package is not applicable for the that specific Python version._
* **"change required"** _means the package can be built with changes in the recipe, and the link will point to the detailed fix._
* **"skipped"** _means the package is currently skipped._

| Package name | Version | Python 2.7 Environment | Python 3.5 Environment | Python 3.6 Environment |
| :----------: | :-----: | :--------------------: | :--------------------: | :--------------------: |
| affine | 2.0.0.post1 | [yes](#affine) | [yes](#affine) | [yes](#affine) |
| alabaster | 0.7.10 | [yes](#alabaster) | [yes](#alabaster) | [yes](#alabaster) |
| alpaca_static | 1.5.22 | [yes](#alpaca_static) | [yes](#alpaca_static) | [yes](#alpaca_static) |
| anaconda-clean | 1.1.0 | [yes](#anaconda-clean) | [yes](#anaconda-clean) | [yes](#anaconda-clean) |
| anaconda-client | 1.2.2 | [yes](#anaconda-client) | [yes](#anaconda-client) | [yes](#anaconda-client) |
| anaconda-navigator | 1.6.2 | [yes](#anaconda-navigator) | [yes](#anaconda-navigator) | [yes](#anaconda-navigator) |
| anaconda-project | 0.6.0 | [yes](#anaconda-project) | [yes](#anaconda-project) | [yes](#anaconda-project) |
| anaconda-verify | 1.3.7 | [yes](#anaconda-verify) | [yes](#anaconda-verify) | [yes](#anaconda-verify) |
| ansi2html | 1.2.0 | [yes](#ansi2html) | [yes](#ansi2html) | [yes](#ansi2html) |
| anyqt | skipped | - | - | - |
| apipkg | 1.4 | [yes](#apipkg) | [yes](#apipkg) | [yes](#apipkg) |
| appdirs | 1.4.3 | [yes](#appdirs) | [yes](#appdirs) | [yes](#appdirs) |
| appnope | N/A | - | - | - |
| appscript | N/A | - | - | - |
| apptools | 4.4.0 | [yes](#apptools) | [yes](#apptools) | [yes](#apptools) |
| apr | 1.5.2 | [change required](#apr) | [change required](#apr) | [change required](#apr)  |
| asn1crypto | 0.22.0 | [yes](#asn1crypto) | [yes](#asn1crypto) | [yes](#asn1crypto) |
| astroid | 1.5.2 | [change required](#astroid) | [change required](#astroid) | [change required](#astroid)  |
| astropy | 1.3.3 | [change required](#astropy) | [change required](#astropy) | [change required](#astropy)  |
| atom | 0.3.10 | [yes](#atom) | N/A | N/A |
| attrs | 17.2.0 | [yes](#attrs) | [yes](#attrs) | [yes](#attrs) |
| autoconf | 2.69 | [change required](#autoconf) | [change required](#autoconf) | [change required](#autoconf) |
| automake | 1.15 | [change required](#automake) | [change required](#automake) | [change required](#automake) |  
| automat | 0.6.0 | [change required](#automat) | [change required](#automat) | [change required](#automat)  |
| awscli | 1.11.99 | [change required](#awscli) | [change required](#awscli) | [change required](#awscli)  |
| azure | 2.0.0 | [change required](#azure) | [change required](#azure) | [change required](#azure)  |
| babel | 2.4.0 | [yes](#babel) | [yes](#babel) | [yes](#babel) |
| backports | 1.0 | [yes](#backports) | [yes](#backports) | [yes](#backports) |
| backports_abc | 0.5 | [yes](#backports_abc) | [yes](#backports_abc) | [yes](#backports_abc) |
| backports.shutil_get_terminal_size | 1.0.0 | [yes](#backportsshutil_get_terminal_size) | [yes](#backportsshutil_get_terminal_size) | [yes](#backportsshutil_get_terminal_size) |
| basemap | 1.0.7 | [change required](#basemap) | [change required](#basemap) | [change required](#basemap)  |
| bcolz | N/A | - | - | - |
| bcrypt | 3.1.3 | [yes](#bcrypt) | [yes](#bcrypt) | [yes](#bcrypt) |
| beautifulsoup4 | 4.6.0 | [yes](#beautifulsoup4) | [yes](#beautifulsoup4) | [yes](#beautifulsoup4) |
| biopython | 1.69 | [change required](#biopython) | [change required](#biopython) | [change required](#biopython)  |
| bitarray | 0.8.1 | [yes](#bitarray) | [yes](#bitarray) | [yes](#bitarray) |
| bkcharts | 0.1 | [change required](#bkcharts) | [change required](#bkcharts) | [change required](#bkcharts)  |
| blaze | 0.10.1 | [change required](#blaze) | [change required](#blaze) | [change required](#blaze)  |
| bleach | 1.5.0 | [yes](#bleach) | [yes](#bleach) | [yes](#bleach) |
| blist | 1.3.6 | [yes](#blist) | [yes](#blist) | [yes](#blist) |
| bokeh | 0.12.5 | [change required](#bokeh) | [change required](#bokeh) | [change required](#bokeh)  |
| boost | 0.1 | [change required](#boost) | [change required](#boost) | [change required](#boost)  |
| boto | 2.47.0 | [yes](#boto) | [yes](#boto) | [yes](#boto) |
| boto3 | 1.4.4 | [yes](#boto3) | [yes](#boto3) | [yes](#boto3) |
| botocore | 1.5.59 | [yes](#botocore) | [yes](#botocore) | [yes](#botocore) |
| bottlechest | 0.7.1 | [change required](#bottlechest) | [change required](#bottlechest) | [change required](#bottlechest)  |
| bottleneck | 1.2.1 | [yes](#bottleneck) | [yes](#bottleneck) | [yes](#bottleneck) |
| bsddb | 1.0 | [change required](#bsddb) | N/A | N/A |
| bsdiff4 | 1.1.4 | [yes](#bsdiff4) | [yes](#bsdiff4) | [yes](#bsdiff4) |
| btrees | 4.4.1 | [yes](#btrees) | [yes](#btrees) | [yes](#btrees) |
| bz2file | 0.98 | [yes](#bz2file) | [yes](#bz2file) | [yes](#bz2file) |
| bzip2 | 1.0.6 | [change required](#bzip2) | [change required](#bzip2) | [change required](#bzip2) |
| cachecontrol | 0.12.3 | [yes](#cachecontrol) | [yes](#cachecontrol) | [yes](#cachecontrol) |
| cached-property | 1.3.0 | [yes](#cached-property) | [yes](#cached-property) | [yes](#cached-property) |
| cairo | 1.14.6 | [change required](#cairo) | [change required](#cairo) | [change required](#cairo)  |
| casuarius | 1.1 | [change required](#casuarius) | [change required](#casuarius) | [change required](#casuarius)  |
| cdecimal | 2.3 | [yes](#cdecimal) | [yes](#cdecimal) | [yes](#cdecimal) |
| certifi | 2016.9.26 | [change required](#certifi) | [change required](#certifi) | [change required](#certifi) |
| cffi | 1.10.0 | [change required](#cffi) | [change required](#cffi) | [change required](#cffi)  |
| chainer | N/A | - | - | - |
| chalmers | 0.7.9 | [yes](#chalmers) | [yes](#chalmers) | [yes](#chalmers) |
| chameleon | 3.1 | [yes](#chameleon) | [yes](#chameleon) | [yes](#chameleon) |
| chardet | 3.0.3 | [yes](#chardet) | [yes](#chardet) | [yes](#chardet) |
| cheetah | 2.4.4 | [yes](#cheetah) | N/A | N/A |
| cheroot | 5.5.0 | [change required](#cheroot) | [change required](#cheroot) | [change required](#cheroot) |
| cherrypy | 10.2.2 | [yes](#cherrypy) | [yes](#cherrypy) | [yes](#cherrypy) |
| chest | 0.2.3 | [yes](#chest) | [yes](#chest) | [yes](#chest) |
| chrpath | 0.15 | [yes](#chrpath) | [yes](#chrpath) | [yes](#chrpath) |
| click | 6.7 | [yes](#click) | [yes](#click) | [yes](#click) |
| click-plugins | 1.0.3 | [yes](#click-plugins) | [yes](#click-plugins) | [yes](#click-plugins) |
| cligj | 0.4.0 | [yes](#cligj) | [yes](#cligj) | [yes](#cligj) |
| cloudpickle | 0.3.1 | [yes](#cloudpickle) | [yes](#cloudpickle) | [yes](#cloudpickle) |
| clyent | 1.2.1 | [yes](#clyent) | [yes](#clyent) | [yes](#clyent) |
| cmake | 3.6.3 | [change required](#cmake) | [change required](#cmake) | [change required](#cmake)  |
| colander | 1.3.3 | [yes](#colander) | [yes](#colander) | [yes](#colander) |
| colorama | 0.3.9 | [yes](#colorama) | [yes](#colorama) | [yes](#colorama) |
| colorcet | 0.9.1 | [yes](#colorcet) | [yes](#colorcet) | [yes](#colorcet) |
| comtypes | N/A | - | - | -  |
| conda | 4.3.21 | [yes](#conda) | [yes](#conda) | [yes](#conda)  |
| conda-build | 2.1.16 | [yes](#conda-build) | [yes](#conda-build) | [yes](#conda-build) |
| conda-build-all | 1.0.2 | [yes](#conda-build-all) | [yes](#conda-build-all) | [yes](#conda-build-all) |
| conda-env | 2.4.2 | [yes](#conda-env) | [yes](#conda-env) | [yes](#conda-env)  |
| conda-verify | 2.0.0 | [yes](#conda-verify) | [yes](#conda-verify) | [yes](#conda-verify) |
| configargparse | 0.12.0 | [yes](#configargparse) | [yes](#configargparse) | [yes](#configargparse) |
| configobj | 5.0.6 | [yes](#configobj) | [yes](#configobj) | [yes](#configobj) |
| configparser | 3.5.0 | [yes](#configparser) | [yes](#configparser) | [yes](#configparser) |
| console_shortcut | N/A | - | - | - |
| constantly | 15.1.0 | [yes](#constantly) | [yes](#constantly) | [yes](#constantly) |
| constructor | 1.5.5 | [yes](#constructor) | [yes](#constructor) | [yes](#constructor) |
| contextlib2 | 0.5.5 | [yes](#contextlib2) | [yes](#contextlib2) | [yes](#contextlib2) |
| cookies | 2.2.1 | [yes](#cookies) | [yes](#cookies) | [yes](#cookies) |
| cornice | 2.4.0 | [yes](#cornice) | [yes](#cornice) | [yes](#cornice) |
| coverage | 4.4.1 | [yes](#coverage) | [yes](#coverage) | [yes](#coverage) |
| cryptography | 1.9 | [change required](#cryptography) | [change required](#cryptography) | [change required](#cryptography)  |
| cssselect | 1.0.1 | [yes](#cssselect) | [yes](#cssselect) | [yes](#cssselect) |
| csvkit | 1.0.2 | [yes](#csvkit) | [yes](#csvkit) | [yes](#csvkit) |
| cubes | 1.1 | [change required](#cubes) | [change required](#cubes) | [change required](#cubes)  |
| curl | 7.52.1 | [change required](#curl) | [change required](#curl) | [change required](#curl)  |
| cvxcanon | 0.1.1 | [yes](#cvxcanon) | [yes](#cvxcanon) | [yes](#cvxcanon) |
| cvxopt | 1.1.9 | [change required](#cvxopt) | [change required](#cvxopt) | [change required](#cvxopt)  |
| cycler | 0.10.0 | [yes](#cycler) | [yes](#cycler) | [yes](#cycler) |
| cymem | 1.31.2 | [change required](#cymem) | [yes](#cymem) | [yes](#cymem) |
| cypari | N/A | - | - | - |
| cython | 0.25.2 | [yes](#cython) | [yes](#cython) | [yes](#cython) |
| cytoolz | 0.8.2 | [yes](#cytoolz) | [yes](#cytoolz) | [yes](#cytoolz) |
| dask | 0.14.3 | [change required](#dask) | [change required](#dask) | [change required](#dask)  |
| datashader | 0.4.0 | [change required](#datashader) | [change required](#datashader) | [change required](#datashader)  |
| datashape | 0.5.2 | [yes](#datashape) | [yes](#datashape) | [yes](#datashape) |
| datrie | 0.7.1 | [yes](#datrie) | [yes](#datrie) | [yes](#datrie) |
| db | 0.1.1 | [change required](#db) | N/A | N/A |
| dbf | 0.96.8 | [change required](#dbf) | [yes](#dbf) | [yes](#dbf) |
| dbus | 1.11.2 | [change required](#dbus) | [change required](#dbus) | [change required](#dbus) |
| dbus-glib | 0.108 | [yes](#dbus-glib) | [yes](#dbus-glib) | [yes](#dbus-glib) |
| dbus-python | 1.2.0 | [yes](#dbus-python) | [yes](#dbus-python) | [yes](#dbus-python) |
| decorator | 4.0.11 | [yes](#decorator) | [yes](#decorator) | [yes](#decorator) |
| dill | 0.2.6 | [yes](#dill) | [yes](#dill) | [yes](#dill) |
| distributed | 1.16.3 | [change required](#distributed) | [yes](#distributed) | [yes](#distributed) |
| django | 1.11.2 | [change required](#django) | [change required](#django) | [change required](#django)  |
| dnspython | 1.15.0 | [yes](#dnspython) | [yes](#dnspython) | [yes](#dnspython) |
| docopt | 0.6.2 | [yes](#docopt) | [yes](#docopt) | [yes](#docopt) |
| docutils | 0.14rc1 | [yes](#docutils) | [yes](#docutils) | [yes](#docutils) |
| ecdsa | 0.13 | [yes](#ecdsa) | [yes](#ecdsa) | [yes](#ecdsa) |
| ecos | 2.0.4 | [yes](#ecos) | [yes](#ecos) | [yes](#ecos) |
| entrypoints | 0.2.2 | [change required](#entrypoints) | [change required](#entrypoints) | [change required](#entrypoints)  |
| enum34 | 1.1.6 | [yes](#enum34) | N/A | N/A |
| envisage | 4.6.0 | [yes](#envisage) | [yes](#envisage) | [yes](#envisage) |
| ephem | 3.7.6.0 | [yes](#ephem) | [yes](#ephem) | [yes](#ephem) |
| essbasepy | 11.1.2012.0514 | [change required](#essbasepy) | [change required](#essbasepy) | [change required](#essbasepy)  |
| et_xmlfile | 1.0.1 | [yes](#et_xmlfile) | [yes](#et_xmlfile) | [yes](#et_xmlfile) |
| execnet | 1.4.1 | [change required](#execnet) | [yes](#execnet) | [yes](#execnet) |
| expat | 2.1.0 | [yes](#expat) | [yes](#expat) | [yes](#expat) |
| expressions | 0.2.3 | [yes](#expressions) | [yes](#expressions) | [yes](#expressions) |
| fabric | 1.13.2 | [change required](#fabric) | N/A | N/A |
| fastcache | 1.0.2 | [yes](#fastcache) | [yes](#fastcache) | [yes](#fastcache) |
| feedparser | 5.2.1 | [yes](#feedparser) | [yes](#feedparser) | [yes](#feedparser) |
| filelock | 2.0.8 | [yes](#filelock) | [yes](#filelock) | [yes](#filelock) |
| fiona | 1.7.6 | [change required](#fiona) | [change required](#fiona) | [change required](#fiona)  |
| flake8 | 3.3.0 | [yes](#flake8) | [yes](#flake8) | [yes](#flake8) |
| flask | 0.12.2 | [yes](#flask) | [yes](#flask) | [yes](#flask) |
| flask-cors | 3.0.2 | [yes](#flask-cors) | [yes](#flask-cors) | [yes](#flask-cors) |
| flask-login | 0.4.0 | [yes](#flask-login) | [yes](#flask-login) | [yes](#flask-login) |
| flask-wtf | 0.14.2 | [yes](#flask-wtf) | [yes](#flask-wtf) | [yes](#flask-wtf) |
| fontconfig | 2.12.1 | [yes](#fontconfig) | [yes](#fontconfig) | [yes](#fontconfig) |
| freeglut | 2.8.1 | [change required](#freeglut) | [change required](#freeglut) | [change required](#freeglut)  |
| freetype | 2.5.2 | [yes](#freetype) | [yes](#freetype) | [yes](#freetype) |
| freeimage | 3.17.0 | [change required](#freeimage) | [change required](#freeimage) | [change required](#freeimage)  |
| ftfy | 5.1.1 | [change required](#ftfy) | [yes](#ftfy) | [yes](#ftfy) |
| fuel | 0.2.0 | [change required](#fuel) | [change required](#fuel) | [change required](#fuel)  |
| funcsigs | 1.0.2 | [yes](#funcsigs) | N/A | N/A |
| functools32 | 3.2.3_2 | [change required](#functools32) | N/A | N/A |
| future | 0.16.0 | [yes](#future) | [yes](#future) | [yes](#future) |
| futures | 3.1.1 | [yes](#futures) | [yes](#futures) | [yes](#futures) |
| gdal | 2.2.0 | [yes](#gdal) | [yes](#gdal) | [yes](#gdal)  |
| gdata | 2.0.18 | [yes](#gdata) | N/A | N/A |
| gdbm | 1.11 | [yes](#gdbm) | N/A | N/A |
| gensim | 2.1.0 | [yes](#gensim) | [yes](#gensim) | [yes](#gensim) |
| genson | 0.2.1 | [yes](#genson) | [yes](#genson) | [yes](#genson) |
| geos | 0.2.0 | [yes](#geos) | [yes](#geos) | [yes](#geos) |
| geotiff | 1.4.2 | [change required](#geotiff) | [change required](#geotiff) | [change required](#geotiff)  |
| get_terminal_size | 1.0.0 | [yes](#get_terminal_size) | [yes](#get_terminal_size) | [yes](#get_terminal_size) |
| gettext | 0.19.7 | [yes](#gettext) | [yes](#gettext) | [yes](#gettext) |
| gevent | 1.2.1 | [yes](#gevent) | [yes](#gevent) | [yes](#gevent) |
| gevent-websocket | 0.10.1 | [yes](#gevent-websocket) | [yes](#gevent-websocket) | [yes](#gevent-websocket) |
| git | 2.6.4 | [change required](#git) | [change required](#git) | [change required](#git)  |
| gitdb2 | 2.0.2 | [yes](#gitdb2) | [yes](#gitdb2) | [yes](#gitdb2) |
| gitpython | 2.1.5 | [change required](#gitpython) | [change required](#gitpython) | [change required](#gitpython) |
| glib | 2.50.2 | [change required](#glib) | [change required](#glib) | [change required](#glib) |
| glueviz | skipped | - | - | - |
| googlecl | 0.9.12 | [yes](#googlecl) | [change required](#googlecl) | [change required](#googlecl) |
| grako | 3.10.1 | [yes](#grako) | [yes](#grako) | [yes](#grako) |
| graphite-web | 1.0.2 | [change required](#graphite-web) | [change required](#graphite-web) | [change required](#graphite-web)  |
| graphviz | 0.7.1 | [yes](#graphviz) | [yes](#graphviz) | [yes](#graphviz) |
| greenlet | 0.4.12 | [yes](#greenlet) | [yes](#greenlet) | [yes](#greenlet) |
| grin | 1.2.1 | [yes](#grin) | N/A | N/A |
| gst-plugins-base | 1.8.0 | [change required](#gst-plugins-base) | [change required](#gst-plugins-base) | [change required](#gst-plugins-base) |
| gstreamer | 1.8.0 | [change required](#gstreamer) | [change required](#gstreamer) | [change required](#gstreamer) |
| gunicorn | 19.7.1 | [change required](#gunicorn) | [change required](#gunicorn) | [change required](#gunicorn) |

##

### affine
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### alabaster
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### alpaca_static
   *  **Rebuild needed:** No

### anaconda-clean
   *  **Rebuild needed:** No

### anaconda-client
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### anaconda-navigator
   *  **Rebuild needed:** No

### anaconda-project
   *  **Rebuild needed:** No

### anaconda-verify
   *  **Rebuild needed:** No

### ansi2html
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### apipkg
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### appdirs
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### apptools
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### apr
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      ```
      vim <apr-recipe>/build.sh
      ```
      ```diff
            @@ -6,13 +6,13 @@ API_VER=1.2.1
      
       # These three are built together because the builds depend on one another.
      
      -curl http://www.interior-dsgn.com/apache/apr/apr-${APR_VER}.tar.bz2 -o apr.tar.bz2
      -curl http://www.interior-dsgn.com/apache/apr/apr-util-${APU_VER}.tar.bz2 -o apr-util.tar.bz2
      -curl http://www.interior-dsgn.com/apache/apr/apr-iconv-${API_VER}.tar.bz2 -o apr-iconv.tar.bz2
      +curl http://apache.mirror.iweb.ca//apr/apr-1.5.2.tar.gz -o apr.tar.gz
      +curl http://apache.mirror.iweb.ca//apr/apr-util-1.5.4.tar.gz -o apr-util.tar.gz
      +curl http://apache.mirror.iweb.ca//apr/apr-iconv-1.2.1.tar.gz -o apr-iconv.tar.gz
      
      -tar -jxf apr.tar.bz2
      -tar -jxf apr-util.tar.bz2
      -tar -jxf apr-iconv.tar.bz2
      +tar -xvf apr.tar.gz
      +tar -xvf apr-util.tar.gz
      +tar -xvf apr-iconv.tar.gz
      
       mv apr-${APR_VER} apr
       mv apr-util-${APU_VER} apr-util
      ```

### asn1crypto
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### astroid
   *  **Rebuild needed:** Yes
    *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      ```
      vim <astroid-recipe>/meta.yaml
      ```
      ```diff
      @@ -30,14 +30,14 @@ requirements:
         build:
           - python
           - setuptools
      -    - lazy_object_proxy
      +    - lazy-object-proxy
           - six
           - wrapt
      
         run:
           - python
           - setuptools
      -    - lazy_object_proxy
      +    - lazy-object-proxy
           - six
           - wrapt
      ```

###  astropy
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      Conda skeleton pypi recipe with fix as follows:
 
      Disable the installation check of `pypi.py`
      ```
      vim /<source_root>/miniconda3/lib/python3.6/site-packages/conda_build/skeletons/pypi.py
      ```
      ```diff
      @@ -948,8 +948,8 @@ def get_pkginfo(package, filename, pypiurl, md5, python_version, extra_specs, co
               print("working in %s" % tempdir)
               src_dir = get_dir(tempdir)
               # TODO: find args parameters needed by run_setuppy
      -        run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
      -                    setup_options=setup_options)
      +        #run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
      +        #            setup_options=setup_options)
               try:
                   with open(join(tempdir, 'pkginfo.yaml')) as fn:
                       pkg_info = yaml.load(fn)
      ```
      
      Then create and edit the recipe
      ```
      conda skeleton pypi astropy
      mv astropy <astropy-recipe>
      ```

   *  **Fix:**

      ```
      vim <astropy-recipe>/meta.yaml
      ```
      ```diff
      @@ -29,9 +29,11 @@ source:
       requirements:
         build:
           - python
      +    - numpy
      
         run:
           - python
      +    - numpy
      
       # test:
         # Python imports
      ```
      Revert changes in `pypi.py`
      ```diff
      @@ -948,8 +948,8 @@ def get_pkginfo(package, filename, pypiurl, md5, python_version, extra_specs, co
               print("working in %s" % tempdir)
               src_dir = get_dir(tempdir)
               # TODO: find args parameters needed by run_setuppy
      -        #run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
      -        #            setup_options=setup_options)
      +        run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
      +                    setup_options=setup_options)
               try:
                   with open(join(tempdir, 'pkginfo.yaml')) as fn:
                       pkg_info = yaml.load(fn)
      ```


### atom
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### attrs
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### autoconf
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      *  Ubuntu, SLES

         No need
      *  RHEL
         ```
         sudo yum install perl-Data-Dumper
         ```

### automake
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      *  Ubuntu, SLES

         No need
      *  RHEL
         ```
         sudo yum install perl-Thread-Queue
         ```

###  automat
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
 
      ```
      vim <automat-recipe>/meta.yaml
      ```
      ```diff
      @@ -36,9 +36,7 @@ requirements:
      
         run:
           - python
      -    - twisted
           - attrs
      -    - graphviz
           - six
      
       test:
      ```


###  awscli
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
 
      ```
      vim <awscli-recipe>/meta.yaml
      ```
      ```diff
      @@ -30,6 +30,7 @@ requirements:
         build:
           - python
           - setuptools
      +    - pyasn1
           - botocore ==1.5.92
           - colorama >=0.2.5,<=0.3.7
           - docutils >=0.10
      @@ -39,6 +40,7 @@ requirements:
      
         run:
           - python
      +    - pyasn1
           - botocore ==1.5.92
           - colorama >=0.2.5,<=0.3.7
           - docutils >=0.10
      ```


###  azure
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
 
      ```
      vim <azure-recipe>/meta.yaml
      ```
      ```diff
      @@ -10,9 +10,9 @@ source:
          # List any patch files here
          # - fix.patch
      
      -# build:
      +build:
         # noarch_python: True
      -  # preserve_egg_dir: True
      +  preserve_egg_dir: True
         # entry_points:
           # Put any entry points (scripts to be generated automatically) here. The
           # syntax is module:function.  For example
      @@ -30,27 +30,11 @@ requirements:
         build:
           - python
           - setuptools
      -    - azure-mgmt~ 1.0.0
      -    - azure-batch~ 3.0.0
      -    - azure-datalake-store~ 0.0.9
      -    - azure-graphrbac~ 0.30.0
      -    - azure-keyvault~ 0.3.3
      -    - azure-servicebus~ 0.21.1
      -    - azure-servicefabric~ 5.6.130
      -    - azure-storage~ 0.34.2
      -    - azure-servicemanagement-legacy~ 0.20.6
      +    - requests ==2.14.1
      
         run:
           - python
      -    - azure-mgmt~ 1.0.0
      -    - azure-batch~ 3.0.0
      -    - azure-datalake-store~ 0.0.9
      -    - azure-graphrbac~ 0.30.0
      -    - azure-keyvault~ 0.3.3
      -    - azure-servicebus~ 0.21.1
      -    - azure-servicefabric~ 5.6.130
      -    - azure-storage~ 0.34.2
      -    - azure-servicemanagement-legacy~ 0.20.6
      +    - requests ==2.14.1
      
       # test:
         # Python imports
      ```



### babel
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### backports
   *  **Rebuild needed:** No

### backports_abc
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### backports.shutil_get_terminal_size
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  basemap
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
 
      ```
      vim <basemap-recipe>/meta.yaml
      ```
      ```diff
      @@ -29,9 +29,16 @@ source:
       requirements:
         build:
           - python
      +    - numpy
      +    - matplotlib
      +    - geos
      
         run:
           - python
      +    - six
      +    - pyparsing
      +    - numpy
      +    - matplotlib
      
       test:
         # Python imports
      ```

### bcrypt
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### beautifulsoup4
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  biopython
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
 
      ```
      vim <biopython-recipe>/build.sh
      ```
      ```diff
      @@ -29,9 +29,12 @@ source:
       requirements:
         build:
           - python
      +    - numpy
      
         run:
           - python
      +    - numpy
      +    - reportlab
      
       test:
         # Python imports
      @@ -74,7 +77,7 @@ test:
           - Bio.Nexus
           - Bio.PDB
           - Bio.PDB.QCPSuperimposer
      -    - Bio.PDB.mmtf
      +    #- Bio.PDB.mmtf
           - Bio.Pathway
           - Bio.Pathway.Rep
           - Bio.Phylo
      ```


### bitarray
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  bkcharts
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
 
      ```
      vim <bkcharts-recipe>/meta.yaml
      ```
      ```diff
      @@ -32,11 +32,13 @@ requirements:
           - setuptools
           - six >=1.5.2
           - numpy >=1.7.1
      +    - bokeh
      
         run:
           - python
           - six >=1.5.2
           - numpy >=1.7.1
      +    - bokeh
      
       test:
         # Python imports
      ```


###  blaze
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**

      ```
      vim <blaze-recipe>/meta.yaml
      ```
      ```diff
      @@ -37,7 +37,7 @@ requirements:
           - psutil
           - sqlalchemy >=0.8.0
           - toolz
      -    - contextlib2
      +    - pandas <=0.18
      
         run:
           - python
      @@ -47,17 +47,19 @@ requirements:
           - psutil
           - sqlalchemy >=0.8.0
           - toolz
      -    - contextlib2
      +    - pandas <=0.18
      +    - pyyaml
      +    - requests
      
       test:
         # Python imports
         imports:
           - blaze
      -    - blaze/compute
      -    - blaze/expr
      -    - blaze/server
      -    - blaze/server/tests
      -    - blaze/tests
      +    - blaze.compute
      +    - blaze.expr
      +    - blaze.server
      +    - blaze.server.tests
      +    - blaze.tests
      
         commands:
           # You can put test commands to be run here.  Use this to test that the
      ```


### bleach
   *  **Rebuild needed:** No

### blist
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  bokeh
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**

      ```
      vim <bokeh-recipe>/meta.yaml
      ```
      ```diff
      @@ -38,7 +38,6 @@ requirements:
           - jinja2 >=2.7
           - numpy >=1.7.1
           - tornado >=4.3
      -    - futures >=3.0.3
      
         run:
           - python
      @@ -49,7 +48,8 @@ requirements:
           - jinja2 >=2.7
           - numpy >=1.7.1
           - tornado >=4.3
      -    - futures >=3.0.3
      +    - pandas
      +    - matplotlib
      
       test:
         # Python imports
      ```
   
   
###  boost
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      
      ```
      vim <boost-recipe>/meta.yaml
      ```
      ```diff
      @@ -30,12 +30,12 @@ requirements:
         build:
           - python
           - setuptools
      -    - mastodon.py
      +    #- mastodon.py
           - sqlalchemy
      
         run:
           - python
      -    - mastodon.py
      +    #- mastodon.py
           - sqlalchemy
      
       test:
      ```


### boto
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### boto3
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### botocore
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  bottlechest
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**

      ```
      vim <bottlechest-recipe>/meta.yaml
      ```
      ```diff
      @@ -30,33 +30,36 @@ requirements:
         build:
           - python
           - setuptools
      +    - numpy
      
         run:
           - python
      +    - numpy
      +    - scipy
      
       test:
         # Python imports
         imports:
           - bottlechest
      -    - bottlechest/benchmark
      -    - bottlechest/slow
      -    - bottlechest/src
      -    - bottlechest/src/func
      -    - bottlechest/src/template
      -    - bottlechest/src/template/func
      -    - bottlechest/tests
      +    - bottlechest.benchmark
      +    - bottlechest.slow
      +    - bottlechest.src
      +    #- bottlechest.src.func
      +    - bottlechest.src.template
      +    - bottlechest.src.template.func
      +    - bottlechest.tests
      
      -  # commands:
      +  commands:
           # You can put test commands to be run here.  Use this to test that the
           # entry points work.
      -
      +    - python -c "import bottlechest as bn; bn.test()"
      
         # You can also put a file called run_test.py in the recipe that will be run
         # at test time.
      
      -  # requires:
      +  requires:
           # Put any additional test requirements here.  For example
      -    # - nose
      +    - nose
      
       about:
         home: https://github.com/biolab/bottlechest
      ```


### bottleneck
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### bsddb
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Anaconda tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#22-anaconda-tarball-recipe)

   *  **Fix:**

      Copy `meta.yaml.template` as `meta.yaml`.
      ```
      cp <bsddb-recipe>/meta.yaml.template <bsddb-recipe>/meta.yaml
      ```

### bsdiff4
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### btrees
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### bz2file
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### bzip2
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Anaconda tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#22-anaconda-tarball-recipe)

   *  **Fix:**
      ```
      vim <bzip2-recipe>/build.sh
      ```
      ```diff
      @@ -6,5 +6,3 @@ else
           make -f Makefile-libbz2_so
           make install PREFIX=$PREFIX
       fi
      -
      -rm -rf $PREFIX/bin $PREFIX/man
      ```

### cachecontrol
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### cached-property
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  cairo
   *  **Rebuild needed:** Yes
 
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recioes-recipe)

   *  **Fix:**
  
      ```
      vim <cairo-recipe>/meta.yaml
      ```
      ```diff
      @@ -17,18 +17,19 @@ requirements:
           # HACK: The python dep is here to get vc features to work
           - python                  [win]
           - pkg-config              [osx]
      -    - xz                      [unix]
      -    - freetype      2.5.*     [unix]
      -    - fontconfig    2.12.*    [unix]
      -    - pixman        0.34.*
      -    - libpng        1.6.*
      -    - zlib          1.2.*
      +    - xz
      +    - libxml2
      +    - freetype
      +    - fontconfig
      +    - pixman
      +    - libpng
      +    - zlib
         run:
      -    - freetype      2.5.*     [unix]
      -    - fontconfig    2.12.*    [unix]
      -    - libpng        1.6.*
      -    - pixman        0.34.*
      -    - zlib          1.2.*
      +    - freetype
      +    - fontconfig
      +    - libpng
      +    - pixman
      +    - zlib
      
       about:
         home: http://cairographics.org/
      ```


###  casuarius
   *  **Rebuild needed:** Yes
 
   *  **Recipe source:**
      Conda skeleton pypi recipe with fix as follows:

      Disable the installation check of `pypi.py`
      ```
      vim /<source_root>/miniconda3/lib/python3.6/site-packages/conda_build/skeletons/pypi.py
      ```
      ```diff
      @@ -948,8 +948,8 @@ def get_pkginfo(package, filename, pypiurl, md5, python_version, extra_specs, co
               print("working in %s" % tempdir)
               src_dir = get_dir(tempdir)
               # TODO: find args parameters needed by run_setuppy
      -        run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
      -                    setup_options=setup_options)
      +        #run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
      +        #            setup_options=setup_options)
               try:
                   with open(join(tempdir, 'pkginfo.yaml')) as fn:
                       pkg_info = yaml.load(fn)
      ```
      
      Then create and edit the recipe
      ```
      conda skeleton pypi casuarius
      mv casuarius <casuarius-recipe>
      ```

   *  **Fix:**

      ```
      vim <casuarius-recipe>/meta.yaml
      ```
      ```diff
      @@ -29,13 +29,16 @@ source:
       requirements:
         build:
           - python
      +    - cython
      +    - setuptools
      
         run:
           - python
      
      -# test:
      +test:
         # Python imports
      -  # imports:
      +  imports:
      +    - casuarius
      
         # commands:
           # You can put test commands to be run here.  Use this to test that the
      ```
      
      Revert changes in `pypi.py`
      ```
      vim /<source_root>/miniconda3/lib/python3.6/site-packages/conda_build/skeletons/pypi.py
      ```
      ```diff
      @@ -948,8 +948,8 @@ def get_pkginfo(package, filename, pypiurl, md5, python_version, extra_specs, co
               print("working in %s" % tempdir)
               src_dir = get_dir(tempdir)
               # TODO: find args parameters needed by run_setuppy
      -        #run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
      -        #            setup_options=setup_options)
      +        run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
      +                    setup_options=setup_options)
               try:
                   with open(join(tempdir, 'pkginfo.yaml')) as fn:
                       pkg_info = yaml.load(fn)
      ```


### cdecimal
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### certifi
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-forge tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#23-conda-forge-tarball-recipe)

   *  **Fix:**
      
      Remove `certifi` from being installed
      ```
      vim <source-root>/miniconda3/lib/python3.6/site-packages/conda_build/build.py
      ```
      ```
      @@ -676,6 +676,7 @@ def create_env(prefix, specs, config, clear_c
                               if config.disable_pip:
                                   actions['LINK'] = [spec for spec in
                                   actions['LINK'] = [spec for spec in
      +                        actions['LINK'] = [spec for spec in acti
                               display_actions(actions, index)
                               if utils.on_win:
                                   for k, v in os.environ.items():
      ```
      Build the package without testing, i.e., build with a `--no-test` flag
      ```
      conda build <certifi-recipe> --python <x.y> --no-test
      ```
      Revert changes
      ```
      @@ -676,7 +676,6 @@ def create_env(prefix, specs, config, clear_c
                               if config.disable_pip:
                                   actions['LINK'] = [spec for spec in
                                   actions['LINK'] = [spec for spec in
      -                        actions['LINK'] = [spec for spec in acti
                               display_actions(actions, index)
                               if utils.on_win:
                                   for k, v in os.environ.items():
      ```
      Run tests
      ```
      conda build <certifi-recipe> --python <x.y> -t
      ```

###  cffi
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
 
      Install the following dependency

      *  Ubuntu
         ```
         sudo apt install libffi-dev
         ```
      *  RHEL
         ```
         sudo yum install libffi-devel
         ```
      *  SLES
         ```
         sudo zypper install libffi-devel
         ```

### chalmers
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### chameleon
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### chardet
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### cheetah
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### cheroot
   *  **Rebuild needed:** Yes
   *  Python 2.7
      *  **Recipe source:**
         [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

      *  **Fix:**

         ```
         vim <cheroot-recipe>/meta.yaml
         ```

         ```diff
         @@ -31,6 +31,9 @@ requirements:
              - python
              - setuptools
              - six
         +    - certifi
         +    - ca-certificates
         +    - setuptools_scm
         
            run:
              - python
         ```

   *  Python 3.5, 3.6
      *  **Recipe source:**
         [Anaconda tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#22-anaconda-tarball-recipe)

      *  **Fix:**
         ```
         vim <cheroot-recipe>/meta.yaml
         ```
         ```diff
         @@ -16,17 +16,8 @@ build:
              string: py35_0
          requirements:
              build:
         -        - readline 6.2.4.1 py35_0
         -        - python 3.5.3 0
         -        - tk 8.5.19 0
         -        - sqlite 3.9.2 0
         -        - setuptools 36.0.1 py35_0
         -        - pip 9.0.1 py35_0
         -        - six 1.10.0 py35_0
         -        - zlib 1.2.11 1
         -        - system 5.8 2
         -        - xz 5.2.2 1
         -        - openssl 1.0.2l 0
         +        - python
         +        - six
              run:
                  - python
                  - six
         ```


### cherrypy
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### chest
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### chrpath
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      No need

### click
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### click-plugins
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### cligj
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### cloudpickle
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### clyent
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  cmake
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Anaconda tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#22-anaconda-tarball-recipe)

   *  **Fix:**
 
      ```
      vim <cmake-recipe>/SSLTest.cmake
      ```
      ```diff
      @@ -1,6 +1,6 @@
       set(FILE_NAME "LICENSE")
       set(DOWNLOAD_URL "https://raw.githubusercontent.com/conda-forge/cmake-feedstock/master/${FILE_NAME}")
      -set(EXPECTED_SHA256 "f8c925402b90f74566f71e64eea7bb9d83daac69cde71408ffd6c043be6a4991")
      +set(EXPECTED_SHA256 "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855")
      
       file(DOWNLOAD ${DOWNLOAD_URL} ${CMAKE_CURRENT_BINARY_DIR}/${FILE_NAME}
        SHOW_PROGRESS
      ```


### colander
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### colorama
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### colorcet
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  conda
   *  **Rebuild needed:** No

### conda-build
   *  **Rebuild needed:** No

### conda-build-all
   *  **Rebuild needed:** No

###  conda-env
   *  **Rebuild needed:** No

### conda-verify
   *  **Rebuild needed:** No

### configargparse
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### configobj
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### configparser
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### constantly
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### constructor
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### contextlib2
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### cookies
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### cornice
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### coverage
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  cryptography
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
 
      ```
      vim <cryptography-recipe>/meta.yaml
      ```
      ```diff
      @@ -72,7 +72,7 @@ test:
         # at test time.
      
         requires:
      -    - cryptography_vectors ==1.9
      +    - cryptography-vectors ==1.9
           - hypothesis >=1.11.4
           - iso8601
           - pretend
      ```


### cssselect
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### csvkit
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  cubes
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
 
      ```
      vim <cubes-recipe>/meta.yaml
      ```
      ```diff
      @@ -37,6 +37,8 @@ requirements:
      
         run:
           - python
      +    - setuptools
      +    - flask
           - python-dateutil
           - jsonschema
           - expressions >=0.2.3
      @@ -47,7 +49,7 @@ test:
           - cubes
           - cubes.server
           - cubes.slicer
      -    - cubes.sql
      +    #- cubes.sql
           - cubes.tutorial
      
         commands:
      ```


###  curl
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Anaconda tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#22-anaconda-tarball-recipe)

   *  **Fix:**
      *  Ubuntu, RHEL

         No need

      *  SLES
         ```
         vim <curl-recipe>/build.sh
         ```
         ```
         @@ -14,7 +14,7 @@ fi
              --disable-ldap \
              --prefix=${PREFIX} \
              --with-ca-bundle=${PREFIX}/ssl/cacert
         -    --with-ssl=${PREFIX} \
         +    --with-ssl=${PREFIX}/bin/openssl \
              --with-zlib=${PREFIX} \
              --with-gssapi=${PREFIX} \
              --with-libssh2=${PREFIX}
         ```

### cvxcanon
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  cvxopt
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
 
      ```
      vim <cvxopt-recipe>/build.sh
      ```
      ```diff
      @@ -1,5 +1,9 @@
       #!/bin/bash
      
      +wget http://faculty.cse.tamu.edu/davis/SuiteSparse/SuiteSparse-4.5.3.tar.gz
      +tar -xf SuiteSparse-4.5.3.tar.gz
      +export CVXOPT_SUITESPARSE_SRC_DIR=$(pwd)/SuiteSparse
      +
       $PYTHON setup.py install
      
       # Add more build steps here, if they are necessary.
      ```
   
      Please see https://github.com/cvxopt/cvxopt/issues/78 for more information


### cycler
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  cymem
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
   
      ```
      vim <cymem-recipe>/meta.yaml
      ```
      ```diff
      @@ -38,7 +38,6 @@ test:
         # Python imports
         imports:
           - cymem
      -    - cymem.tests
      
         # commands:
           # You can put test commands to be run here.  Use this to test that the
      ```

### cython
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### cytoolz
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  dask
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
   
      ```
      vim <dask-recipe>/meta.yaml
      ```
      ```diff
      @@ -33,6 +33,10 @@ requirements:
      
         run:
           - python
      +    - pandas
      +    - toolz
      +    - numpy
      +    - cloudpickle
      
       test:
         # Python imports
      ```

###  datashader
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Anaconda tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#22-anaconda-tarball-recipe)

   *  **Fix:**
      ```
      vim <datashader-recipe>/meta.yaml
      ```
      ```diff
      @@ -8,11 +8,19 @@ package:
           version: 0.4.0
       source:
           git_rev: 0.4.0
      -    git_url: /home/ilan/anaconda/packages/datashader/https:/github.com/bokeh/datashader.git
      -build:
      -    string: py36_0
      +    git_url: https://github.com/bokeh/datashader.git
       requirements:
      -    build: []
      +    build:
      +        - python
      +        - dask >=0.7.6
      +        - datashape >=0.5.1
      +        - numba >=0.24.0
      +        - numpy >=1.7
      +        - odo >=0.4.1
      +        - pandas >=0.15.0
      +        - pillow
      +        - toolz
      +        - xarray
           run:
               - python
               - dask >=0.7.6
      @@ -29,6 +37,7 @@ test:
               - datashader
           requires:
               - pytest
      +        - rasterio
       about:
           home: https://github.com/bokeh/datashader
           license: New BSD"
      ```


### datashape
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### datrie
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Anaconda tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#22-anaconda-tarball-recipe)

   *  **Fix:**
      No need

### db
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Anaconda tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#22-anaconda-tarball-recipe)

   *  **Fix:**

      Copy `meta.yaml.template` as `meta.yaml`.
      ```
      cp <db-recipe>/meta.yaml.template <db-recipe>/meta.yaml
      ```

###  dbf
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
 
      ```
      vim <dbf-recipe>/meta.yaml
      ```
      ```diff
      @@ -34,6 +34,7 @@ requirements:
      
         run:
           - python
      +    - enum34
           - aenum
      
       test:
      ```

### dbus
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Anaconda tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#22-anaconda-tarball-recipe)

   *  **Fix:**
      No need

### dbus-glib
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      Create new recipe from scratch as follows
      ```
      vim <dbus-glib-recipe>/meta.yaml
      ```
      ```YAML
      package:
        name: dbus-glib
        version: 0.108

      source:
        url: https://dbus.freedesktop.org/releases/dbus-glib/dbus-glib-0.108.tar.gz

      requirements:
        build:
          - dbus
          - glib
      ```
      ```
      vim <dbus-glib-recipe>/build.sh
      ```
      ```sh
      ./configure --prefix=$PREFIX  \
                  --sysconfdir=/etc \
                  --disable-static &&
      make
      make install
      ```

   *  **Fix:**
      No need

### dbus-python
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      Create new recipe from scratch as follows
      ```
      vim <dbus-glib-recipe>/meta.yaml
      ```
      ```YAML
      package:
        name: dbus-python
        version: "1.2.0"
      
      source:
        url: https://dbus.freedesktop.org/releases/dbus-python/dbus-python-1.2.0.tar.gz
      
      requirements:
        build:
          - python
          - pkgconfig
          - setuptools
          - dbus
          - glib
          - dbus-glib
      
        run:
          - python
      
      test:
        # Python imports
        imports:
          - dbus
      
      about:
        home: http://www.freedesktop.org/wiki/Software/DBusBindings/#python
        license: MIT License
        summary: 'Python bindings for libdbus'
        license_family: MIT
      ```
      ```
      vim <dbus-glib-recipe>/build.sh
      ```
      ```sh
      ./configure --prefix=$PREFIX
      make
      make install
      ```

   *  **Fix:**
      No need

### decorator
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### dill
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### distributed
   *  **Rebuild needed:** Yes

   *  Python 2.7
      *  **Recipe source:**
         [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

      *  **Fix:**
         ```
         vim <distributed-recipe>/meta.yaml
         ```
         ```diff
         @@ -35,6 +35,7 @@ requirements:
            build:
              - python
              - setuptools
         +    - futures
              - tornado >=4.4
              - toolz >=0.7.4
              - msgpack-python
         @@ -50,6 +51,7 @@ requirements:
            run:
              - python
              - setuptools
         +    - futures
              - tornado >=4.4
              - toolz >=0.7.4
              - msgpack-python
         ```

   *  Python 3.5, 3.6
      *  **Recipe source:**
         [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

      *  **Fix:**
         No need

###  django
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe) using the name "Django" with the uppercase "D".

   *  **Fix:**
 
      ```
      conda skeleton pypi Django
      vim django/meta.yaml
      ```
      ```diff
      @@ -80,7 +80,7 @@ test:
           - django.conf.locale.hr
           - django.conf.locale.hu
           - django.conf.locale.id
      -    - django.conf.locale.is
      +#    - django.conf.locale.is
           - django.conf.locale.it
           - django.conf.locale.ja
           - django.conf.locale.ka
      @@ -135,39 +135,39 @@ test:
           - django.contrib.flatpages.migrations
           - django.contrib.flatpages.templatetags
           - django.contrib.gis
      -    - django.contrib.gis.admin
      -    - django.contrib.gis.db
      -    - django.contrib.gis.db.backends
      -    - django.contrib.gis.db.backends.base
      -    - django.contrib.gis.db.backends.mysql
      -    - django.contrib.gis.db.backends.oracle
      -    - django.contrib.gis.db.backends.postgis
      -    - django.contrib.gis.db.backends.spatialite
      -    - django.contrib.gis.db.models
      -    - django.contrib.gis.db.models.sql
      -    - django.contrib.gis.forms
      -    - django.contrib.gis.gdal
      -    - django.contrib.gis.gdal.prototypes
      -    - django.contrib.gis.gdal.raster
      -    - django.contrib.gis.geoip
      -    - django.contrib.gis.geoip2
      -    - django.contrib.gis.geometry
      -    - django.contrib.gis.geometry.backend
      -    - django.contrib.gis.geos
      -    - django.contrib.gis.geos.prototypes
      -    - django.contrib.gis.management
      -    - django.contrib.gis.management.commands
      -    - django.contrib.gis.serializers
      -    - django.contrib.gis.sitemaps
      -    - django.contrib.gis.utils
      +#    - django.contrib.gis.admin
      +#    - django.contrib.gis.db
      +#    - django.contrib.gis.db.backends
      +#    - django.contrib.gis.db.backends.base
      +#    - django.contrib.gis.db.backends.mysql
      +#    - django.contrib.gis.db.backends.oracle
      +#    - django.contrib.gis.db.backends.postgis
      +#    - django.contrib.gis.db.backends.spatialite
      +#    - django.contrib.gis.db.models
      +#    - django.contrib.gis.db.models.sql
      +#    - django.contrib.gis.forms
      +#    - django.contrib.gis.gdal
      +#    - django.contrib.gis.gdal.prototypes
      +#    - django.contrib.gis.gdal.raster
      +#    - django.contrib.gis.geoip
      +#    - django.contrib.gis.geoip2
      +#    - django.contrib.gis.geometry
      +#    - django.contrib.gis.geometry.backend
      +#    - django.contrib.gis.geos
      +#    - django.contrib.gis.geos.prototypes
      +#    - django.contrib.gis.management
      +#    - django.contrib.gis.management.commands
      +#    - django.contrib.gis.serializers
      +#    - django.contrib.gis.sitemaps
      +#    - django.contrib.gis.utils
           - django.contrib.humanize
           - django.contrib.humanize.templatetags
           - django.contrib.messages
           - django.contrib.messages.storage
           - django.contrib.postgres
      -    - django.contrib.postgres.aggregates
      -    - django.contrib.postgres.fields
      -    - django.contrib.postgres.forms
      +#    - django.contrib.postgres.aggregates
      +#    - django.contrib.postgres.fields
      +#    - django.contrib.postgres.forms
           - django.contrib.redirects
           - django.contrib.redirects.migrations
           - django.contrib.sessions
      ```


### dnspython
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### docopt
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### docutils
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### ecdsa
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### ecos
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  entrypoints
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Anaconda tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#22-anaconda-tarball-recipe)

   *  **Fix:**

      ```
      vim entrypoints_recipe/meta.yaml
      ```
      ```diff
      @@ -8,23 +8,15 @@ package:
           version: 0.2.3
       source:
           git_rev: 0.2.3
      -    git_url: /home/ilan/anaconda/packages/entrypoints/https:/github.com/takluyver/entrypoints.git
      +    git_url: https://github.com/takluyver/entrypoints.git
       build:
      -    noarch: ''
      -    noarch_python: false
           number: '0'
      -    string: py36_0
       requirements:
           build:
      -        - zlib 1.2.8 3
      -        - sqlite 3.13.0 0
      -        - python 3.6.1 2
      -        - xz 5.2.2 1
      -        - openssl 1.0.2l 0
      -        - tk 8.5.18 0
      -        - readline 6.2 2
      +        - python
           run:
               - python
      +        - configparser
       test:
           imports:
               - entrypoints
      ```


### enum34
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### envisage
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### ephem
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  essbasepy
   *  **Rebuild needed:** No

### et_xmlfile
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### execnet
   *  **Rebuild needed:** Yes

   *  Python 2.7
      *  **Recipe source:**
         [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

      *  **Fix:**
         ```
         vim <execnet-recipe>/meta.yaml
         ```
         ```diff
         @@ -31,6 +31,7 @@ requirements:
              - python
              - setuptools
              - apipkg >=1.4
         +    - setuptools_scm
         
            run:
              - python
         ```

   *  Python 3.5, 3.6
      *  **Recipe source:**
         [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

      *  **Fix:**
         No need

### expat
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      No need

### expressions
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### fabric
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**

      ```
      vim <fabric-recipe>/meta.yaml
      ```

      ```diff
      @@ -53,7 +53,6 @@ test:
         # at test time.
      
         requires:
      -    - fudge <1.0
           - jinja2 <3.0
           - nose <2.0
           # Put any additional test requirements here.  For example
      ```

### fastcache
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### feedparser
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### filelock
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  fiona
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:** 

      ```
      vim <fiona-recipe>/meta.yaml
      ```
      ```diff
      @@ -30,6 +30,7 @@ build:
       requirements:
         build:
           - python
      +    - libgdal
           - setuptools
           - cligj
           - click-plugins
      @@ -38,6 +39,7 @@ requirements:

         run:
           - python
      +    - libgdal
           - setuptools
           - cligj
           - click-plugins
      ```

### flake8
   *  **Rebuild needed:** Yes
   *  Python 2.7
      *  **Recipe source:**
         [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

      *  **Fix:**
         No need

   *  Python 3.5, 3.6
      *  **Recipe source:**
         [Conda-forge tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#23-conda-forge-tarball-recipe)

      *  **Fix:**
         No need

### flask
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      No need

### flask-cors
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### flask-login
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### flask-wtf
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### fontconfig
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      ```
      vim <fontconfig-recipes>/meta.yaml
      ```
      ```diff
      @@ -11,16 +11,16 @@ source:

       requirements:
         build:
      -    - freetype 2.5.*
      -    - libxml2 2.9.*
      -    - libpng 1.6.*
      -    - libiconv 1.14.*
      +    - freetype
      +    - libxml2
      +    - libpng
      +    - libiconv
           - pkg-config
         run:
      -    - freetype 2.5.*
      -    - libxml2 2.9.*
      -    - libpng 1.6.*
      -    - libiconv 1.14.*
      +    - freetype
      +    - libxml2
      +    - libpng
      +    - libiconv

       test:
         commands:
      ```

###  freeglut
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-forge tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#23-conda-forge-tarball-recipe)

   *  **Fix:**

      Install the requirement.
      *  Ubuntu
         ```
         sudo apt install freeglut3-dev
         cd /usr/include/X11/extensions && sudo ln -s XI.h XInput.h
         ```
      *  RHEL
         ```
         sudo yum install freeglut-devel
         cd /usr/include/X11/extensions && sudo ln -s XI.h XInput.h
         ```
      *  SLES
         ```
         sudo zypper install freeglut-devel
         cd /usr/include/X11/extensions && sudo ln -s XI.h XInput.h
         ```

### freetype
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      No need

###  freeimage
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**

      ```
      vim <freeimage-recipe>/meta.yaml
      ```
      ```diff
      @@ -8,7 +8,7 @@ package:
      
       source:
           fn: FreeImage3170.zip
      -    url: http://optimate.dl.sourceforge.net/project/freeimage/Source%20Distribution/{{ version }}/FreeImage{{ version.replace(".", "") }}.zip
      +    url: https://sourceforge.net/projects/freeimage/files/latest/Freeiamge3170.zip
           md5: 459e15f0ec75d6efa3c7bd63277ead86
      
           patches:
      ```
      ```
      vim <freeimage-recipe>/build.diff
      ```
      ```diff
      @@ -5,6 +5,9 @@ export LDFLAGS="-L${PREFIX}/lib"
      
       cd ${SRC_DIR} || exit 1;
      
      +sed -i 's/R\"/R \"/g' Source/LibWebP/./src/dsp/dsp.upsampling_mips_dsp_r2.c
      +sed -i 's/R\"/R \"/g' Source/LibWebP/./src/dsp/dsp.yuv_mips_dsp_r2.c
      +
       LANG="C" sed -i.bak 's:-o root -g root::' Makefile* || exit 1;
      
       make || exit 1;
      ```


###  ftfy
   *  **Rebuild needed:** Yes
   *  Python 2.7
      *  **Recipe source:**
         [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)
   
      *  **Fix:**
         ftfy after 4.4 is no longer written for Python 2.
         
         It is much easier to provide consistent handling of Unicode when developing
         only for Python 3. ftfy is exactly the kind of library that Python 3 is
         designed for, and now there is enough Python 3 usage that we can take advantage
         of it and write better, simpler code.
         
         The older version of ftfy, version 4.4, is still available and can run on
         Python 2. Try getting the recipe by the command
         ```
         conda skeleton pypi ftfy=4.4.3
         ```

   *  Python 3.5, 3.6
      *  **Recipe source:**
         [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)
   
      *  **Fix:**
         No need

###  fuel
   *  **Rebuild needed:** Yes

*  Python 2.7
      *  **Recipe source:**
         [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)
   
      *  **Fix:**
 
         ```
         vim <fuel-recipe>/build.sh
         ```
         ```diff
         @@ -35,7 +35,7 @@ requirements:
              - setuptools
              - numpy
              - six
         -    - picklable_itertools
         +    - picklable-itertools
              - pyyaml
              - h5py
              - tables
         @@ -49,7 +49,7 @@ requirements:
              - python
              - numpy
              - six
         -    - picklable_itertools
         +    - picklable-itertools
              - pyyaml
              - h5py
              - tables
         @@ -62,7 +62,7 @@ requirements:
          test:
            # Python imports
            imports:
         -    - doctests
         +    #- doctests
              - fuel
              - fuel.bin
              - fuel.converters
         ```

*  Python 3.5, 3.6

      *  **Recipe source:**
         [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)
   
      *  **Fix:**
         ```
         vim <fuel-recipe>/build.sh
         ```
         ```diff
         @@ -35,7 +35,7 @@ requirements:
              - setuptools
              - numpy
              - six
         -    - picklable_itertools
         +    - picklable-itertools
              - pyyaml
              - h5py
              - tables
         @@ -49,7 +49,7 @@ requirements:
              - python
              - numpy
              - six
         -    - picklable_itertools
         +    - picklable-itertools
              - pyyaml
              - h5py
              - tables
         @@ -62,7 +62,7 @@ requirements:
          test:
            # Python imports
            imports:
         -    - doctests
         +    #- doctests
              - fuel
              - fuel.bin
              - fuel.converters
         ```
      
         ```
         vim <fuel-recipe>/meta.yaml
         ```
         ```diff
         @@ -1,5 +1,6 @@
          #!/bin/bash
         
         +echo > README.rst
          $PYTHON setup.py install
         
          # Add more build steps here, if they are necessary.
         ```
   

### funcsigs
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  functools32
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)
   
   *  **Fix:**
 
      ```
      vim <functools32-recipe>/build.sh
      ```
      ```diff
      @@ -1,6 +1,6 @@
       package:
         name: functools32
      -  version: "3.2.3-2"
      +  version: "3.2.3_2"
      
       source:
         fn: functools32-3.2.3-2.tar.gz
      ```


### future
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### futures
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  gdal
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      No need

### gdata
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### gdbm
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      No need

### gensim
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### genson
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### geos
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      No need

###  geotiff
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      Create new recipe from scratch as follows

      ```
      vim meta.yaml
      ```
      ```YAML
      package:
        name: geotiff
        version: 1.4.2
      
      source:
        url: http://download.osgeo.org/geotiff/libgeotiff/libgeotiff-1.4.2.tar.gz
      ```
      ```
      vim build.sh
      ```
      ```sh
      ./configure --prefix=$PREFIX
      make
      make install
      ```

   *  **Fix:**
      No need

### get_terminal_size
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Anaconda tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#22-anaconda-tarball-recipe)

   *  **Fix:**
      No need

### gettext
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-forge tarball recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#23-conda-forge-tarball-recipe)

   *  **Fix:**
      No need


### gevent
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### gevent-websocket
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  git
   *  **Rebuild needed:** Yes

   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**

      Rewrite `build.sh`
      ```
      echo > <git-recipe>/build.sh
      vim <git-recipe>/build.sh
      ```
      ```sh
      make configure
      ./configure --prefix=$PREFIX
      make all
      make install
      ```


### gitdb2
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### gitpython
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      ```
      vim <gitpython-recipe>/meta.yaml
      ```
      ```diff
      @@ -34,6 +34,7 @@ requirements:
      
         run:
           - python
      +    - six
           - gitdb2 >=2.0.0
      
       test:
      @@ -57,9 +57,10 @@ test:
         # You can also put a file called run_test.py in the recipe that will be run
         # at test time.
      
      -  # requires:
      +  requires:
           # Put any additional test requirements here.  For example
      -    # - nose
      +    - nose
      +    - mock
      
       about:
         home: https://github.com/gitpython-developers/GitPython
      ```

### glib
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      ```
      vim <glib-recipe>/meta.yaml
      ```
      ```diff
      @@ -22,7 +22,7 @@ requirements:
           - pkg-config
           - python
           - libffi >=3.2.1
      -    - gettext         [osx]
      +    - gettext
           - xz
           - zlib
           - pcre >=8.39 1
      ```

### googlecl
   *  **Rebuild needed:** Yes
   *  Python 2.7
      *  **Recipe source:**
         [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

      *  **Fix:**
         No need
   *  Python 3.5, 3.6
      *  **Recipe source:**
         [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe) and use 2.7 as Python verison

      *  **Fix:**
         ```
         vim <googlecl-recipe>/build.sh
         ```
         ```diff
         @@ -1,5 +1,7 @@
          #!/bin/bash
         
         +2to3 -n -w setup.py src
         +
          $PYTHON setup.py install
         
          # Add more build steps here, if they are necessary.
         ```

### grako
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

###  graphite-web
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      Conda skeleton pypi recipe with fix as follows:

      Disable the installation check of `pypi.py`
      ```
      vim /<source_root>/miniconda3/lib/python3.6/site-packages/conda_build/skeletons/pypi.py
      ```
      ```diff
      @@ -948,8 +948,8 @@ def get_pkginfo(package, filename, pypiurl, md5, python_version, extra_specs, co
               print("working in %s" % tempdir)
               src_dir = get_dir(tempdir)
               # TODO: find args parameters needed by run_setuppy
      -        run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
      -                    setup_options=setup_options)
      +        #run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
      +        #            setup_options=setup_options)
               try:
                   with open(join(tempdir, 'pkginfo.yaml')) as fn:
                       pkg_info = yaml.load(fn)
      ```
      
      Then create and edit the recipe
      ```
      conda skeleton pypi graphite-web
      mv graphite-web <graphite-web-recipe>
      ```

   *  **Fix:**

      ```
      vim <graphite-web-recipe>/build.sh
      ```
      ```diff
      @@ -1,6 +1,6 @@
       #!/bin/bash
      
      -$PYTHON setup.py install
      +$PYTHON setup.py install --install-scripts=$PREFIX/bin --install-lib=$PREFIX/lib/python2.7/site-packages --prefix=$PREFIX
      
       # Add more build steps here, if they are necessary.
      ```
      ```
      vim graphite-web/meta.yaml
      ```
      ```diff
      @@ -29,13 +29,16 @@ source:
       requirements:
         build:
           - python
      +    - configparser
      
         run:
           - python
      
      -# test:
      +test:
         # Python imports
      -  # imports:
      +  imports:
      +    - graphite
      +    - graphite.render
      
         # commands:
           # You can put test commands to be run here.  Use this to test that the"
      ```
      Revert changes in `pypi.py`
      ```diff
      @@ -948,8 +948,8 @@ def get_pkginfo(package, filename, pypiurl, md5, python_version, extra_specs, co
               print("working in %s" % tempdir)
               src_dir = get_dir(tempdir)
               # TODO: find args parameters needed by run_setuppy
      -        #run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
      -        #            setup_options=setup_options)
      +        run_setuppy(src_dir, tempdir, python_version, extra_specs=extra_specs, config=config,
      +                    setup_options=setup_options)
               try:
                   with open(join(tempdir, 'pkginfo.yaml')) as fn:
                       pkg_info = yaml.load(fn)
      ```

### graphviz
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      No need

### greenlet
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### grin
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      No need

### gst-plugins-base
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      *  Ubuntu

         No need

      *  RHEL, SLES

         ```
         vim <gst-plugins-base-recipe>/build.sh
         ```
         ```diff
         @@ -1,15 +1,7 @@
          #!/bin/bash
         
         -# gstreamer expects libffi to be in lib64 for some reason.
         -mkdir $PREFIX/lib64
         -cp -r $PREFIX/lib/libffi* $PREFIX/lib64
         -
          # The datarootdir option places the docs into a temp folder that
          # be included in the package (it is about 12MB).
          ./configure --disable-examples --prefix="$PREFIX" --datarootdir=
          make
          make install
         -
         -# Remove the created lib64 directory
         -rm -rf $PREFIX/lib64
         -
         ```

### gstreamer
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda-recipes recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#24-conda-recipes-recipe)

   *  **Fix:**
      *  Ubuntu

         No need

      *  RHEL, SLES
         ```
         vim <gstreamer-recipe>/build.sh
         ```
         ```diff
         @@ -1,15 +1,7 @@
          #!/bin/bash
         
         -# gstreamer expects libffi to be in lib64 for some reason.
         -mkdir $PREFIX/lib64
         -cp -r $PREFIX/lib/libffi* $PREFIX/lib64
         -
          # The datarootdir option places the docs into a temp folder that
          # be included in the package (it is about 12MB).
          ./configure --disable-examples --prefix="$PREFIX" --datarootdir=
          make
          make install
         -
         -# Remove the created lib64 directory
         -rm -rf $PREFIX/lib64
         -
         ```

### gunicorn
   *  **Rebuild needed:** Yes
   *  **Recipe source:**
      [Conda skeleton pypi recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Anaconda:-General-Procedure-to-Build-and-Install-a-Package#21-conda-skeleton-pypi-recipe)

   *  **Fix:**
      ```
      vim <gunicorn-recipe>/meta.yaml
      ```

      ```diff
      @@ -35,6 +35,7 @@ requirements:
      
         run:
           - python
      +    - pastedeploy
           - setuptools
      
       test:
      @@ -58,7 +59,7 @@ test:
      
         requires:
           - pytest ==3.0.5
      -    - pytest-cov ==2.4.0
      +    # - pytest-cov ==2.4.0
           # Put any additional test requirements here.  For example
           # - nose
      ```