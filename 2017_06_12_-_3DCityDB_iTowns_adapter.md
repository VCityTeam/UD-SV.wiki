Attendees: VJA, EBO

## What is the process to handle building-server adapted version
 * We need to adapt the [database installation process](https://github.com/MEPP-team/RICT/blob/master/Install.md#data-base-add-bounding-box-data-to-database-jga-specific--install-the-http-server) as provided by Oslandia in order for the database "behind 3DCityDB" to be itwons ready.
 * This will require adapting/extending [Oslandia's building server](https://github.com/Oslandia/building-server.git) code. In the github logic this means forking `Oslandia/building-server.git`. 
 * This fork should live at the organization level (of the VCity or RICT project). Since this is public we must create a new public organisation.
 * Ask GGE whether this is the way to go and what should be the organization name ?
 * GGE: since this is public stick with using MEPP-team for the time being.
 * It seems that building-server can access the database through sql network queries (to be asserted). Thus the process goes:
    - Prepare context 
       * (just once) fork into the organization (say myOrg) [Oslandia's building server](https://github.com/Oslandia/building-server.git)
      * (as many times as devel environments are needed) on the vm server (the host of the postgre database) by duplicating, at the postgre level, the citydb_demo database (that must remain stable) into citydb_dev or citydb_my-devel-name      
    - working cycle
      * fork/clone the myOrg/building-server git repository within your favorite devel environment (desktop or team vm server)
      * patch your code
      * run the patched building-server against a myServer:citydb_dev database (over the net)
      * commit your successful patch

## Configuring building-server notes
 * The database structure (which is a sub-set of 3DCityDB structure) related to a building [as store in our 3DCityDB database](https://github.com/MEPP-team/VCity/wiki/3DCityDB_2017_03_07.md#relevant-tables)
 * Retrieving the [global extent](https://github.com/MEPP-team/RICT/wiki/2017_04_18_-_Installing_iTowns2_devel_context_by_JGA#data-base-add-bounding-box-data-to-database-jga-specific):
   - We match all objects with `Building` in their classname
     ```` 
     select ST_extent(geometry) from surface_geometry where cityobject_id IN (
        select id from cityobject where objectclass_id IN (
           select id from objectclass where classname LIKE '%Building%'));
     ````
   - Note: in order to know the type of CityObject stored in the 3DCityDB database
     ````
     select classname from objectclass where id IN ( select objectclass_id from cityobject );
     ````
 * Retrieving the `srs` from the base: `select * from database_srs;` 

## Concerning the bounding boxes
 * GGE: CityGML provides bounding boxes. Running building-server.pys might thus be both a loss of time (deploying building-server.py) and of space (creating an additional table in the database). If one works on a 3DCityDB build database (that will naturally be fed with CityGML data and thus providing the bounding boxes), adapting a 3DCityDB database to Itowns might only require to change the flask adapter !
 * VJA/EBO: we must ask JGA if this would be possible and how to do it. 