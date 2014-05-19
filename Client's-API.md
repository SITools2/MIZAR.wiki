## 1 - Overview
Mizar Widget is a sky visualization tool running in a browser and able to both embed Mizar in a web page and to handle it through its JavaScript API.

## 2 - Embedding in a web page

``` 
<!-- you can skip the following line if your page already integrates the jQuery library --> 
<script type="text/javascript" src="http://voparis-sitools.obspm.fr/sitools/app/api/v1/jquery-1.9.1.min.js" charset="utf-8"></script>
<!-- insert this snippet where you want MizarWidget viewer to appear and after the loading of jQuery -->
<div id="mizarWidget-div" style="width:400px;height:400px;"></div>
<script type="text/javascript" src="http://voparis-sitools.obspm.fr/app/api/v1/mizarWidget.min.js" charset="utf-8"></script>
<script type="text/javascript">
var navigation = {};
var mizar = new MizarWidget('#mizarWidget-div', navigation);
</script>
```

## 3 - JavaScript API
This JavaScript will let you to create your own instance of Mizar bound to a given div element of your web page. This API provides methods to interact in your web page with the navigation, data and services of MIZAR. A description of this API is available as below.


### 3.1 - Create a Mizar instance
Insert the embedding code in your web page. After calling the 
```
var navigation = {}; 
var mizar = new MizarWidget('#mizarWidget-div', navigation);
```
, the variable mizar is the reference to Mizar instance.<br/>
<br/>
The different options for navigation object are the following :
<table border="0">
<tr>
<th>Key</th><th>Description</th><th>Expected value</th><th>Default value</th>
</tr>
<tr>
<td>initTarget</td><td>The initial position when Mizar starts</td><td>An array with coordinates (latitude and longitude) in decimal degrees in the system defined by initCoordinateSystems parameter</td><td>[0,0]</td>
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

### 3.2 - Set the GUI elements
When embedding Mizar in the web page, it is possible to show or hide some GUI elements. In the following table, you will find the different method to call so that you can control wich element you want to show/hide.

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
<td>ShortenerUrl</td><td>The link to share the current Mizar widget view</td><td>setShortenerUrlGui(boolean)</td><td>false</td>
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

### 3.3 - Point to a given location
To point to a given location with Mizar, use the following method `goTo(position)` where position can be expressed as:
* coordinates in hms/dms in the reference frame : `mizar.goTo("0:42:14.33 41:16:7.5")`
* coordinates in decimal degree in the reference frame : `mizar.goTo("11.11 41.3")`
* object name : `mizar.goTo("m31")`

### 3.4 - Get the current fov
`mizar.getCurrentFov();`

### 3.5 - Go to a FOV level
To set the FOV level with Mizar, use the following method `setZoom(fovInDegrees)` where fovInDegrees is expressed in decimal degrees and takes the value in range  [0, 180]

### 3.6 - Add a layer
* TODO : Explain better the difference between openSearch and geoJson. Do you
mean that geoJson should be used with number of objects less than
1000?
* TODO : Explain here what is the selection of background HIPS layers and
what's the difference between #3 and #4.
* TODO : You name 4 possible layer types whereas below you give 5 (the fifth is
custom background which is technically same as background probably,
but fix anyway).

four types of layers are available with Mizar : 
* openSearch layer : Must be used if you want to display overlays with a number of records > 1000. The openSearch layer allows clients to search data on the server according to Healpix and order number. 
* geoJson layer : Must be used if you want to load the whole file in memory to display overlay.
* HIPS layer : Must be used to display only images
* background layer based on HIPS

#### 3.6.1 - openSearch layer
To add an opensearch Layer, use the following command:
```
var myOpenSearchLayer = new MizarWidget.openSearchLayer(ID, URL, options)
mizar.addLayer(myOpenSearchLayer)
```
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
<td>minOrder</td><td>the Healpix order (according to the FOV of the viewport) from which the clients queries the server. We need this parameter because openSearchLayer can be interfaced with VO servers. And, the VO servers do not support the pagination and some of them cuts the response after a certain number of rows. In order to ensure the coherence of the data representation when the clien zoom in, we need to define the order from which the response is not cut</td><td>A number > 3</td><td>5</td>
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

#### 3.6.2 - geoJson layer
To add a geoJson Layer, use the following command: <br/>
```
var myOpenSearchLayer = new MizarWidget.geoJsonLayer(ID, URL, options)
mizar.addLayer(myOpenSearchLayer)
```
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
<td>minOrder</td><td>the Healpix order (according to the FOV of the viewport) from which the clients queries the server. We needs this parameter because openSearchLayer can be interfaced with VO servers. And, the VO servers do not support the pagination and some of them cut the response after a certain number of rows. In order to insure the coherence of the data representation when the clien zoom in, we need to define the order from which the response is not cut</td><td>A number > 3</td><td>5</td>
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

#### 3.6.3 - HIPS layer
* TODO : dataType -- confusion between the meaning from 3.6.1, 3.6.2 and 3.6.3, 3.6.4, 3.6.5
To add a HIPS Layer, use the following command:
```
var myOpenSearchLayer = new MizarWidget.HIPSLayer(ID, URL, options)
mizar.addLayer(myOpenSearchLayer)
```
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

