## On debian
Tested on Ubuntu 14.04.3 (`lsb_release -a` yields `Ubuntu 14.04.3 LTS, Release 14.04, Codename trusty` and `more /etc/debian_version` yields `jessie/sid`) 
 * Chapter 3.1.1 p. 93: **install PostgreSQL 9.1 or higher and PostGIS 2.0 or higher**
   ````
   (bash)$ sudo apt-get install postgresql-9.3-postgis-2.1
   ```   
 * Chapter 3.2.2 P. 100, Step 1: **create an empty PostgreSQL database**
   We follow [debian PostgreSql tutorial](https://wiki.debian.org/PostgreSql): 
   ````
   (root)$ sudo adduser citydb_user               # that is at OS level
           ...
   (root)$ sudo su postgres
   (postgres)$ createuser citydb_user             # this account (same name as above) is at PostGreSql level  
   (postgres)$ createdb -O citydb_user citydb_v3  # creates a new citydb_v3 database
   (postgres)$ exit
   ````
## References
 * The following install notes are a derivation of [https://github.com/MEPP-team/VCity/wiki/3DCityDB_2017_03_07.md](those previous notes).
 * Chapter 3 p. 93 of [3DCityDB reference manual](http://www.3dcitydb.org/3dcitydb/fileadmin/downloaddata/3DCityDB_Documentation_v3.3.pdf) describe the install notes. 