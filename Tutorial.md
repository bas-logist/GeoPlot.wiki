# Tutorial

Throughout throught this wiki page we will give an outline to using GeoPlot for both the interactive and static usecases.

There are two types of plotting functions included in the software package: `Static` and `Interactive`. Outlined below are examples how each of these sections of this software package can be used, with further documentation given in the doc strings of the classes. For both classes the plotting is run by applying consecutive layers to plot by consecutive function calls. For each of the software packages being generated within the BAS AI Lab many of the datasets have a list of plotting standard, be it colour for a plotted mesh or size of a marker, so we leverage a set of standard as defined within the configuration files for each plotting type, given in the `./geoplot/config` folder.

## Interactive Plots
The interactive plotting functions leverage the python `folium` package to generate interactive `html` files that can be generated locally and run using a web browser. 
``` python
from bas_geoplot.interactive import iMap
mp = iMap(title='Example Plot')
mp.Maps(mesh,'SIC',predefined='SIC')
mp.Points(itinary,'Waypoints')
mp.MeshInfo(mesh,'Mesh Info',show=False)
mp.show()
```
In this example the `mp = iMap(title='Example Plot')` generates the initial basemap for a region of interest, with subseqent lines of code adding layers on-to this basemap. `predefined` is used to load predefined in the configuration file.


## Static Plot
The static plotting functions leverage the python `cartopy` package to generate static files. For simplicity we follow simialar structure to the interactive plots, with an example coding section given by
``` python
from bas_geoplot.static import sMap
mp = sMap(title='Example Plot')
mp.Maps(mesh,predefined='SIC')
mp.Points(itinary)
mp.savefig('Figure.pdf')
```