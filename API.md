## Overview
MizarAPI is a sky visualization tool running in a browser and able to both embed Mizar in a web page and to handle it through its JavaScript API.

## Embedding in a web page

` <!-- you can skip the following line if your page already integrates the jQuery library --> `<br/>
` <script type="text/javascript" src="http://voparis-sitools.obspm.fr/sitools/app/api/v1/jquery-1.9.1.min.js" charset="utf-8"></script> ` <br/><br/>
` <!-- insert this snippet where you want MizarAPI viewer to appear and after the loading of jQuery -->` <br/>
` <div id="mizarApi-div" style="width:400px;height:400px;"></div>` <br/>
` <script type="text/javascript" src="http://voparis-sitools.obspm.fr/app/api/v1/mizarApi.min.js" charset="utf-8"></script>` <br/>
` <script type="text/javascript">` <br/>
 &nbsp;&nbsp;   ` var navigation = {}; `<br/>
 &nbsp;&nbsp;   ` var mizar = new MizarApi('#mizarApi-div', navigation);` <br/>
` </script> `<br/>

## JavaScript API
This JavaScript will let you to create your own instance of Mizar bound to a given div element of your web page. This API provides methods to interact in your web page with the navigation, data and services of MIZAR. A description of this API is available as below.


### Create a Mizar instance
Insert the embedding code in your web page. After calling the ` var navigation = {}; var mizar = new MizarApi('#mizarApi-div', navigation);`, <br/>the variable mizar is the reference to Mizar instance.<br/>
<br/>
The different options for navigation object are the following :
<table border="0">
<tr>
<th>Key</th><th>Description</th><th>Expected value</th><th>Default value</th>
</tr>
<tr>
<td>initTarget</td><td>The initial position when Mizar starts</td><td>An array with the coordinates in degree in ICRS in the defined coordinate system</td><td>[0,0]</td>
</tr>
<tr>
<td>initCoordinateSystem</td><td>The coordinate system of initTarget</td><td>Either EQ or GAL</td><td>EQ</td>
</tr>
<tr>
<td>initMinFov</td><td>The minimum field of view that Mizar can reach</td><td>A numerical value > 0</td><td>0.001</td>
</tr>
<tr>
<td>initFov</td><td>the field of view in degree of the viewport when Mizar starts</td><td>0 &lt; A numerical value &lt; 180</td><td>20</td>
</tr>
<tr>
<td>initZoomFactor</td><td>The zoom factor that is applied when the user zooms in/out</td><td>A numerical value >= 0</td><td>0</td>
</tr>
<tr>
<td>inertia</td><td>Use the inertia effect of the globe</td><td>Either True or False</td><td>False</td>
</tr>
</table>

### Set the GUI elements
When embedding Mizar in the web page, it is possible to set visible or not some GUI elements. In the following table, you will find the different method to call so that you can control wich element you want to make enable/disable.

<table border="0">
<tr>
<th>GUI element</th><th>Description</th><th>Method</th><th>Default value</th>
</tr>
<tr>
<td>Compass</td><td>The compass to show the orientation in the sky</td><td>setCompassGui(boolean)</td><td>false</td>
</tr>
<tr>
<td>Name resolver</td><td>The search position element</td><td>setNameResolverGui(boolean)</td><td>false</td>
</tr>
<tr>
<td>2D map</td><td>The 2D map to know the position in the sky</td><td>set2dMapGui(boolean)</td><td>false</td>
</tr>
<tr>
<td>ShortenerUrl</td><td>The link to share an intance with another user</td><td>setShortenerUrlGui(boolean)</td><td>false</td>
</tr>
<tr>
<td>Samp</td><td>The Samp protocol to allow communication between VO tools</td><td>setSampGui(boolean)</td><td>false</td>
</tr>
<tr>
<td>Category</td><td>The Category menu</td><td>setCategoryGui(boolean)</td><td>false</td>
</tr>
<tr>
<td>Angle distance</td><td>The angle distance GUI to measure an angle distance</td><td>setAngleDistanceGui(boolean)</td><td>false</td>
</tr>
<tr>
<td>ReverseNameResolver</td><td>The reverse name resolver GUI</td><td>setReverseNameResolverGui(boolean)</td><td>false</td>
</tr>
</table>

### Point to a given location
To point a given location with Mizar, use the following method `moveTo(position)` where position can be expressed as:
* coordinates in hms/dms in the reference frame : `mizar.moveTo("0:42:14.33 41:16:7.5")`
* coordinates in degree in the reference frame : `mizar.moveTo("11.11 41.3")`
* object name : `mizar.moveTo("m31")`

### Get the current fov
`mizar.getCurrentFov();`

### Move to a FOV level
To set the FOV level with Mizar, use the following method `moveFovTo(fovNumber)` where fovNumber can be expressed in the following range : 0 < number < 180

