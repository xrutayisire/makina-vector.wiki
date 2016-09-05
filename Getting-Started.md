## Contents

1. <a href="#database">Database</a>
1. <a href="#utilery">Utilery</a>
1. <a href="#varnish">Varnish</a>
1. <a href="#django">Django</a>
1. <a href="#ready">Ready to go !</a>

<a name="database" />
## Database

The first step to deploy this repository is to correctly install the database.  
- Edit « install-database.sh » and change the « setup user » at the top of the file.  
- After that, run « `sudo sh install-database.sh` » from the repository folder.

<a name="utilery" />
## Utilery

To generate vector tiles you need utilery.
- Edit « install-utilery.sh » and change the « setup user » at the top of the file.  
- When it's done run « `sudo sh install-utilery.sh` » from the repository folder.

**[Optional]:**

To check if utilery service is installed and active:
- Run « `sudo systemctl status utilery.service` ».

You can restart or stop utilery with theses commands:
- « `sudo systemctl restart utilery.service` ».
- « `sudo systemctl stop utilery.service` ».

<a name="varnish" />
## Varnish

All the generated tiles will be saved in a varnish cache. 
- To install this feature edit « install-varnish.sh » and change the « setup user » at the top of the file.  
- Next run « `sudo sh install-varnish.sh` » from the repository folder.

**[Optional]:**

To check if varnish service is installed and active:
- Run « `sudo systemctl status varnish.service` ».

You can restart or stop varnish with theses commands:
- « `sudo systemctl restart varnish.service` ».
- « `sudo systemctl stop varnish.service` ».
 
If you want to manually cache a delimited zone you can:
- Edit « ./varnish/cache-tiles.py » and change the « setup user » at the top of the file.
- Run « `sudo %DIRECTORY%/varnish-virtualenv/bin/python ./varnish/cache-tiles.py` » from the repository folder and change %DIRECTORY% with the directory where varnish-virtualenv folder is.

<a name="django" />
## Django

To display the tiles in a map you need to install Django.
- Edit « install-django.sh » and change the « setup user » at the top of the file.
- Run « `sudo sh install-django.sh` » from the repository folder.

**[Optional]:**

To check if Django (nginx service) is installed and active:
- Run « `sudo systemctl status nginx.service` ».

You can restart or stop nginx with theses commands:
- « `sudo systemctl restart nginx.service` ».
- « `sudo systemctl stop nginx.service` ».

To check if Django (gunicorn service) is installed and active:
- Run « `sudo systemctl status gunicorn.service` ».

You can restart or stop gunicorn with theses commands:
- « `sudo systemctl restart gunicorn.service` ».
- « `sudo systemctl stop gunicorn.service` ».

<a name="ready" />
## Ready to go !

You can now open you browser and open « `%HOST%:%PORT%` » and change %HOST% with the host and %PORT% with the port you used for the Django server.

![](http://image.noelshack.com/fichiers/2016/33/1471529147-screenshot-from-2016-08-18-16-05-24.png)
