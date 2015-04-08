##### Table of Contents  
[1 - Name resolver](#name_resolver)  
[2 - Reverse name resolver](#reverse_name_resolver)  
[3 - Shortener URL](#shortener_url)

<a name="name_resolver"/>
## 1 - Name resolver
The name resolver is a service that provides longitude/latitude in degree in a specific coordinate system (Equatorial-J2000 or Galactic) from a object's name.

The API is the following : 
<baseUrl>/nameResolver/**{objectName}**/**{referenceFrame}**

### 1.1 - Request query parameters
|    parameter   |               Value                |       Description          |
|----------------|:----------------------------------:|---------------------------:|
| nameResolver   |  One of CDS, IMCCE, ALL (default)  | The selected name resolver |

### 1.2 - Request template parameters
|    parameter   |               Value                |       Description          |
|----------------|:----------------------------------:|---------------------------:|
| objectName     |  (required)                        | Object name to resolve     |
| coordSystem    |  (required) - One of EQUATORIAL, GALACTIC | Coordinate system in which the output is formated |
 
### 1.3 - Available response status and representations
* STATUS 200 : OK - GeoJson
* STATUS 500 : Unexpected error - text/html
* STATUS 400 : The request could not be understood by the server due to malformed syntax- coordinate system is unknown - text/html
* STATUS 503 : The server is currently unable to handle the request due to a temporary overloading or maintenance of the ser - text/html
* STATUS 404 : object not found - text/html

### 1.4 - GeoJSon format
 {
    "totalResults": 1,
    "type": "FeatureCollection",
    "features": [
        {
            "type": "Feature",
            "geometry": {
                "coordinates": [10.6847083,41.26875],
                "type": "Point"
            },
            "properties": {
                "crs": {
                    "type": "name",
                    "properties": {
                        "name": "equatorial.ICRS"
                    }
                },
                "credits":"CDS",
"identifier":"CDS0"            }        }
    ]
}

<a name="reverse_name_resolver"/>
## 2 - Reverse Name resolver
The reverse name resolver is a service that provides the object name based on longitude/latitude in degree in a specific coordinate system (Equatorial-J2000 or Galactic).

The API is the following : 
<baseUrl>/nameResolver/**{referenceFrame}**/**{coordinates-order}**

### 2.1 - Request template parameter
|    parameter   |               Value                |       Description          |
|----------------|:----------------------------------:|---------------------------:|
| coordinates-order|  (required)                        | coordinates and the Healpix order separated by (e.g.00:42:44.31 +41:16:09.4;12)|
| coordSystem    |  (required) - One of EQUATORIAL, GALACTIC | Coordinate system in which the output is formated |
 
### 2.2 - Available response status and representations
* STATUS 200 : OK - GeoJson
* STATUS 400 : This error happens when the user input parameters are wrong 
* STATUS 500 : Not foreseen error
* STATUS 503 : This error happens when the time between two queries is inferior to 6 seconds 
* STATUS 404 : This error happens when no result is returned from the reverse name resolver 

### 2.3 - GeoJSon format
{
    "totalResults": 1,
    "type": "FeatureCollection",
    "features": [
        {
            "type": "Feature",
            "geometry": {
                "coordinates": [359.6682375,-3.5559833333333333],
                "type": "Point"
            },
            "properties": {
                "crs": {
                    "type": "name",
                    "properties": {
                        "name": "equatorial.ICRS"
                    }
                },
                "title":"*  27 Psc ",
"magnitude":5.808,
                "credits":"CDS",
"seeAlso":"http://simbad.u-strasbg.fr/simbad/sim-id?Ident=*  27 Psc ",
"type":"**",
"identifier":"*  27 Psc "            }        }
    ]
}

<a name="shortener_url"/>
## 2 - Shortener URL
The shortener URL allows a user to save the context of his GUI to the server. Then, the server comes back an URL that allows any users knowing this URL to load the saved context

The API is the following : 
<baseUrl>/shortener/**shortenerID**

### 2.1 POST <baseUrl>/shortener
Creates a shortener ID

#### 2.1.1 - Create a new URL to save the context
The messsages posted looks like to that:

context:{
  "initTarget":[0,0,-57210770.8278],
  "fov":20,
  "visibility":{
      "SAMP":true,
      "Constellations":false,
      "Brighten stars":true,
      "Equatorial grid":false,
      "Galactic grid":false,
      "WISE RGB":false,
      "SpitzerI1I2I4color":false,
      "IRIS":false,
      "Deep CFHTLS":false,
      "CFHTLS Wide":false,
      "2MASS":false,
      "RASS":false,
      "NVSS":false,
      "DSS":true,
      "SDSS":false,
      "PlanckCMB":false,
      "Planck-HFI-857":false,
      "Planck-HFI-545":false,
      "Planck-HFI-353":false,
      "Planck-HFI-217":false,
      "Planck-HFI-143":false,
      "Planck-HFI-100":false,
      "Healpix grid":false,
      "Pacs-SAG4-Herschel":false,
      "Spire-SAG4-Herschel":false,
      "ESO":false,
      "HST":false,
      "Iso":false,
      "SPM4":false,
      "USNO-B1.0":false,
      "Planets":true,
      "IMCCE":false,
      "Exoplanets":false,
      "Corot exo":false,
      "Corot astero":false,
      "Mars":false,
      "Earth":false
   },
   "up":[0,0,1]
}

#### 2.1.2 - Available response status and representations
* STATUS 200 : OK - shortener identifier (a String)
* STATUS 500 : Unexpected error - text/html
* STATUS 400 : Context parameter is empty or the json is unvalid


### 2.2 GET <baseUrl>/shortener/**shortenerID**
Returns the saved context

#### 2.2.1 - Request query template
|    parameter   |               Value                |       Description          |
|----------------|:----------------------------------:|---------------------------:|
| shortenerID    | A String                           | The shortener identifier   |

#### 2.2.2 - Available response status and representations
* STATUS 200 : OK - GeoJson
* STATUS 500 : Unexpected error - text/html
* STATUS 400 : shortener ID does not exist
