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

