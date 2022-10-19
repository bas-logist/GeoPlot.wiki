# GeoPlot 

Welcome to the wiki pages for GeoPlot an interactive and static plotting toolkit that is leveraged by several projects across the British Antarctic Survey Artificial Intelligence Lab (BAS AI) used in combinations with additional software packages being developed. Throughout these wiki pages we will provide the information required to run example test cases for plotting across different projects.


## Installation
The software package can be installed by via either `pip` or from the GitHub source files. As this package requires GDAL binary files the installation. 

### MacOS/Linux
pip:
```
pip install bas-geoplot
```
Github:
```
python setup.py install
```

### Windows
pip:
```
pip install pipwin
pipwin install gdal
pipwin install Fiona
pip install cartopy
pip install bas-geoplot
```

Github:
```
pip install pipwin
pipwin install gdal
pipwin install Fiona
pip install cartopy
python setup.py install
```