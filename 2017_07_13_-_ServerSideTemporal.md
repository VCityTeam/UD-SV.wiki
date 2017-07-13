## Design notes of [this issue](https://github.com/MEPP-team/RICT/issues/16)

* The workflow is described [here](https://github.com/MEPP-team/RICT/blob/master/Doc/Devel/Needs/Need021.md#notes). This design note answers parts 3 to 5: 

````
3. the 3Dtiles-server forwards the request to a DBCity server
4. the DBCity server replies with a collection of a cityobjects to the 3Dtiles-server
5. 3Dtiles-server packages the answer into a b3dm object that it handles over to the iTowns framework
````

![](Pictures/Workflow_For_Temporal_Server_Side.png)


