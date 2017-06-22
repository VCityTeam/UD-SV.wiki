![](Pictures/2017_06_Architecture_prospective.jpg)
 * Tatjana Kuzner (TKU) uses Enterprise Architect with an MDA approach to [generate ADE byproducts](https://www.safe.com/webinars/how-to-easily-read-and-write-citygml-data-using-fme/) to:
   - design an UML of an ADE (serialized as an `.EAP` project but apparently not as an `.XMI`)
   - generate [an XSD](https://github.com/TatjanaKutzner/CityGML-UtilityNetwork-ADE/tree/master/XSD) with the help of [ShapeChange](https://github.com/ShapeChange/ShapeChange) (and thus going through an [ShapeChange intermediate representation](https://github.com/TatjanaKutzner/CityGML-UtilityNetwork-ADE/tree/master/ShapeChange))  
   - generate [FME](https://www.safe.com/webinars/how-to-easily-read-and-write-citygml-data-using-fme/) writers (see also [FME documentation](https://www.safe.com/webinars/how-to-easily-read-and-write-citygml-data-using-fme/)
 * JSA/EBO: we must try out to walk all the above paths as well as
   - generating C++ data binders (with ProtoBuff ?)
   - generating a REST API acting as a database (build e.g. with 3DCityDB DDL) front end 

## Attendees
GGE, VJA, JSA, EBO