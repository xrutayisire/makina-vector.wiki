## Contents

1. <a href="#database">Database</a>
1. <a href="#utilery">Utilery</a>
1. <a href="#varnish">Varnish</a>
1. <a href="#django">Django</a>
1. <a href="#ready">Ready to go !</a>

<a name="database" />
## Database

The first step to deploy this repository is to correctly install the database.  
To do so edit « install-database.sh » and change the « setup user » at the top of the file.  
After that, run « `sudo sh install-database.sh` » from the repository folder.

<a name="utilery" />
## Utilery

To generate vector tiles you need utilery so edit « install-utilery.sh » and change the « setup user » at the top of the file.  
When it's done run « `sudo sh install-utilery.sh` » from the repository folder.

To check if utilery is installed and running:
- Run « `sudo lsof -i:%%%` ». and change %%% with the right port.

You can restart or stop utilery:
- « `sudo systemctl restart utilery.service` ».
- « `sudo systemctl stop utilery.service` ».

<a name="varnish" />
## Varnish

All the generated tiles will be saved in a varnish cache. To install this feature edit « install-varnish.sh » and change the « setup user » at the top of the file.  
Next run « `sudo sh install-varnish.sh` » from the repository folder.

To check if varnish is installed and running:
- Run « `sudo lsof -i:%%%` ». and change %%% with the right port.

You can restart or stop varnish:
- « `sudo systemctl restart varnish.service` ».
- « `sudo systemctl stop varnish.service` ».

[Optional]  
If you want to manually cache a delimited zone you need to edit « ./varnish/cache-tiles.py » and change the « setup user » at the top of the file and run « `sudo %%%/utilery-virtualenv/bin/python ./varnish/cache-tiles.py` » from the repository folder and change %%% with the right folder.

<a name="django" />
## Django

To display the tiles in a map you need to install Django.
- Edit « install-django.sh » and change the « setup user » at the top of the file.
- Edit « views.py » in django/map and change all the variables with your actual setup.
- Run « `sudo sh install-django.sh` » from the repository folder.
- Edit composite/settings.py in your django project folder and add « `'map',` » in « `INSTALLED_APPS = []` »

**_// Temporarily (working on it) //_**  

To discard error 'Cross origin requests are only supported for HTTP.':
- Please install this plugin for google chrome: 
[here](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi)  

**_// Temporarily //_**

When you finish the installation you can launch the Django server:
- Go to the folder of Django where manage.py is.
- Run « sudo `%%%/utilery-virtualenv/bin/python manage.py runserver %%%` » and change %%% with the right folder and the port you use in views.py

<a name="ready" />
## Ready to go !

You can now open you browser and open « `%%%:%%%` » and change %%% with the host and the port you used for the Django server.

![](http://image.noelshack.com/fichiers/2016/33/1471529147-screenshot-from-2016-08-18-16-05-24.png)
