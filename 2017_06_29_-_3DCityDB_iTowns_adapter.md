Attendees: EBO, VJA

## Server Workflow

After discussion with JGA, the actual workflow goes:

* First step: Tiles preparation and computation of their bounding boxes
  *  Running `building-server-processdb.py` fetches the geometries from the database, assign geometries to the tiles (the number of geometries assigned to the tiles depends on the value of `featurespertile` in `conf/building.yml` .
  * JGA's database model before running the script is:

       ![](Pictures/database_JGA_v1.png)

  * After running the script:

       ![](Pictures/database_JGA_v2.png)

## Adapt building server to fetch data from 3DCityDB and to visualize it in iTowns

This is the "Plan B" referred [here](https://github.com/MEPP-team/RICT/wiki/2017_06_12_-_3DCityDB_iTowns_adapter).

Open Questions:

  * Why do we have to define the extent in conf/building.yml. Why not do it directly in the code on the server ?
  * Where is located the semantic hierarchy in 3DCityDB ? 

Discoveries:
  * BoundarySurfaces are grouped in one table named `thematic_surface`