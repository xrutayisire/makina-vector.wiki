## Contents

1. <a href="#database">Database</a>
1. <a href="#utilery">Utilery</a>
1. <a href="#varnish">Varnish</a>
1. <a href="#django">Django</a>
1. <a href="#ready">Ready to go !</a>

<a name="database" />
## Database

The first step to deploy this repository is to correctly install the database.  
To do so edit « install-database.sh » and change the « setup user » at the top of the file.  
After that run « `sudo sh install-database.sh` » from the repository folder.

<a name="utilery" />
## Utilery

To generate vector tiles you neeed utilery so edit « install-utilery.sh » and change the « setup user » at the top of the file.  
When it's done run « `sudo sh install-utilery.sh` » from the repository folder.
After completed the installation you will need to start utilery:
- Add the config for Utilery:
    - Run « `export UTILERY_SETTINGS=%%%/utilery/utilery/config/default.py` » and change %%% with the right directory.
- Run « `%%%/utilery-virtualenv/bin/python %%%/utilery/utilery/serve.py` » and change %%% with the right directory.

<a name="varnish" />
## Varnish

All the generated tiles will be saved in a varnish cache. To install this feature edit « install-varnish.sh » and change the « setup user » at the top of the file.  
Next run « `sudo sh install-varnish.sh` » from the repository folder.

You can now start the varnish cache: run « `sudo service varnish start` »

Because the OpenStreetMap data is allways up to date you need also to remove the ouptated tiles from cache. To do so edit « purge-tiles-diff.sh » and change the « setup user » at the top of the file.  
After that run « `sudo sh purge-tiles-diff.sh` » from the repository folder.

[Optional]
If you want to manualy cache a delimited zone you need to edit cache-tiles.py » and change the « setup user » at the top of the file and run « `sudo sh cache-tiles.py` » from the repository folder.

<a name="django" />
## Django

To display the tiles in a map you need to install Django.  
- Edit « install-django.sh » and change the « setup user » at the top of the file.
- Run « `sudo sh install-django.sh` » from the repository folder.
- Edit composite/settings.py in your django project folder and add « `'map'` » in « `INSTALLED_APPS = []` »
- Edit « views.py » in your Django map application and change all the variables with your actual setup.

When you finish the installation you can lauch the Django server:
- Go to the folder of Django where manage.py is.
- Run « `%%%/utilery-virtualenv/bin/python manage.py runserver %%%` » and change %%% with the right folder and the port you use in views.py

<a name="ready" />
## Ready to go !

You can now open you browser and open « `%%%:%%%` » and change %%% with the host and the port you used for the Django server.

![](http://image.noelshack.com/fichiers/2016/33/1471529147-screenshot-from-2016-08-18-16-05-24.png)
![alt tag](http://image.noelshack.com/fichiers/2016/33/1471529147-screenshot-from-2016-08-18-16-05-24.png)