### Set a predefined background survey
To set a background survey with Mizar, use the following method `setBackgroundSurvey(name)` where name can be : 
* WISE RGB 
* SpitzerI1I2I4color  
* IRIS
* 2MASS
* RASS
* NVSS
* DSS
* SDSS
* PlanckCMB
* Planck-HFI-857
* Planck-HFI-545
* Planck-HFI-353
* Planck-HFI-217
* Planck-HFI-143
* Planck-HFI-100
* W DR4-94GHz-3.2mm
* V DR4-61GHz-4.9mm
* Q DR4-41GHz-7.3mm
* Ka DR4-33GHz-9.1mm
* K DR4-23Ghz-13mm 

### Set a custom background survey
To set a custom background survey, use the following command `setCustomBackgroundSurvey(ID, URL, coordinateSystem, options)` where the ID is the unique identifier of a layer, URL is the URL of the HIPS (Healpix images) and coordinateSystem is either EQ (Equatorial J2000) or GAL (Galactic). The options are described as below : 
<table>
<tr>
<th>Key</th><th>Description</th><th>Expected value</th><th>Default value</th>
</tr>
<tr>
<td>name</td><td>Name of the layer, which can be displayed</td><td>A short string</td><td>&nbsp;</td>
</tr>
<tr>
<td>description</td><td>Description of the layer, which can be displayed</td><td>A long string</td><td>&nbsp;</td>
</tr>
<tr>
<td>attribution</td><td>Attribution of the layer, which is displayed</td><td>A HTML string</td><td>&nbsp;</td>
</tr>
<tr>
<td>numberOfLevels</td><td>Nnumber of levels of HIPS</td><td>A numerical value >= 3 </td><td>5</td>
</tr>
<tr>
<td>dataType</td><td>HIPS dataType</td><td>Either jpg or png</td><td>jpg</td>
</tr>
<tr>
<td>fitsSupported</td><td>Set to true when FITS is available in HIPS. This allows to load the FITS in a histogram and to change the cut</td><td>Either true or false</td><td>false</td>
</tr>
</table>

### Add a layer
Three types of layers are available with Mizar : 
* openSearch layer : Must be used if you want to display overlays with a number of records > 1000. The openSearch layer allows to clients to search data on the server according to Healpix and order number. 
* geoJson layer : Must be used if you want to load the whole file in memory to display overlay.
* HIPS layer : Must be used to display only images

#### openSearch layer
To add an opensearch Layer, use the following command: <br/>
`var myOpenSearchLayer = new MizarApi.openSearchLayer(ID, URL, options)`<br/>
`mizar.addLayer(myOpenSearchLayer)`<br/>
where the available options are the following:
<table border="0">
<tr>
<th>Key</th><th>Description</th><th>Expected Value</th><th>Default value</th>
</tr>
<tr>
<td>category</td><td>the category name to group the layer within a menu</td><td>A short string </td>
<td>&nbsp;</td>
</tr>
<tr>
<td>name</td><td>The layer name</td><td>A short string </td><td>&nbsp;</td>
</tr>
<tr>
<td>description</td><td>The layer description</td><td>A long string </td><td>&nbsp;</td>
</tr>
<tr>
<td>attribution</td><td>The layer attribution</td><td>A HTML string </td><td>&nbsp;</td>
</tr>
<tr>
<td>minOrder</td><td>the Healpix order (according to the FOV of the viewport) from which the clients queries the server. We needs this parameter because openSearchLayer can be interfaced with VO servers. And, the VO servers do not support the pagination and some of them cuts the response after a certain number of rows. In order to insure the coherence of the data representation when the clien zoom in, we need to define the order from which the response is not cut</td><td>A number > 3</td><td>5</td>
</tr>
<tr>
<td>visible</td><td>Set to true to make the layer visble</td><td>Either true or false</td><td>true</td>
</tr>
<tr>
<td>color</td><td>HTML color of the overlay. If none, an automatic color is set</td><td>HTML color</td><td>&nbsp;</td>
</tr>
<tr>
<td>dataType</td><td>Datatype to represent in the menu</td><td>Either line or point</td><td>&nbsp;</td>
</tr>
<tr>
<td>moc</td><td>The MOC URL</td><td>an URL</td><td>&nbsp;</td>
</tr>
<tr>
<td>opacity</td><td>The layer opacity</td><td>0 <= opacity <= 100 </td><td>100</td>
</tr>
<tr>
<td>availableServices</td><td>Set the services that can applied on the layer</td><td>TO DO</td><td>TO DO</td>
</tr>
</table>

When the layer is defined, it is possible to update it : 
* the opacity `myOpenSearchLayer.setOpacity(20)`
* the visibility of the layer `myOpenSearchLayer.setVisible(false)`

