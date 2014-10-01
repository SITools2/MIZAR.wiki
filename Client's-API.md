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
<td>Category</td><td>The category menu</td><td>setCategoryGui(boolean)</td><td>false</td>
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
<tr>
<td>Position tracker</td><td>Position tracker to display the mouse position in current coordinate system</td><td>setPositionTrackerGui(boolean)</td><td>true</td>
</tr>
</table>

### 3.3 - Point to a given location
To point to a given location with Mizar, use the following method `goTo(position, callback)` where position can be expressed as:
* coordinates in hms/dms in the reference frame : `mizar.goTo("0:42:14.33 41:16:7.5")`
* coordinates in decimal degree in the reference frame : `mizar.goTo("11.11 41.3")`
* object name : `mizar.goTo("m31", function(response){ console.log(response.features) });`
and callback is a function to be called on name resolver request success, which gets passed the result of search if the position has been expressed as object name.

### 3.4 - Get the current fov
To get the current field of view(fov) use the following command:
`mizar.getCurrentFov();`

### 3.5 - Go to a FOV level
To set the FOV level with Mizar, use the following method `mizar.setZoom(fovInDegrees, callback)` where:
* fovInDegrees is expressed in decimal degrees and takes the value in range [0, 180]
* callback is a function to be called at the end of animation.

### 3.6 - Add a layer
* TODO : Explain better the difference between openSearch and geoJson. Do you
mean that geoJson should be used with number of objects less than
1000?

Five types of layers are available with Mizar : 
* OpenSearch layer : Must be used if you want to display overlays with a number of records > 1000. The openSearch layer allows clients to search data on the server according to Healpix index and order numbers.
* GeoJson layer : Must be used if you want to load the whole file in memory to display overlay.
* HIPS layer : Must be used to display only images
* Grid coordinates
* Planet layers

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
</tr>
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
<td colspan="4" align="center">Optional</td></tr>
</tr>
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

