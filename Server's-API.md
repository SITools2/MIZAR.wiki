## Name resolver
The name resolver is a service that provides longitude/latitude in degree in a specific coordinate system (Equatorial-J2000 or Galactic) from a object's name.

The API is the following : 
<baseUrl>/nameResolver/**{objectName}**/**{referenceFrame}**

### 1 - Request query parameters
|    parameter   |               Value                |       Description          |
|----------------|:----------------------------------:|---------------------------:|
| nameResolver   |  One of CDS, IMCCE, ALL (default)  | The selected name resolver |

### 2 - Request template parameter
|    parameter   |               Value                |       Description          |
|----------------|:----------------------------------:|---------------------------:|
| objectName     |  (required)                        | Object name to resolve     |
| coordSystem    |  (required) - One of EQUATORIAL, GALACTIC | Coordinate system in which the output is formated |
 
### 3 - Available response status and representations
* STATUS 200 : OK - GeoJson
* STATUS 500 : Unexpected error - text/html
* STATUS 400 : The request could not be understood by the server due to malformed syntax- coordinate system is unknown - text/html
* STATUS 503 : The server is currently unable to handle the request due to a temporary overloading or maintenance of the ser - text/html
* STATUS 404 : object not found - text/html

### 4 - GeoJSon format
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

## Reverse Name resolver
The reverse name resolver is a service that provides the object name based on longitude/latitude in degree in a specific coordinate system (Equatorial-J2000 or Galactic).

The API is the following : 
<baseUrl>/nameResolver/**{referenceFrame}**/**{coordinates-order}**

### 1 - Request query parameters
|    parameter   |               Value                |       Description          |
|----------------|:----------------------------------:|---------------------------:|
| nameResolver   |  One of CDS, IMCCE, ALL (default)  | The selected name resolver |

### 1 - Request template parameter
|    parameter   |               Value                |       Description          |
|----------------|:----------------------------------:|---------------------------:|
| coordinates-order|  (required)                        | coordinates and the Healpix order separated by (e.g.00:42:44.31 +41:16:09.4;12)|
| coordSystem    |  (required) - One of EQUATORIAL, GALACTIC | Coordinate system in which the output is formated |
 
### 2 - Available response status and representations
* STATUS 200 : OK - GeoJson
* STATUS 400 : This error happens when the user input parameters are wrong 
* STATUS 500 : Not foreseen error
* STATUS 503 : This error happens when the time between two queries is inferior to 6 seconds 
* STATUS 404 : This error happens when no result is returned from the reverse name resolver 

### 4 - GeoJSon format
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