In addition, it is also possible to know if a MOC exists and to display it:<br/>
`var mocIsDefined = myOpenSearchLayer.hasMoc();` <br/>
`myOpenSearchLayer.setMocVisible(true);`

#### geoJson layer
To add a geoJson Layer, use the following command: <br/>
`var myOpenSearchLayer = new MizarApi.geoJsonLayer(ID, URL, options)`<br/>
`mizar.addLayer(myOpenSearchLayer)`<br/>
where the available options are the following:
<table border="0">
<tr>
<th>Key</th><th>Description</th><th>Expected Value</th><th>Default value</th>
</tr>
<tr>
<td>category</td><td>the category name to group the layer within a menu</td><td>A short string </td>
<td>&nbsp;</td>
</tr>
<tr>
<td>name</td><td>The layer name</td><td>A short string </td><td>&nbsp;</td>
</tr>
<tr>
<td>description</td><td>The layer description</td><td>A long string </td><td>&nbsp;</td>
</tr>
<tr>
<td>attribution</td><td>The layer attribution</td><td>A HTML string </td><td>&nbsp;</td>
</tr>
<tr>
<td>minOrder</td><td>the Healpix order (according to the FOV of the viewport) from which the clients queries the server. We needs this parameter because openSearchLayer can be interfaced with VO servers. And, the VO servers do not support the pagination and some of them cuts the response after a certain number of rows. In order to insure the coherence of the data representation when the clien zoom in, we need to define the order from which the response is not cut</td><td>A number > 3</td><td>5</td>
</tr>
<tr>
<td>visible</td><td>Set to true to make the layer visble</td><td>Either true or false</td><td>true</td>
</tr>
<tr>
<td>color</td><td>HTML color of the overlay. If none, an automatic color is set</td><td>HTML color</td><td>&nbsp;</td>
</tr>
<tr>
<td>dataType</td><td>Datatype to represent in the menu</td><td>Either line or point</td><td>&nbsp;</td>
</tr>
<tr>
<td>availableServices</td><td>Set the services that can applied on the layer</td><td>TO DO</td><td>TO DO</td>
</tr>
</table>

When the layer is defined, it is possible to update it : 
* the opacity `myOpenSearchLayer.setOpacity(20)`
* the visibility of the layer `myOpenSearchLayer.setVisible(false)`


#### HIPS layer
To add a HIPS Layer, use the following command: <br/>
`var myOpenSearchLayer = new MizarApi.HIPSLayer(ID, URL, options)`<br/>
`mizar.addLayer(myOpenSearchLayer)`<br/>
where the available options are the following:
<table border="0">
<tr>
<th>Key</th><th>Description</th><th>Expected Value</th><th>Default value</th>
</tr>
<tr>
<td>category</td><td>the category name to group the layer within a menu</td><td>A short string </td>
<td>&nbsp;</td>
</tr>
<tr>
<td>name</td><td>The layer name</td><td>A short string </td><td>&nbsp;</td>
</tr>
<tr>
<td>description</td><td>The layer description</td><td>A long string </td><td>&nbsp;</td>
</tr>
<tr>
<td>attribution</td><td>The layer attribution</td><td>A HTML string </td><td>&nbsp;</td>
</tr>
<tr>
<td>numberOfLevels</td><td>The number of levels in the HIPS data</td><td>A number > 3</td><td>5</td>
</tr>
<tr>
<td>visible</td><td>Set to true to make the layer visble</td><td>Either true or false</td><td>true</td>
</tr>
<tr>
<td>color</td><td>HTML color of the overlay. If none, an automatic color is set</td><td>HTML color</td><td>&nbsp;</td>
</tr>
<tr>
<td>dataType</td><td>Datatype of the HIPS</td><td>Either jpeg or png</td><td>jpg</td>
</tr>
<tr>
<td>fitsSupported</td><td>Set to true to represent FITS file in order to change the whole dynamic of the image</td><td>Either true or false</td><td>false</td>
</tr>
<tr>
<td>availableServices</td><td>Set the services that can applied on the layer</td><td>TO DO</td><td>TO DO</td>
</tr>
</table>

When the layer is defined, it is possible to update : 
* the opacity `myOpenSearchLayer.setOpacity(20)`
* the visibility of the layer `myOpenSearchLayer.setVisible(false)`

### Remove a record from a layer
To remove a record from a layer, use the following method: `myOpenSearchLayer.removeRecord(IDRecord)`

### Remove a layer
To remove a layer, use the following method: `mizar.removeLayer(IDLayer)`

