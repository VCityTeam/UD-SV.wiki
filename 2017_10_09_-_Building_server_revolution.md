Reasons for change:
 - easier to deploy (no need for a server)
 - simplify the architecture:
    * BDSV1 (first version) that will be simplified and placed in BS-Py3DTiles as a module to demonstrate how to build a tileset for a simple application that uses only files for storage (as opposed to DB). Note that dynamic aspects (adding a building or removing a building) won't be ported (will be lost) 
    * BDSV2 (evolution de BDSV1) that will re-use only the Py3DTiles layer and provide advanced features and be based on using DB. Note that the processDB part will end up in a separate repository.

 * EBO: what should VJA follow ? BD-Py3DTiles or BDSV2 ? (think of blending the features of BDSV2 with VJA's temporality)
   - JGA: VJA has a PostGIS server (as build with 3DCityDB). 3DUse has services that will offer services:
     * build-3DTiles without temporality: extract the geometries to a file, and simply call BS-Py3DTiles
     * build-3DTiles with temporality: same process but add temporality by forking BS-Py3DTiles to a BS-Py3DTiles-temporal. This fork is required because Py3Dtiles is not temporality aware.
   - VJA: could we adapt the migration for BDSV1 to BS-Py3DTiles in order to minimize code replication with BS-Py3DTiles-temporal ?
      - JGA: yes
   - VJA: dynamic aspects (adding a building or removing a building) that were already dealt with in BDSV1 will be lost if we use BS-Py3DTiles.
      - JGA: indeed. But is this really a required feature for FabPat.
   - VJA: what about building attributes ?
      - JGA: this can a separate service offered by 3DUSE that can interrogate the original DB with the building ID. 
 * JGA-VJA: there is no hope to reunite (merge) BS-Py3DTiles-temporal and BDVS2 because 

 * EBO: how to factorize code between Py3DTiles-temporal and BS-Py3DTiles-temporal ?
   - VJA: 
      * ProcessDB would need to be broken down in sub-functions. This would require JGA expertise and validation. For example processDB will need extra-arguments to deal with time (b
      * CreateGraph will change but Create_3D-tiles won't.  
      * GetTileSet.Json doesn't need changes
      * GetTiles.b3Dm a priori doesn't need to change (expect that the temporal will be in the semantic part). When the JS client recieves data is analyses the tags and adapts its behavior accordingly (which will require ITowns server)