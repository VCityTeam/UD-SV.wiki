## Design notes of [this issue](https://github.com/MEPP-team/RICT/issues/16)

We chose to contribute to 3dtiles standard because it is an emerging standard for streaming 3d urban data to the web which has a strong community and provides good results. Plus, its management is implemented in iTowns and our solution is based on iTowns framework for now. (it is also used by Cesium by the way).

The workflow is described [here](https://github.com/MEPP-team/RICT/blob/master/Doc/Devel/Needs/Need021.md#notes). This design note answers parts 3 to 5: 

````
3. the 3Dtiles-server forwards the request to a DBCity server
4. the DBCity server replies with a collection of a cityobjects to the 3Dtiles-server
5. 3Dtiles-server packages the answer into a b3dm object that it handles over to the iTowns framework
````

We have two choices to add temporal information to the original tileset: either we add a temporal information to each tile (so the temporal information is added to 3d-tiles standard) or we can add temporal information to each geometry by adding it into each b3dm file.

We chose to add to add it to the b3dm file because:
 * this allows to have one temporal information per polygon

The workflow is detailed here:

![](Pictures/Workflow_For_Temporal_Server_Side.png)