### Add grid information
In addition to data, adaptative grid information can be displayed as below: <br/>
`var grid = new MizarApi.Grid(ID, coordinateSystem, options);`<br/>
`mizar.addGrid(grid);`<br/>
where coordinateSystel is either EQ or GAL. The options are described in the following table:
<table border="0">
<tr>
<th>Key</th><th>Description</th><th>Expected value</th><th>Default value</th>
</tr>
<tr>
<td>category</td><td>Category where the grid is grouped</td><td>A string</td><td>&nbsp;</td>
</tr>
<tr>
<td>name</td><td>Name of the grid</td><td>A string</td><td>&nbsp;</td>
</tr>
<tr>
<td>visible</td><td>Set to true when the grid must be visible</td><td>Either true or false</td><td>true</td>
</tr>
<tr>
<td>color</td><td>Set the color of the grid</td><td>a color</td><td>white</td>
</tr>
<tr>
<td>latFormat</td><td>Type of format for displaying the latitude</td><td>Either DMS or Deg</td><td>Deg</td>
</tr>
<tr>
<td>longFormat</td><td>Type of format for displaying the lonfitude</td><td>Either HMS or Deg</td><td>Deg</td>
</tr>
<tr>
<td>opacity</td><td>Opacity of the grid</td><td>0 <= opacity <= 100</td><td>100</td>
</tr>
</table>

When the gridis defined, it is possible to update it : 
* the opacity `grid.setOpacity(20)`
* the visibility of the layer `grid.setVisible(false)`


### Data transfer with SAMP
TODO

### Convert VOTable to JSON
To make easier the interface with VO services, a converter is available by calling the following command: `mizar.convertVotable2Json(URL);`

### Get all ID Records
To get all ID layers, use the following method : `mizar.getLayersID();`

### Get a Layer
`mizar.getLayer(layerID)`

### Get all ID from a layer
To get all ID from a layer, use the following method : `mizar.getLayer(layerID).getIDRecords()`

### Highlight a shape
This feature allows to hightlight a shape (point or polygon) by calling the following method `mizar.setHighLight(idList)` where is idLidt is an array of ID. Each ID is an URL composed as it : `urn:<layerName>:<recordID>`.

### Get metadata from an ID
`mizar.getMetadata(urn)`

### Handle opacity
`mizar.setOpacity(layerID, boolean)`

### Handle visibility
`mizar.setVisibility(layerID, boolean)`

### Search among visible layers and the current viewport
`mizar.search()`

### Handling rendering
`mizar.getRenderingStatus()` returns "finished" when the rendering is over

## Usage scenario
#### Init mizar
` var navigation = {};`<br/>
` var mizar = new MizarApi('#mizarApi-div', navigation);`
#### Define a background
` var status = mizar.setBackgroundSurvey("IRIS");`
#### Define layers
` var myOpenSearchLayer = new MizarApi.openSearchLayer("myLayerID-0","https://example.com/test",{})`<br/>
` status = mizar.addLayer(myOpenSearchLayer );`
#### Move to m31
` mizar.moveTo("m31");`<br/>
` while (mizar.getRenderingStatus()!="finished") {` Rendering background, layer and nameResolver - Warning : Handling Error <br/>
    `sleep(60);` <br/>
` }`
#### Ajust FOV
` var fov = mizar.getCurrentFov();`<br/>
` if (fov < 20) { mizar.moveFovTo(20)} `
#### Search on defined layers in the current viewport
` mizar.search();` <br/>
` while (mizar.getRenderingStatus() != "finished") {`<br/>
&nbsp;    `sleep(60);` <br/>
` }` 
#### Get the current layers and properties and change them
` mizar.setVisibility("myLayerID-0",false);`<br/>
` var layers = mizar.getLayers();`<br/>
` for(var layer in layers) {`<br/>
&nbsp;`    var booleanVisible = mizar.getVisibility(LayerID);`<br/>
&nbsp;`    var opacity mizar.getOpacity(LayerID);`<br/>
&nbsp;`    if (layer.getID() == "myLayerID-0") {`<br/>
&nbsp;&nbsp;`       mizar.setVisibility(layer.getID(), true);`<br/>
&nbsp;&nbsp;`       mizar.setOpacity(layer.getID(),60);`<br/>
&nbsp;`    }`<br/>
` }`<br/>
` while (mizar.getRenderingStatus() != "finished") {`<br/>
&nbsp;    `sleep(60);` <br/>
` }` <br/>
` sleep(60);`<br/>`
#### Browse metadata for a specific layer and highlight them for each record
` var metadataList = mizar.getMetadata("myLayerID-0");`<br/>
` for(var metadata in metadataList["features"] ) {`<br/>
&nbsp;`    var identifier = metadata["properties"]["identifier"];`<br/>
&nbsp;`    sleep(10);`<br/>
&nbsp;`    mizar.setHighLight(["myLayerID-0:"+identifier]);`<br/>
` }`<br/>
