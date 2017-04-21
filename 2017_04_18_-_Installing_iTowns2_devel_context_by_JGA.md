Attendees: JGA, EBO

# TODO LIST
 * EBO?: Document (ask FPE) where to find the resulting data file LYON_6EME_BATI_2012_SplitBuildings.gml ?
 * EBO: understand the relationship between uSWGI and flask ?

# Architecture notes:
![Sketchy iTowns usage/developing  context](https://github.com/MEPP-team/RICT/blob/master/Doc/Devel/Needs/Architecture/Diagrams/OslandiaiTown2Context.png)
 * The `citygml2PSQL.py` and `building_server_processdb.py` both update a database. Yet note that the usage of `citygml2PSQL.py` is at the command line level (its input is a file and it uses a [shell based pipe](https://en.wikipedia.org/wiki/Pipeline_(Unix) mechanism) and is hence offline) whereas `building_server_processdb.py` is at the SQL protocol level (hence online or networked). 


 * For those who want to learn how to used a fishing rod: where is the documentation of the process producing the "enhanced" CityGML data files "LYON_6EME_BATI_2012_SplitBuildings.gml" (that is uploaded to the data base) ?
   - Ask FPE for the script that does the splitting. Mais l'open data de lyon va le faire !

 * Where do the terrain tiles come from ? (this is to be opposed to the buildings that come from the data base)
   - il viennent du grand lyon

 * 3DTiles is a exchange format made by the Cesium team (i.e. AGI). How does this fit with iTowns that is a competitor of Cesium ?
   
 * Same question for UDV data !
   - demander a FPE
  
# Install notes for OSX users

### Install pre-requisite tools
 * The data base packages 
   - `brew install postgis` (that will pull postGRE)
 * Python tools
   - `brew install python3` (**Important notice**: in the following some scripts do work with python2.7 but some other scripts require python3...)
   - `unset PYTHONPATH && pip3 install virtualenv`
   - `pip install lxml` might be required

### Initialize and prepare the Data Base
 * `initdb /usr/local/var/postgres -E utf8`
 * `postgres -D /usr/local/var/postgres` (for launching a server)
 * createdb bozo
 * 
    ```` 
    psql bozo
    - bozo=# create extension postgis;
    - bozo=# create table lyon(gid serial primary key, geom GEOMETRY('POLYHEDRALSURFACEZ', 3946));
    - bozo=# create user myuser with password 'password';
    - bozo=# alter user myuser with superuser;
    - bozo=# \q`  (or use CTRL d equivalently)
    ````

### Upload CityGML data to data base
 * The original source for the CityGML based description of the building geometries is the Grand Lyon open data. For the time being (Q1 2017) this data doesn't separate the geometries of buildings. This is why FPE did a building split treatment (based on VCity) resulting in the `LYON_6EME_BATI_2012_SplitBuildings.gml` file (manually handled over by JGA).
 * `git clone https://github.com/Oslandia/citygml2pgsql` 
 * `./citygml2pgsql.py -l LYON_6EME_BATI_2012_SplitBuildings.gml`
 * `python ./citygml2pgsql.py "LYON_6EME_BATI_2012_SplitBuildings.gml" 2 3946 geom lyon |  psql bozo`
 * Assert there is some content in the DB

    `psql bozo` and `bozo=# select count(*) from lyon;`

### Add bounding box data to database (JGA specific)
JGA specific quad-tree based display uses a hierarchy of bounding boxes. 
It seems to use the same configuration file as flask (see below).
 * Extract the domain size from db with `bozo=# select ST_extent(geom) from lyon;`
 * Edit configuration file `Bozo/building-server/conf/building.yml`:
   - ...
 * The command
   `python building-server-processdb.py conf/building.yml lyon`
will compute the bounding boxes out of the content of the pointed table within the concerned database and push the resulting hierarchy of bounding box data to a corresponding new table (named with a trailing `_bbox`) within that database.
 * Note: the `conf/bulding.yml` configuration file mentions flask entries (and is also used to configure flask). Yet the `building-server-processdb.py` script only uses this file to retrieve the database access information and doesn't make any usage of flask. This lack of separation of concerns for the configuration files is an historical side effect...

## Install the http server
 * The http server is based on [flask](http://flask.pocoo.org/). Note: the http server could also be configured to be Apache server.
 * We follow the install lines of [Oslandia's 3D tiles](https://github.com/Oslandia/building-server/tree/3d-tiles)
 * `git clone https://github.com/Oslandia/building-server.git`
 * `cd building-server/`
 * `git checkout 3d-tiles` (the "correct" branch is not the master) 
 * Deploy a Python [virtual environment](http://python-guide-pt-br.readthedocs.io/en/latest/dev/virtualenvs/):
   ````
     virtualenv -p /usr/local/Cellar/python3/3.6.1/bin/python3 venv
     . venv/bin/activate
     pip install --upgrade setuptools
     pip install -e .
     pip install uwsgi
   ````

### Launch the [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) server 
 * Edit bulding.uwsgi.yml (refer to result)
   - Shell: `uwsgi --yml conf/building.uwsgi.yml --http-socket :9090`
   - Assert that resulting REST server is operational by opening e.g. `http://localhost:9090/#!/default/get_api_get_geometry`
 * Developer notes:
   - http gateway code is in
     [App.py](https://github.com/Oslandia/building-server/blob/3d-tiles/building_server/app.py)
   - Conversion SQL to client content is defined in [database.py](https://github.com/Oslandia/building-server/blob/3d-tiles/building_server/database.py)

### Launch a local iTowns server
````
cd <somewhere>
git clone https://github.com/iTowns/itowns2.git
cd itowns2
npm install
````
Now either open `itowns2/index.html` file with your browser or alternatively run `npm start` and open `http://localhost:8080/examples/planar.html` with your browser.

# For Ubuntu users

## Install the Data Base
 * The infrastructure:
   - `sudo apt-get install postgis` (that will pull postGRE)
   - `sudo apt-get install python3` (note: python2.7 is also required)
 * `initdb /usr/local/var/postgres -E utf8` FIXME VJA: voir avec JGA
 * `sudo service postgresql start` (for launching a server)
 * createdb bozo
 * psql bozo
   - bozo=# create extension postgis;
   - bozo=# create table lyon(gid serial primary key, geom GEOMETRY('POLYHEDRALSURFACEZ', 3946));
   - bozo=# create user myuser with password 'password';
   - bozo=# alter user myuser with superuser;
   - bozo=# \q (to quit)

### Concerning Python:
 * `sudo apt-get install python-pip`
 * `unset PYTHONPATH && pip3 install virtualenv`
 * `pip install lxml` might be required

## Upload data
 * The data file given by JGA `LYON_6EME_BATI_2012_SplitBuildings.gml originally comes from Grand Lyon OpenData (with some Frédéric Pédrinis "enhancements")
 * `git clone https://github.com/Oslandia/citygml2pgsql` 
 * `./citygml2pgsql.py -l LYON_6EME_BATI_2012_SplitBuildings.gml`
 * `python ./citygml2pgsql.py "LYON_6EME_BATI_2012_SplitBuildings.gml" 2 3946 geom lyon |  psql bozo`
 * Assert there is some content in the DB
    `psql bozo` and `bozo=# select count(*) from lyon;`

## Install the http server
 * We follow the install lines of [Oslandia's 3D tiles](https://github.com/Oslandia/building-server/tree/3d-tiles)
 * `git clone https://github.com/Oslandia/building-server.git`
 * `cd building-server`
 * `git checkout 3d-tiles` (the "correct" branch is not the master) 
 * `virtualenv venv`
 * `. venv/bin/activate`
 * `pip install --upgrade setuptools`
 * `pip install -e .`

### Configure the flask server
 * Extract the domain size from db with `bozo=# select ST_extent(geom) from lyon;`
 * Edit Flask configuration file `Bozo/building-server/conf/building.yml`:
   - ...
 * Assert the [REST API|https://en.wikipedia.org/wiki/Representational_state_transfer] is effective by opening `http://localhost:8080`

### Prepare the data for a quad-tree display (JGA specific)
 * `python building-server-processdb.py conf/building.yml lyon`
 * Notes:
   - http gateway code is in
     [App.py|https://github.com/Oslandia/building-server/blob/3d-tiles/building_server/app.py]
   - Conversion SQL to client content is defined in [database.py|https://github.com/Oslandia/building-server/blob/3d-tiles/building_server/database.py]

### Launch the server side (http server)
 * Edit bulding.uwsgi.yml (refer to result)
   - Shell: `uwsgi --yml conf/building.uwsgi.yml --http-socket :9090`
 * Assert all is well by opening `http://localhost:8080/examples/planar.html`