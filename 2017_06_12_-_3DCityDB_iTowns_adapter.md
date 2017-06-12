Attendees: VJA, EBO

## What is the process to handle building-server adapted version
 * We need to adapt the [database installation process](https://github.com/MEPP-team/RICT/blob/master/Install.md#data-base-add-bounding-box-data-to-database-jga-specific--install-the-http-server) as provided by Oslandia in order for the database "behind 3DCityDB" to be itwons ready.
 * This will require adapting/extending [Oslandia's building server](https://github.com/Oslandia/building-server.git) code. In the github logic this means forking `Oslandia/building-server.git`. 
 * This fork should live at the organization level (of the VCity or RICT project). Since this is public we must create a new public organisation.
 * Ask GGE whether this is the way to go and what should be the organization name ?
 * GGE: since this is public stick with using MEPP-team for the time being.

## Concerning the bounding boxes
 * GGE: CityGML provides bounding boxes. Running building-server.pys might thus be both a loss of time (deploying building-server.py) and of space (creating an additional table in the database). If one works on a 3DCityDB build database (that will naturally be fed with CityGML data and thus providing the bounding boxes), adapting a 3DCityDB database to Itowns might only require to change the flask adapter !
 * VJA/EBO: we must ask JGA if this would be possible and how to do it. 