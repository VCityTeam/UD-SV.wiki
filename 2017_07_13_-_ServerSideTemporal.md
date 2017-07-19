## Design notes of [this issue](https://github.com/MEPP-team/RICT/issues/16)

We chose to contribute to 3dtiles standard because it is an emerging standard for streaming 3d urban data to the web which has a strong community and provides good results. Plus, its management is implemented in iTowns and our solution is based on iTowns framework for now. (it is also used by Cesium by the way).

The workflow is described [here](https://github.com/MEPP-team/RICT/blob/master/Doc/Devel/Needs/Need021.md#notes). This design note answers parts 3 to 5: 

````
3. the 3Dtiles-server forwards the request to a 3DBCity server
4. the 3DBCity server replies with a collection of a cityobjects to the 3Dtiles-server
5. 3Dtiles-server packages the answer into a b3dm object that it handles over to the iTowns framework
````

Note: The client (iTowns) only knows the hierarchy of the tiles and when it needs to display a region, it gets the geometries of the tiles that are in this region.

Each city object has a creationDate and a terminationDate (refer to the following schema extracted from CityGML 2.0 documentation):

![](Pictures/CityGMLCore.png)

We have two choices to use this temporal information:

1. The first choice

We leave this information in the database. When the client wants to display a region at a date d, it asks to the server the tiles in this region at this date d and also sends the actual display date (0 if not applicable). The server computes the new city objects at this date d compared to the actual date of display and send them to the client. There is a problem for the city objects that should not be displayed anymore (how to know that we shouldn’t display them?). We could send this information to the client in addition to the new city objects.

2. The second choice

We propose a 4D evolution of 3D-tiles (4D-tiles ?) : 3D-tiles + temporal. Each tile has then a bounding volume and a temporal interval of existence (corresponding to creationDate and terminationDate). We then need to change the way tilesets are constructed for considering the temporal information. Indeed, if we don't, we might have tiles with objects close to each other in the spatial dimension but existing on very disparate time periods. On the client side, we will choose if a tile is displayed not only based on its 3D bounding volume but also on its temporal existence. If a tile is displayed at a date d but a city object in the tile doesn't exist at this date d, then we will use culling process to no display this city object (kind of a temporal culling by city object).

Regarding the culling process: 
 
For know to display the building we put the temporal in the header of b3dm.
We have actually a batch_id in gltf and b3dm, it's an identify for each building or part of them. We add an information, the temporal, to the b3dm and we compare both information (the batch_id and the temporal) to know what date is associated which building. 

So in the client we have the global temporally and the local temporally, the global is the date chosen by user and the local it's the information in b3dm associate the temporal to the building.
With the client's shader, we can know if the building is display or not. (for example if the global date is 1940 and the local date is 1950 - 2000 the building is not displayed.)

The workflow is detailed here:

![](Pictures/Workflow_For_Temporal_Server_Side.png)

We choose solution 2.
