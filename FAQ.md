## Contents

1. <a href="#imposm3">Why you choose Imposm3 over Osm2pgsql?</a>
1. <a href="#utilery">Why did you use Utilery?</a>
1. <a href="#varnish">Why you make the choice to use Varnish?</a>
1. <a href="#django">Why Django?</a>
1. <a href="#mapbox">Do we need to use MapBox for the front-end?</a>

<a name='imposm3'/>
## Why did you choose Imposm3 over Osm2pgsql?

[Imposm3](https://github.com/omniscale/imposm3) and [Osm2pgsql](https://github.com/openstreetmap/osm2pgsql) are the two best option today to import and update OpenStreetMap data. So we had to make a choice.  
The choice to use Imposm3 is based on different criteria:

- **Size of the database**  
When you import OpenStreetMap data from a .pbf (Protocol Buffer) file, the file is small but after the importation you database
will be much larger.
The thing is Osm2pgsql create different tables we don't need to be able to make the update later. All of the tables are very huge
because it's all the nodes and ways.
Imposm3 don't have this particularity. It saves a lot of space and for example on a country, with Osm2pgsql, France database size is 82GB when with Imposm3 it's only 21GB. 

- **Importation time**  
Almost everything in this project is based on the time it takes to do something. You need the fastest import so you can generate tile after.
On this point, Imposm3 is all the way faster. Because of the size of the database Imposm3 can be up to x4 times faster than Osm2pgsql.

- **Mapping**  
Both of the importers have a great mapping system but Imposm3 allow you to create generalize table directly during the import so it saves
you a lot of time. Also, the tables Imposm3 create are much more understandable, Osm2pgsql only create tables for the differents geometries when Imposm3 create tables about the OpenStreetMap data, like a table special for road or building.

- **Update time**  
There is a tie match between the update of OpenStreetMap data. Both of the importers can do it in less than 5 minutes for all the world.

- **Mapbox Streets v7 queries**  
Thanks to [Osm2VectorTiles](http://osm2vectortiles.org) project, all the queries you need to create tiles with Mapbox Streets v7 are available.
This was very important for the decision because to make queries that perfectly match the style of Mapbox Streets v7 is a hard work.
Even more when you want very fast queries.

Imposm3 is definitely the best choice for MakinaVector.

<a name='utilery'/>
## Why did you use Utilery?

[Utilery](https://github.com/tilery/utilery/tree/master/utilery) is a great vector tile manufacturing. It allows you to generate vector tile with a simple queries file. You also have the possibility to only choose certain queries when generating tiles, this is very useful to make compositing.
Because it is write in Python it is easy to understand when other vector tile manufacturung can be huge and hard to understand.  

<a name='varnish'/>
## Why did you make the choice to use Varnish?

To decide the way we will deliver vector tiles we imagine a map with all the world. To generate all the tiles from zoom 1 to 14 it can be very very long (20 days with a good 8 cores processor). So [Varnish](https://www.varnish-cache.org) is perfect to have a fast way to deliver tiles and a way to prevent generating all the tiles in the world. You can cache tiles if you want for a delimited zone so it will be very fast and for the rest of the world the first user will cache the tiles he sees.

<a name='django'/>
## Why Django?

[Django](https://www.djangoproject.com) is a very good web framework python. We want to create a map and be able to customize it directly from a browser. Django allows us to do that by providing a very good templating system. It also allows us to communicate with the database when needed. Django is fast and lightweight so that was a good compromise. You also need to know the Django part of the project is only dedicated to present a demo of a map using MakinaVector. You can realise your own map with an another language if you want.

<a name='mapbox'/>
## Do we need to use MapBox for the front-end?

[MapBox](https://www.mapbox.com) is an open source mapping platform which is able to handle .pbf (Protocol Buffer) tiles. MapBox has a huge community and you can find support all over the web. The documentation is very good to understand how the different style MapBox offer you are made. We choose to use a basic MapBox style, [Mapbox Streets v7](https://www.mapbox.com/vector-tiles/mapbox-streets-v7).