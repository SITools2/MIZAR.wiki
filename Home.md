Welcome to **MIZAR** - the open source sky browser for **SITools2 core V2** framework

This wiki is the main source of documentation for developers working with (or contributing to) the MIZAR package. 

## Quick navigation
  About MIZAR  | Tutorial guide | Technical documentation
---------------|----------------|------------------------
  <img src="/SITools2/RTWeb3D/blob/master/install/mizar.png?raw=true" width="40px" height="40px" />  | ![](http://sitools2.sourceforge.net/images/download-pdf.png)   |  ![](http://sitools2.sourceforge.net/images/download-pdf.png)
[About MIZAR](/SITools2/RTWeb3D/wiki/About MIZAR) | [Tutorial guide](/SITools2/RTWeb3D/wiki/Tutorial guide)  | [Technical documentation](/SITools2/RTWeb3D/wiki/Technical documentation)
Introducing MIZAR - why <br/>we built it and what it does | Step by step tutorial guide | Detailed technical documentation <br/> on MIZAR

## Need help?
You can use the [developers mailing list ](http://sourceforge.net/p/sitools2/bugs)(still on sourceforge, for 2014)
<br/>
<br/>
<br/>
<br/>
[Home](/SITools2/RTWeb3D/wiki/Home) | [Tutorial Guide](/SITools2/RTWeb3D/wiki/Tutorial guide) | [Technical documentation](/SITools2/RTWeb3D/wiki/Technical documentation) | Copyright 2010-2014 CNES
![CNES](http://sitools.akka.eu/img/logo_CNES.png)

<script type="text/javascript" charset="UTF-8" src="http://demonstrator.telespazio.com/mizar/MizarWidget.min.js"></script>
<!-- <script type="text/javascript" charset="UTF-8" src="http://demonstrator.telespazio.com/mizar/MizarWidget.min.js"></script> -->

<script type="text/javascript">
	window.onload = function() {
		var mizar = new MizarWidget('#mizarWidget-div', {
			debug: true,
			navigation: {
				"initTarget": [0,-80],
				"initFov": 20
			},
			nameResolver: {
				"zoomFov": 2
			},
			stats: {
				visible: true
			}
		});
		
		
		// Set different GUIs
		mizar.setNameResolverGui(true);
		mizar.setCategoryGui(true);
		mizar.setCompassGui(true);
		mizar.set2dMapGui(true);

		// Go to Mars
		//mizar.viewPlanet("Mars");
		
		// Initialize the view to view a static JSON
		var myLayerDesc = {
			"category": "Other",
			"type": "GeoJSON",
			"name": "My layer data",
			"description": "Description of my layer",
			"data": {
				"type": "JSON",
				"url": "data/Euclid.json",
			},
			"visible": false,
			"pickable" : true
		};	
		myLayer = mizar.addLayer(myLayerDesc);		
		
		// Set Corot exo as visible whereas Corot exo was not visible
		var layers = mizar.getLayers();
		for(i in layers) {
		   var layer = layers[i];
		   if (layer.name == "Corot exo") {
				layer.visible(true);
		   }
		};
		

		mizar.goTo("m31", function() {
			
			mizar.goTo("0.0 -80.0", function() {
				myLayer.visible(true);
				mizar.goTo("CoRoT-1 b");
			});
		});		
	};
</script>
<div id="mizarWidget-div">
</div>