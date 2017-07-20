## Design notes of [need 17](https://github.com/MEPP-team/RICT/blob/master/Doc/Devel/Needs/Need017.md)

We chose to contribute to 3dtiles standard because it:
 - is a promising emerging standard for streaming 3d urban data over the web  
 - has a strong community a
 - is efficient  
 - is implemented in iTowns (and our solution is based on iTowns framework for now).
 - is also used by Cesium.

The workflow is described [here](https://github.com/MEPP-team/RICT/blob/master/Doc/Devel/Needs/Need021.md#notes). This design note answers parts 3 to 5 of this workflow that goes: 

````
3. the 3Dtiles-server forwards the request to a 3DBCity server
4. the 3DBCity server replies with a collection of a cityobjects 
   to the 3Dtiles-server
5. 3Dtiles-server packages the answer into a b3dm object that it 
   handles over to the iTowns framework
````

Note: The client (iTowns) only knows the hierarchy of the tiles and when it needs to display a region, it gets the geometries of the tiles that are in this region.

Each cityGML object natively has a `creationDate` and a `terminationDate` attribute as shown illustrated on the following diagram extracted from CityGML 2.0 documentation):
![](Pictures/CityGMLCore.png)

We have two choices to use this temporal information:

1. The first choice

We leave this information in the database. When the client wants to display a region at a date d, it asks to the server the tiles in this region at this date d and also sends the actual display date (0 if not applicable). The server computes the new city objects at this date d compared to the actual date of display and send them to the client. There is a problem for the city objects that should not be displayed anymore (how to know that we shouldn’t display them?). We could send this information to the client in addition to the new city objects.

2. The second choice

We propose a 4D evolution of 3D-tiles (4D-tiles ?) : 3D-tiles + temporal. Each tile has then a bounding volume and a temporal interval of existence (corresponding to creationDate and terminationDate). We then need to change the way tilesets are constructed for considering the temporal information. Indeed, if we don't, we might have tiles with objects close to each other in the spatial dimension but existing on very disparate time periods. On the client side, we will choose if a tile is displayed not only based on its 3D bounding volume but also on its temporal existence. If a tile is displayed at a date d but a city object in the tile doesn't exist at this date d, then we will use culling process to not display this city object (kind of a temporal culling by city object).

We choose solution 2.

The workflow is detailed here:

![](Pictures/Workflow_For_Temporal_Server_Side.png)

Currently, we know the valid period of each tile. This period begins at the earliest starting date among the city objects in the tile and end at the latest ending date among these. It might be possible that some objects don't exist at a certain date for which a tile is diplayed ( because the date is in the valid period of the tile but not in the valid period of the object).
The problem is that with the method proposed above, we don't know the valid period of a city object on the client side. For that, we propose the following method:
  
Currently, in the gltf file each geometry has an id named: batch_id. In the b3dm header there is metadata associated to each batch_id, we use these metadata to add the temporal information to the geometries.
In the client, we use these temporal information to know if a city object should be displayed or not. This comparison process is done in the shaders.

The explication of tile and b3dm:
![](Pictures/B3dmExplication.png)