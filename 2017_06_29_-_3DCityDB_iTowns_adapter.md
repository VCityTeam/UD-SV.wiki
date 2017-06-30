Attendees: EBO, VJA

## Server Workflow

After discussion with JGA, the actual workflow goes:

* First step: Tiles preparation and computation of their bounding boxes
  *  Running `building-server-processdb.py` fetches the geometries from the database, assign geometries to the tiles (the number of geometries assigned to the tiles depends on the value of `featurespertile` in `conf/building.yml` .
  * The database model evolves like this when running the script:





## Adapt building server to fetch data from 3DCityDB and to visualize it in iTowns



https://github.com/MEPP-team/RICT/wiki/2017_06_12_-_3DCityDB_iTowns_adapter

Why do we have to define the extend in conf/building.yml. Why not do it directly in the code on the server ?