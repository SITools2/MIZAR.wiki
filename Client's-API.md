## 1 - Overview
Mizar Widget is a sky visualization tool running in a browser and able to both embed Mizar in a web page and to handle it through its JavaScript API.

## 2 - Embedding in a web page

``` 
<!-- you can skip the following line if your page already integrates the jQuery library --> 
<script type="text/javascript" src="http://voparis-sitools.obspm.fr/sitools/app/api/v1/jquery-1.9.1.min.js" charset="utf-8"></script>
<!-- insert this snippet where you want MizarWidget viewer to appear and after the loading of jQuery -->
<div id="mizarWidget-div" width="400" height="400"></div>
<script type="text/javascript" src="http://voparis-sitools.obspm.fr/app/api/v1/mizarWidget.min.js" charset="utf-8"></script>
<script type="text/javascript">
window.onload = function(){
    var options = {};
    var mizar = new MizarWidget('#mizarWidget-div', options);
}
</script>
```

## 3 - JavaScript API
This JavaScript will let you to create your own instance of Mizar bound to a given div element of your web page. This API provides methods to interact in your web page with the navigation, data and services of MIZAR. A description of this API is available as below.

### 3.1 - Create a Mizar instance
Insert the embedding code in your web page. 
```
var options = {
    "coordSystem": "EQ",
    "stats": {
        "visible": true
    },
    "sitoolsBaseUrl": "http://voparis-sitools.obspm.fr/sitools",
    "navigation": {
        "initTarget": [0,0],
        "initFov": 20,
        "minFov": 0.001,
        "zoomFactor": 0
    },
    "nameResolver": {
       "zoomFov": 2
    }
};
var mizar = new MizarWidget('#mizarWidget-div', options);
```

After calling, the variable mizar is the reference to Mizar instance.<br/>
<br/>
The different options are the following : 

Basic options:
<table border="0">
<tr>
<th>Key</th><th>Description</th><th>Expected value</th><th>Default value</th>
</tr>
<tr>
<td>coordSystem</td><td>The initial coordinate system</td><td>Either EQ or GAL</td><td>EQ</td>
</tr>
<tr>
<td>sitoolsBaseUrl</td><td>The url to SiTools2 server</td><td>String</td><td>http://demonstrator.telespazio.com/sitools (TBD)</td>
</tr>
<tr>
<td>debug</td><td>Mode debug</td><td>Either true or false</td><td>false</td>
</tr>
</table>

Navigation:
<table border="0">
<tr>
<th>Key</th><th>Description</th><th>Expected value</th><th>Default value</th>
</tr>
<tr>
<td>initTarget</td><td>The initial position when Mizar starts</td><td>An array with coordinates (latitude and longitude) in decimal degrees in the system defined by initCoordinateSystems parameter</td><td>[0,0]</td>
</tr>
<tr>
<td>minFov</td><td>The minimum field of view that Mizar can reach</td><td>A numerical value > 0</td><td>0.001</td>
</tr>
<tr>
<td>initFov</td><td>The field of view in degree of the viewport when Mizar starts</td><td>0 &lt; A numerical value &lt; 180</td><td>20</td>
</tr>
<tr>
<td>zoomFactor</td><td>The zoom factor that is applied when the user zooms in/out</td><td>A numerical value >= 0</td><td>0</td>
</tr>
<tr>
<td>inertia</td><td>Use the inertia effect of the globe</td><td>Either true or false</td><td>false</td>
</tr>
</table>

Stats:
<table border="0">
<tr>
<th>Key</th><th>Description</th><th>Expected value</th><th>Default value</th>
</tr>
<tr>
<td>verbose</td><td>Verbose mode</td><td>Either true or false</td><td>false</td>
</tr>
<tr>
<td>visible</td><td>Is visible</td><td>Either true or false</td><td>false</td>
</tr>
</table>

In order to take the full benefit from using Mizar, there are services which are provided by SiTools2.
Basically the initialization of "sitoolsBaseUrl" will be sufficient, but if you want to use your own service, it's still possible by defining "baseUrl" property for the following services:
<table border="0">
<tr>
<th>Service</th><th>Option name</th>
</tr>
<tr>
<td>Name resolver</td><td>nameResolver</td>
</tr>
<tr>
<td>Reverse name resolver</td><td>reverseNameResolver</td>
</tr>
<tr>
<td>Moc service</td><td>coverageService</td>
</tr>
<tr>
<td>Solar objects</td><td>solarObjects</td>
</tr>
<tr>
<td>Cut out</td><td>cutOut</td>
</tr>
<tr>
<td>Healpix cut</td><td>healpixCut</td>
</tr>
<tr>
<td>Context sharing</td><td>shortener</td>
</tr>
<tr>
<td>Interconnection between applications using SAMP</td><td>votable2geojson</td>
</tr>
</table>