#### 3.6.2 - GeoJson layer
To add a GeoJson Layer, use the following command: <br/>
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
<td colspan="4" align="center">Required</td></tr>
</tr>
<tr>
<td>name</td><td>The layer name</td><td>A short string </td><td>&nbsp;</td>
</tr>
<tr>
<td>type</td><td>The layer type</td><td>GeoJSON</td><td>/</td>
</tr>
<tr>
<td>data</td><td>The required value to represent the type of json</td><td>JSON/Star/Constellation/planets\nFor more details of each json data type see backgroundSurveys.json</td><td>/</td>
</tr>
<tr>
<td colspan="4" align="center">Optional</td></tr>
</tr>
<tr>
<td>category</td><td>the category name to group the layer within a menu</td><td>A short string </td>
<td>&nbsp;</td>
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
var myHipsLayerDesc = {
    "category": "Image",
    "type": "healpix",
    "name": "LFIColor Planck",
    "baseUrl" : "http://demonstrator.telespazio.com/sitools/Alasky/PLANCK/LFIColor30-44-70",
    "description": "Planck survey from CDS",
    "visible": false,
    "attribution": "Planck backbround from <img width='48' height='32' src=\"css/images/cds.svg\" />",
    "background": false
};
mizar.addLayer(myHipsLayerDesc)
```
where the available options are the following:
<table border="0">
<tr>
<th>Key</th><th>Description</th><th>Expected Value</th><th>Default value</th>
</tr>
<tr>
<td colspan="4" align="center">Required</td></tr>
</tr>
<tr>
<td>name</td><td>The layer name</td><td>A short string </td><td>&nbsp;</td>
</tr>
<tr>
<td>type</td><td>The layer type</td><td>"healpix"</td><td>/</td>
</tr>
<tr>
<td>baseUrl</td><td>The URL of the HIPS (Healpix images)</td><td>URL</td><td>&nbsp;</td>
</tr>
<tr>
<td>background</td><td>A boolean to indicate that layer is an overlay</td><td>false</td><td>/</td>
</tr>
<tr>
<td colspan="4" align="center">Optional</td></tr>
</tr>
<tr>
<td>category</td><td>the category name to group the layer within a menu</td><td>A short string </td>
<td>&nbsp;</td>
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

#### 3.6.4 - Background layer
##### 3.6.4.1 - Set a predefined background survey
There are several background surveys that are predefined by Mizar, which you can find in "data/backgroundSurveys.json".

To set a background survey with Mizar, use the following command :
`mizarWidget.setBackgroundSurvey(surveyName)`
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
To set a custom background survey, use the following command:
```
var customSurveyDescription = {
    "type": "healpix",
    "name": "Planck LFIColor30-44-70",
    "baseUrl": "http://demonstrator.telespazio.com/sitools/Alasky/PLANCK/LFIColor30-44-70",
    "icon": "css/images/star_icon.png",
    "visible": false,
    "background": true,
    "coordSystem": "GAL",
    "attribution": "Planck background from <img width='24' height='16' src=\"http://demonstrator.telespazio.com/mizar/css/images/cds.svg\" />",
    "numberOfLevels": 1
};
mizar.setCustomBackgroundSurvey(customSurveyDescription);
```
where the description options are described as below : 
<table>
<tr>
<th>Key</th><th>Description</th><th>Expected value</th><th>Default value</th>
</tr>
<tr>
<td colspan="4" align="center">Required</td></tr>
</tr>
<tr>
<td>name</td><td>Name of the layer, which can be displayed</td><td>A short string</td><td>&nbsp;</td>
</tr>
<tr>
<td>type</td><td>The layer type</td><td>"healpix"</td><td>/</td>
</tr>
<tr>
<td>baseUrl</td><td>The URL of the HIPS (Healpix images)</td><td>URL</td><td>&nbsp;</td>
</tr>
<tr>
<td>background</td><td>A boolean to indicate that layer is a background</td><td>true</td><td>/</td>
</tr>
<tr>
<td colspan="4" align="center">Optional</td></tr>
</tr>
<tr>
<td>description</td><td>Description of the layer, which can be displayed</td><td>A long string</td><td>&nbsp;</td>
</tr>
<tr>
<td>coordSystem</td><td>either EQ (Equatorial J2000) or GAL (Galactic)</td><td>Enum("EQ" or "GAL")</td><td>"EQ"</td>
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

### 3.6.5 - Add grid information
In addition to data, adaptative grid information can be displayed as below: <br/>
```
var = gridDesc = {
    "category": "Coordinate systems",
    "type": "coordinateGrid",
    "name": "Equatorial grid",
    "visible": false,
    "coordSystem": "EQ",
    "color": "white",
    "latFormat": "DMS",
    "longFormat": "HMS"
}
mizar.addLayer(gridDesc);
```
The grid description options are described in the following table:
<table border="0">
<tr>
<th>Key</th><th>Description</th><th>Expected value</th><th>Default value</th>
</tr>
<tr>
<td colspan="4" align="center">Required</td></tr>
</tr>
<tr>
<td>name</td><td>Name of the grid in the GUI</td><td>A string</td><td>&nbsp;</td>
</tr>
<tr>
<td>type</td><td>The layer type</td><td>"coordinateGrid"</td><td>/</td>
</tr>
<tr>
<td colspan="4" align="center">Optional</td></tr>
</tr>
<tr>
<td>category</td><td>Category where the grid is grouped in the GUI</td><td>A string</td><td>"Other"</td>
</tr>
<tr>
<td>coordSystem</td><td>Coordinate system represented by grid</td><td>A string</td><td>EQ</td>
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

#### 3.6.6.1 - Get all layers
To get all layers, use the following method : `mizar.getLayers()`

#### 3.6.6.2 - Get layer
To get a single layer, use `mizar.getLayer(layerName)` where layerName is name of layer defined in backgroundSurveys.json.

#### 3.6.6.3 - Get all observations from a layer
To get all observations from a layer, use the following method : `mizar.getLayer(layerName).features`

#### 3.6.6.4 - Remove a layer
To remove a layer, use the following method: `mizar.removeLayer(layer)`

#### 3.6.6.5 - Remove observation from a layer
TODO : Currently there is no method to do this :(

#### 3.6.6.6 - Get metadata from an observation
Each observation extracted from layer with command described in 3.6.6.3 has `properties` object containing all available metadata.

#### 3.6.6.7 - Handle opacity
To change opacity of the given layer use `layer.opacity(value)`, where value must be in range [0, 1].

#### 3.6.6.8 - Handle visibility
To change visibility of the given layer use `layer.visible(boolean)`.

#### 3.6.6.9 - Highlight a shape
This feature allows to hightlight a shape (point or polygon) by calling the following method `mizar.highlightObservation(featureData)` where featureData is an object containing : feature and layer.

For more details see [Explorer example](http://demonstrator.telespazio.com/mizar/examples/explorer.html)

#### 3.6.6.10 - Request MOC for an existing layer
`mizar.requestMoc(layer,callback);`
where callback is a function to be called on success or fail of moc computation.
The function gets passed one argument: mocLayer(null if no moc exists for the given layer);
Once moc retrieved you can change its visibility like any other layer.

For more details see [Moc example](http://demonstrator.telespazio.com/mizar/examples/moc.html)

#### 3.6.6.11 - xMatch several MOCs
`var intersectionLayer = mizar.xMatch(layerArray);`
where layerArray is array of layers containing the MOC(not MOC layers themselves), which you want to intersect.

For more details see [Moc example](http://demonstrator.telespazio.com/mizar/examples/moc.html)

### 3.7 - Data transfer with SAMP
TODO : Bear in mind that a website may already implement specific SAMP logics, so you should be careful not to break existing SAMP functionality with your own one.

To benefit SAMP communication between Mizar and other application supporting SAMP protocol you'll need to activate the following GUI's:
```
mizar.setSampGui(true);
mizar.setCategoryGui(true);
```
To register Mizar on SAMP Hub, just click on ![](https://raw.githubusercontent.com/TPZF/RTWeb3D/master/app/css/images/samp_off.png) icon, then click on "Register" button.
Once Mizar is registered, there are several scenarios become available:
* Send the VOTable and images from Hub application to visualize in Mizar
* Send background in viewport to other application:
    - Choose the layer with Fits support
    - Toggle fits
    - Click on export button
* Send fits of the given observation
    - Show layer containing observations
    - Click on observation which you want to be sent
    - Click on ![](https://raw.githubusercontent.com/TPZF/RTWeb3D/master/app/css/images/exportSamp.png)
* Send cutout-ed observation via samp(TODO : check it with background layers)
* On every movement Mizar sends "coord.pointAt.sky" message with eye center ra/dec coordinates

### 3.8 - Convert VOTable to JSON
To make easier the interface with VO services, a converter is available by calling the following command: `mizar.convertVotable2JsonFromURL(url, callback)`, where url is the url to votable and callback is a function which gets passed the transformed JSON.

You can also use `mizar.convertVotable2JsonFromXML(xml, callback)`, where xml is a string containing the xml to transform.

Finally, to have a quick visualization of your votable, you can just drag'n'drop it on Mizar's canvas.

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
mizar.setBackgroundSurvey("IRIS");

mizar.sky.subscribe("baseLayersReady", function(){

    // Define custom layer
    var openSearchDesc = {
        type: "DynamicOpenSearch",
        name: "MyLayerID-0",
        serviceUrl: "https://example.com/test"
    };
    var myOpenSearchLayer = mizar.addLayer(openSearchDesc);

    // Go to point of interest
    mizar.goTo("m31", function(){
        // Start search on open search layer
        var startSearch = function()
        {
            // Make open search layer visible
            myOpenSearchLayer.visible(true);

            // Wait while searching results arrive
            window.setTimeout(function(){
                console.log("Opacity changed");
                // Change opacity
                myOpenSearchLayer.opacity(0.3);
            }, 10000);
        }

        // Adjust FOV
        var fov = mizar.getCurrentFov();
        if (fov[1] <= 2) {
            // Since name resolver zoomFov is 0.2, we'll always pass here
            mizar.setZoom(1, startSearch);
        }
        else
        {
            startSearch();
        }
    });

    // Zoom to predefined feature when added
    // Add its fits
    mizar.subscribe("features:added", function(featureData){
        if ( myOpenSearchLayer.name == featureData.layer.name )
        {
            var features = featureData.features;
            // OpenSearch layer loading ended
            // Show received features
            for ( var i=0; i<featureData.features.length; i++ )
            {
                var feature = featureData.features[i];
                if ( feature.properties.identifier == "HST_11130_0U_WFPC2_F814W_PC" )
                {
                    // Go to the choosen observation and request fits
                    mizar.goTo(feature.properties.Ra + " " + feature.properties.Dec, function() {
                        mizar.requestFits( {feature:feature, layer: myOpenSearchLayer} );
                    });
                }
            }
        }
    });
});
```