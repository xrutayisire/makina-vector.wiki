## Contents

1. <a href="#database">Database</a>
1. <a href="#utilery">Utilery</a>
1. <a href="#varnish">Varnish</a>
1. <a href="#django">Django</a>

<a name="database" />
## Database

- install-database.sh
  - import-initial.sh
    - mapping.yml
  - import-external.sh
  - sql.sh
    - function.sql
    - table.sql
    - generate-trigger-I-U.sql
    - generate-trigger-D.sql
  - import-diff.sh
    - majdb.sh

<a name="utilery" />
## Utilery

- install-utilery.sh
  - queries.yml
  - new-querie.yml
  - tiles-diff.sh
    - purge-diff.py
    - clean-diff.py

<a name="varnish" />
## Varnish

- install-varnish.sh
- purge-tiles-diff.sh
- cache-tiles.py

<a name="django" />
## Django

- install-django.sh
  - setttings.py
  - composite/urls.py
  - views.py
  - map/urls.py 
  - javascript
    - map.js
    - menu.js
    - style.js
    - modal-ajax.js
    - input-custom.js
  - css
    - map.css
  - index.html
  - style
    - style.json
    - multiple-style.json
    - new-style.json