Example:
"nameResolver": {
    "baseUrl" : "http://demonstrator.telespazio.com/sitools/project/mizar/plugin/nameResolver"
}

### 3.2 - Set the GUI elements
When embedding Mizar in the web page, it is possible to show or hide some GUI elements. In the following table, you will find the different methods to call so that you can control which element you want to show/hide.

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
<tr>
<td>Image viewer</td><td>The loaded images viewer</td><td>setImageViewerGui(boolean)</td><td>false</td>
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

Five types of layers are available with Mizar : 
* OpenSearch layer : Must be used if you want to display overlays with a number of records > 1000. The openSearch layer allows clients to search data on the server according to Healpix and order number. 
* GeoJson layer : Must be used if you want to load the whole file in memory to display overlay.
* HIPS layer : Must be used to display only images
* Grid coordinates

#### 3.6.1 - OpenSearch layer
To add an opensearch Layer, use the following command:
```
var openSearchDesc = {
    "category": "Herschel-SAG4",
    "type": "DynamicOpenSearch",
    "dataType": "line",
    "name": "Pacs-SAG4-Herschel",
    "serviceUrl": "http://demonstrator.telespazio.com/sitools/oherschel",
    "visible": false,
    "description": "SAG-4 : Evolution of interstellar dust (Herschel Guaranteed Time Key Project prepared by the ISM Specialist Astronomy Group of the SPIRE consortium) ",
    "attribution": "SAG4 provided by <a href=\"http://idoc-herschel.ias.u-psud.fr/\" target=\"_blank\"><img width='28' height='16' src=\"/sitools/upload/idoc.svg\" /></a>",
    "minOrder": 4,
    "availableServices": [ "OpenSearch", "Moc", "XMatch" ]
}
mizar.addLayer(openSearchDesc);
```
where the description contains the following properties:
<table border="0">
<tr>
<th>Key</th><th>Description</th><th>Expected Value</th><th>Default value</th>
</tr>
<tr>
<td colspan="4" align="center">Required</td></tr>
<tr>
<tr>
<td>type</td><td>The layer type</td><td>DynamicOpenSearch</td><td>/</td>
</tr>
<tr>
<td>name</td><td>The layer name</td><td>A short string </td><td>/</td>
</tr>
<tr>
<td>serviceUrl</td><td>The url to opensearch service</td><td>A short string </td><td>/</td>
</tr>
<tr style="background-color: rgb(213, 247, 255);">
<td colspan="4" align="center">Optionnal</td></tr>
<tr>
<td>category</td><td>the category name to group the layer within a menu</td><td>A short string </td>
<td>"Other"</td>
</tr>
<tr>
<td>description</td><td>The layer description</td><td>A long string </td><td>""</td>
</tr>
<tr>
<td>attribution</td><td>The layer attribution</td><td>A HTML string </td><td>""</td>
</tr>
<tr>
<td>minOrder</td><td>the Healpix order (according to the FOV of the viewport) from which the clients queries the server. We need this parameter because openSearchLayer can be interfaced with VO servers. And, the VO servers do not support the pagination and some of them cuts the response after a certain number of rows. In order to ensure the coherence of the data representation when the clien zoom in, we need to define the order from which the response is not cut</td><td>A number > 3</td><td>5</td>
</tr>
<tr>
<td>visible</td><td>Set to true to make the layer visble</td><td>Either true or false</td><td>true</td>
</tr>
<tr>
<td>color</td><td>HTML color of the overlay. If none, an automatic color is set</td><td>HTML color</td><td>Random color</td>
</tr>
<tr>
<td>dataType</td><td>Datatype to represent in the menu</td><td>Either line or point</td><td>"line"</td>
</tr>
<tr>
<td>moc</td><td>The MOC URL</td><td>an URL</td><td>&nbsp;</td>
</tr>
<tr>
<td>opacity</td><td>The layer opacity</td><td>A decimal in [0, 1] </td><td>1</td>
</tr>
<tr>
<td>availableServices</td><td>Set the services that can applied on the layer</td><td>TO DO</td><td>TO DO</td>
</tr>
</table>

