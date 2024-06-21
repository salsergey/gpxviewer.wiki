## Binaries

The easiest way to start using GPX Viewer is to install the binary for your system.

  * Packages for several **Linux** distributions are available at openSUSE Build Service. Those who prefer stability can use [stable](https://software.opensuse.org/download.html?project=home%3Asergeyopensuse%3Agpxviewer&package=gpxviewer-stable) version, and others can try the [latest development](https://software.opensuse.org/download.html?project=home%3Asergeyopensuse%3Agpxviewer&package=gpxviewer-hg) build.
  * **Windows** installers are available in the [downloads](https://github.com/salsergey/gpxviewer/releases) section. These installers should work for Windows Vista and more recent versions. Python3 and other dependences necessary to run GPX Viewer are included in the installers. However, you may need to install the [Windows update](https://support.microsoft.com/en-us/kb/2999226) if you don't already have it.

## Building from sources

First of all make sure you have all the dependencies installed:

  * Python3
  * PyQt6
  * QCustomPlot_PyQt6 for Python
  * python-build and python-installer modules

You can use your Linux package manager or prefer manual installation (more details about QCustomPlot_PyQt6 are [here](https://github.com/salsergey/QCustomPlot-PyQt)). The latter way is the only available for Windows users. In this case you should download Python3 from the [official website](https://www.python.org) and use _pip_ to install other packages from Python Package Index:

`sudo pip install PyQt6 QCustomPlot_PyQt6 build installer`

Get GPX Viewer sources from [downloads](https://github.com/salsergey/gpxviewer/releases) or checkout the latest development revision. Then run

`python -m build --wheel`

`sudo python -m installer dist/*.whl`

from the sources directory to install GPX Viewer. On Linux the binary **gpxv** will be installed to the default path and _GPX Viewer_ shortcut should also appear in the application launcher menu. On Windows the executable **gpxv.exe** will be in the _Scripts_ folder of your Python installation.