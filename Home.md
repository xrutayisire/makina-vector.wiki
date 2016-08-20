## Contents

1. <a href="#what">What Is MakinaVector?</a>
1. <a href="#purpose">What Is MakinaVector For?</a>
1. <a href="#problem">What Problem Does MakinaVector Solve?</a>
1. <a href="#how">How Does MakinaVector Accomplish Its Goals?</a>

<a name="what" />
## What Is MakinaVector?

Since 2004 OpenStreetMap give free access to a map of the world. MakinaVector use this huge amount of data and take advantage of it to allow everybody to serve vector tiles. In 2008 Google release the first version of the method serializing structured data named Protocol Buffers. Today Protocol Buffers allow you to create a type of tiles based on this technology. MakinaVector start with an idea to serve vector tiles and take advantage of the different possibility of Protocol Buffers.

<a name="purpose" />
## What Is MakinaVector For?

The final purpose of MakinaVector is to deliver tiles in real times from a small city to the world and to give you the possibility to add your own layer.  
MakinaVector can be divided in different part:
- The database part with the OpenStreetMap data.
- The generation of tiles with a vector tile manufacturing.
- The front-end with a Django application to serve the tiles.
- The possibility to add or remove layer directly from your browser.
- The possibility to display or hide layer directly from your browser.

<a name="problem" />
## What Problem Does MakinaVector Solve?

The database is automatically updated every 5 minutes with a cron job so you don't have to care about the change in OpenStreetMap data.
Because of the pbf (Protocol Buffers) tiles, the map MakinaVector create is easy to style and with the possibility to add your own layer you free to customize it. The map will also be fast and lightweight because of this technology.
From your browser you can choose the render you want for the map so it is very easy to display or hide a layer and so always have the perfect map for what you want.
All the tiles are saved in the cache to serve faster with time.

<a name="how" />
## How Does MakinaVector Accomplish Its Goals?

MakinaVector allows you to easily create a PostGIS database and import OpenStreetMap data in it. To do so, MakinaVector use imposm3, an importer for OpenStreetMap data. To create the pbf (Protocol Buffers) tiles, we make a choice to use Utilery. Utilery is a vector tile manufacturing from PostGIS, it gives you a maximum of possibility in a simple python program. To save the tiles in the cache we use varnish, a fast HTTP cache. To serve the tiles in a browser we use Django, this allows us to make a website with MapBox and to do a composite map. 