#### 3.6.2 - geoJson layer
To add a geoJson Layer, use the following command: <br/>
```
var geoJsonDesc = {
    "category": "Other",
    "type": "GeoJSON",
    "name": "Herschel testing layer",
    "description": "Herschel response used for testing",
    "data": {
        "type": "JSON",
        "url": "data/responseHerschel.json",
    },
    "visible": true,
    "pickable" : true
};
var geoJsonLayer = mizar.addLayer(geoJsonDesc);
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
<td>visible</td><td>Set to true to make the layer visible</td><td>Either true or false</td><td>true</td>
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

#### 3.6.4 - background layer
##### 3.6.4.1 - Set a predefined background survey
There are several background surveys that are predefined by Mizar, which you can find in "data/backgroundSurveys.json".

To set a background survey with Mizar, use the following snippet :
`
mizarWidget.subscribe("backgroundSurveysReady", function() {
    mizarWidget.setBackgroundSurvey(surveyName);
});
`
Where `surveyName` can be : 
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

##### 3.6.4.2 - Set a custom background survey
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

### 3.6.6 - Add grid information
In addition to data, adaptative grid information can be displayed as below: <br/>
```
var grid = new MizarWidget.Grid(ID, coordinateSystem, options);
mizar.addGrid(grid);
```
where coordinateSystem is either EQ or GAL and ID is an unique identifier to handle the grid (e.g remove a layer through its on ID). The options are described in the following table:
<table border="0">
<tr>
<th>Key</th><th>Description</th><th>Expected value</th><th>Default value</th>
</tr>
<tr>
<td>category</td><td>Category where the grid is grouped in the GUI</td><td>A string</td><td>&nbsp;</td>
</tr>
<tr>
<td>name</td><td>Name of the grid in the GUI</td><td>A string</td><td>&nbsp;</td>
</tr>
<tr>
<td>visible</td><td>Set to true when the grid must be visible</td><td>Either true or false</td><td>true</td>
</tr>
<tr>
<td>color</td><td>Set the color of the grid (RGB code, RGB code in hex, human color)</td><td>a color</td><td>white</td>
</tr>
<tr>
<td>latFormat</td><td>Type of format for displaying the latitude</td><td>Either DMS or Deg</td><td>Deg</td>
</tr>
<tr>
<td>longFormat</td><td>Type of format for displaying the longitude</td><td>Either HMS or Deg</td><td>Deg</td>
</tr>
<tr>
<td>opacity</td><td>Opacity of the grid. When 0 is set, the layer is not visible anymore</td><td>A decimal value in [0, 1]</td><td>1</td>
</tr>
</table>

### 3.6.6 Operations on layers

#### 3.6.6.1 - Get all ID layers
To get all ID layers, use the following method : `mizar.getLayersID();`

#### 3.6.6.2 - Get all ID from a layer
To get all ID from a layer, use the following method : `mizar.getRecordsID(layerID)`

#### 3.6.6.3 - Remove a layer
To remove a layer, use the following method: `mizar.removeLayer(layerID)`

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

### 3.7 - Data transfer with SAMP
TODO : Bear in mind that a website may already implement specific SAMP logics, so you should be careful not to break existing SAMP functionality with your own one.

### 3.8 - Convert VOTable to JSON
To make easier the interface with VO services, a converter is available by calling the following command: `mizar.convertVotable2Json(URL);`

### 3.9 - Handling rendering
TODO : Specify returned result format.

This methods allows the user to know that the rendering of layers is over. The rendering concerns the layers and the movoTo method.<br/>
`mizar.getRenderingStatus()` returns "finished" when the rendering is over

## 4 - Usage example
``` 
// Init Mizar
var options = {
    navigation: {
        "initTarget": [0,0]
    },
    nameResolver: {
        "zoomFov": 2
    }
};

var mizar = new MizarWidget('#mizarWidget-div', options);
mizar.subscribe("backgroundSurveysReady", function() {
    // Define background survey once surveys are loaded
    mizar.setBackgroundSurvey("IRIS");
});

// Define custom layer
var openSearchDesc = {
    type: "DynamicOpenSearch",
    name: "MyLayerID-0",
    serviceUrl: "https://example.com/test"
};
var myOpenSearchLayer = mizar.addLayer(openSearchDesc);

// Go to m31
mizar.goTo("m31");

// Adjust FOV
var fov = mizar.getCurrentFov();
if (fov < 20) { mizar.setZoom(20)} 

// Make open search layer visible
myOpenSearchLayer.visible(true);

// Wait while searching results arrive
window.setTimeout(function(){
    // Change opacity
    myOpenSearchLayer.opacity(60);
}, 10000);

/* TBD
// Browse metadata for a specific layer and highlight them for each record
var metadataList = mizar.getMetadata("myLayerID-0");
for(var metadata in metadataList["features"] ) {
    var identifier = metadata["properties"]["identifier"];
    sleep(10);
    mizar.setHighLight(["myLayerID-0:"+identifier]);
}
*/
```