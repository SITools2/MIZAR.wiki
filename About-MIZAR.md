## 1 - Introduction
Most of scientific archives in astronomy provide an access to their data from a web interface. The way to search for users is usually a query form. The response is then a tabular format. MIZAR (Module for Interactive visualiZation from Astronomical Repositories) provides an alternative access to data based on a spatial distribution.<br/>
The benefits of this representation are many. First there is the abability to superimpose all observations coming from various scientific archives on a single map. Then, for each layer is possible to tune the layer transparency to check that data on other layers coincide. Finally, it is easier using this representation to give inputs on services based on a selection on the map.<br/>
MIZAR is also a JavaScript API that makes able its control by developers from a simple web page. However, in this distribution, we bring out the client for end users.

## 2 - Main features
### Layers
* GeoJSON
* OpenSearch
* HiPS
* Simple Image Access Protocol
* Cone Search Protocol
* Multi Order Coverage
* Drag n drop with GeoJson and FITS file

### Services
* Image Histogram
* FITS rendering
* FITS cutout
* Healpix cutout
* Opacity
* MOC intersection

### Data exchange
* SAMP for data exchange between softwares
* Viewport exchange between users thanks to a URL
* Export as VOTable

### Navigation 
- Name resolver (solar bodies, deep objects) 
- Reverse name resolver (right click during one second) 
- Viewport visualisation on a map in Mollweide projection 
- Grid coordinate (galactic, equatorial) 
- Compass

## 3 - Architecture  