### 3.6.4 - Set a predefined background survey
* TODO : Specify from where these surveys are served.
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

### 3.6.5 - Set a custom background survey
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
<td>attribution</td><td>Copyright of the layer, which is displayed</td><td>A HTML string</td><td>&nbsp;</td>
</tr>
<tr>
<td>numberOfLevels</td><td>Number of levels of HIPS</td><td>A numerical value >= 3 </td><td>5</td>
</tr>
<tr>
<td>dataType</td><td>HIPS dataType</td><td>Either jpg or png</td><td>jpg</td>
</tr>
<tr>
<td>fitsSupported</td><td>Set to true when FITS is available in HIPS. This allows to load the FITS in a histogram and to change the cut</td><td>Either true or false</td><td>false</td>
</tr>
</table>

### 3.6.6 Operations on layers

#### 3.6.6.1 - Get all ID layers
To get all ID layers, use the following method : `mizar.getLayersID();`

#### 3.6.6.2 - Get all ID from a layer
To get all ID from a layer, use the following method : `mizar.getRecordsID(layerID)`

#### 3.6.6.3 - Remove a layer
To remove a layer, use the following method: `mizar.removeLayer(IDLayer)`

#### 3.6.6.4 - Remove a record from a layer
To remove a record from a layer, use the following method: `mizar.removeRecord(urn)`

#### 3.6.6.5 - Get metadata from an ID
`mizar.getMetadata(urn)`

#### 3.6.6.6 - Handle opacity
`mizar.setOpacity(layerID, boolean)`

#### 3.6.6.7 - Handle visibility
`mizar.setVisible(layerID, boolean)`

#### 3.6.6.8 - Highlight a shape
This feature allows to hightlight a shape (point or polygon) by calling the following method `mizar.setHighLight(urnList)` where is urnList is an array of URN. Each URN is formed as it : `urn:<layerName>:<recordID>`.

#### 3.6.6.9 - Handle visibility and its coverage for an existing MOC
```
var mocIsDefined = mizar.hasMoc(layerID)
if (mocIsDefined) { mizar.setMocVisible(layerId, boolean); var coverageValue = mizar.getCoverage(); }
```

#### 3.6.6.10 - xmatch MOC and make it visible
```
var coverageValue = mizar.xmatch(layerIDArray);
mizar.setXmatchVisible(boolean);
```

### 3.7 - Add grid information
* TODO : Describe ID and coordinateSystem parameters, mention that parameters in the current table are all 
within `option` dictionary.category -- not clear, explain (see the General remarks too) - name -- not clear, explain (see the General remarks too) - color -- give naming system you accept (human names, RGB in hex, etc) -(see the General remarks too) - lonfitude --> longitude - opacity -- give valid range and "units"

In addition to data, adaptative grid information can be displayed as below: <br/>
```
var grid = new MizarWidget.Grid(ID, coordinateSystem, options);
mizar.addGrid(grid);
```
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

### 3.8 - Data transfer with SAMP
TODO : Bear in mind that a website may already implement specific SAMP logics, so you should be careful not to break existing SAMP functionality with your own one.

### 3.9 - Convert VOTable to JSON
To make easier the interface with VO services, a converter is available by calling the following command: `mizar.convertVotable2Json(URL);`

### 3.10 - Handling rendering
TODO : Specify returned result format.

This methods allows the user to know that the rendering of layers is over. The rendering concerns the layers and the movoTo method.<br/>
`mizar.getRenderingStatus()` returns "finished" when the rendering is over

## 4 - Usage example
``` 
<!-- Init mizar -->
var navigation = {};
var mizar = new MizarWidget('#mizarWidget-div', navigation);

<!-- Define a background -->
var status = mizar.setBackgroundSurvey("IRIS");

<!-- Define layers -->
var myOpenSearchLayer = new MizarWidget.openSearchLayer("myLayerID-0","https://example.com/test",{})
status = mizar.addLayer(myOpenSearchLayer );

<!-- Go to m31 -->
mizar.goTo("m31");
while (mizar.getRenderingStatus()!="finished") {
    sleep(60);
}

<!-- Adjust FOV -->
var fov = mizar.getCurrentFov();
if (fov < 20) { mizar.setZoom(20)} 

<!-- Search on defined layers in the current viewport -->
while (mizar.getRenderingStatus() != "finished") {
  sleep(60);
}

<!-- Get the current layers and properties and change them -->
mizar.setVisibility("myLayerID-0",false);
var layers = mizar.getLayers();
for(var layer in layers) {
    var booleanVisible = mizar.getVisible(LayerID);
    var opacity mizar.getOpacity(LayerID);
    if (layer.getID() == "myLayerID-0") {
       mizar.setVisible(layer.getID(), true);
       mizar.setOpacity(layer.getID(),60);
    }
}

while (mizar.getRenderingStatus() != "finished") {
  sleep(60);
}
sleep(60);

<!-- Browse metadata for a specific layer and highlight them for each record -->
var metadataList = mizar.getMetadata("myLayerID-0");
for(var metadata in metadataList["features"] ) {
    var identifier = metadata["properties"]["identifier"];
    sleep(10);
    mizar.setHighLight(["myLayerID-0:"+identifier]);
}
```