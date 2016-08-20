## Contents

1. <a href="#multiple">Multiple layers</a>
1. <a href="#add">Add a layer</a>
1. <a href="#remove">Remove a layer</a>
1. <a href="#display">Display/Hide a layer</a>

<a name='multiple'/>
## Multiple layers

Because MakinaVector allows you to add or remove layer directly from you browser, you have the option to disable it from the backend.  
To temporarily remove this option you just have to edit the « multiple-style.json » file in the templates folder in your Django map application and change the first line:
- `"multiple_style": true,` with this `"multiple_style": false,`

<a name='add'/>
## Add a layer

If you enable the multiple layer option you can from your browser add a layer.  
You will need a .geojson or a .json file with geoJSON geometry in it.  
You just have to press the « Add layer » button, give a name to your layer and upload your geometry.  
This will add the geometry into your database, after that you will have your own geometry directly in the map with a basic style and query.  
If you want more customization you can change the style in the « multiple-style.json » file in the templates folder in your Django map application and the query in the « queries.yml » file in your utilery folder.  
You can't add a layer with the same name of a layer from the original MapBox style.

<a name='remove'/>
## Remove a layer

To safely remove a layer you just have to use the button « Remove layer ».  
Of course, you are not allowed to remove layer you didn't add yourself.

<a name='display'/>
## Display/Hide a layer

From your browser, you can display or hide all the layer you want.  
This feature is all made in front-end with MapBox and you just have to check or uncheck the checkbox.