## Meeting description
 * Attendees: Emmanuel Coquery (ECO), Eric Boix (EBO)
 * Date: 2017 / 03 / 16
 * **Topic**: what about using [Apache Spark](https://en.wikipedia.org/wiki/Apache_Spark) as an abstraction layer for computational models ?

## EBO does some illustration of the [needs](https://github.com/MEPP-team/RICT/blob/master/Doc/Devel/Needs/EarlyNeeds.md) (lots of hand waving and wishful thinking)

Then (the) ECO answers :-)

## How to specify the information model

### Do not contaminate your information model: data inter-operability
The [Information Model](https://en.wikipedia.org/wiki/Information_model) can be specified/expressed with a variety of abstraction levels: 
 * the [conceptual data model](https://en.wikipedia.org/wiki/Conceptual_schema),
 * the [logical data model](https://en.wikipedia.org/wiki/Logical_data_model),
 * the [physical data model](https://en.wikipedia.org/wiki/Physical_data_model).

When designing a data model one should clearly separate those models and make sure **not to contaminate** a higher level with implementation details or with a weekly related concern.

Even at the conceptual data model level, there can be many (conceptual) models for a given object each abstract model carrying in own design bias that might depend on the semantics the model designer wishes to stress (or is aware of) or domain simplifications the model designer might wish to make because e.g. of objectives of usage.
In order to avoid such bias an abstract model design should start from a mathematical description (formalism considered as the most abstract).
For example
 * when having to represent geographic coordinates one has the choice between polar or catesian representations and one should pay a crucial attention on how these notions are derived in the process of refining the data model.
 * assume you abstract a person has having a name and birthdate. If one needs to realize some searches on such data then one might chose between a binary search tree indexes with the names or with the birthdates...
Attention de ne pas polluer son modele de donnees.

### Why UML might not be the best choice to represent an abstract model
When specifying a data model, the data community prefers to use Infoset (reference?) than UML because
 * UML remains very syntactic
 * UML is very object oriented
 * UML does not take into account the usage of the data structure. For example when writing an AST (Abstract Syntax Tree) parser a data structure described with UML will tend to scatter the code within many inherited operators and type of nodes (for which the Visitor design pattern is not a satisfying fix). Conversely [DOM](https://en.wikipedia.org/wiki/Document_Object_Model) methods are well adapted for writing document parsers but they are of little help to understand the data model of DOM.
 * UML is not well suited to describe behavior (e.g. algorithm).
 * UML only allows for binary relationship. Ternary relationships (e.g. the triplet (student, teacher, teaching period) will thus be represented as an objet (which stands at the opposite of the relational model design choice where there are no objects). And one cannot (should not?) add a behavior to an UML ternary relationship.

## What about treatment pipeline ?
The need: 
 * les traitements sont dans des langages hétérogènes (Python, Java, C++...) 
 * je veux executer des traitements en batch 
 * les composer dans des worflow (ecrit à la main si il le faut)
 * en declencher certains depuis l'interface client...

Réponse:
* Talend fait du workflow.
* Spark a un moteur de workflow mais qui n'est pas graphique.

## Concerning Hadoop + Apache Spark 

### Philosophy
One can consider (it is part of the [needs](https://github.com/MEPP-team/RICT/blob/master/Doc/Devel/Needs/EarlyNeeds.md#chalenge-4-from-treatment-data-model-to-data-bindings) to think it that way) that Hadoop/Spark as a mean for abstracting data. In particular a user might wish not to worry about the physical and logical (where the data is and how it is stored). Although it might be convenient at first, at some point of the production process such "implementation details" will present themselves at solid hindrances/obstacles for scaling up.

For example if the algorithm of a treatment is sequential and cannot be parallelized (to be distributed/gridified) then having distributed data won't help. Big data means not only distributing the data but distributing the algorithm as well (under constraint of keeping computations local). This is what map-reduce constrains you to do (a reduce happens on one machine with mostly one cpu).

Another example where abstraction layers won't suffice to  ne serviront pas a masquer l'usage (qui est
different et que je veux en faire).
Cependant l'essentiel des donnes sont aujourd'hui tabulaires.
JSON permet de representer un bout d'arbre mais avec une structure tres
rigide (arbres, avec un nombre non prescrit de branche, mais tres regulier).
Note toto.building.wall[i]
Cela va bien vivre avec des Spark. 

Des donnees tres regulieres (arbre binaire) mais de profondeur arbitraires
sont par contre pas mapable facilement sur du Spark.


Although early optimization is the root of evil, you must still think early enough about the distribution of the data together with the algorithm. At least this efficiency/scale up issue should be articulated with the abstract model (in order to produce the logical model). Because e.g. when collecting the result of the first stage distributed computation one should not kill the network...

### Deployment
 * For a desktop used as an Spark development context (while aiming a cluster deployment): take a "sandbox" (pre-packaged virtual machine)
 * For the real deployment consider a "Hadoop distribution" e.g. [Cloudera](https://en.wikipedia.org/wiki/Cloudera), [HortonWorks](https://hortonworks.com/). Such a distribution packages HDFS (Hadoop File System), Hadoop Map reduce, includes, Hadoop (which includes Spark), notebooks, a galaxy of components... 
 * Such a distribution provides
   - gerer un cluster (avec la reprise d'incident en cas de crash calcul ou perte de donnees i.e. avec de la replication)
   - il faut un ETL pour charger ta donnee
   - repartir la donnée de maniere transparente
   - gerer les difficultés d'interconnection reseau
 * Le job de Spark est d'effectuer des jobs de manière distribuée. Mais avec Spark viennent des facilitateurs.
 * LIRIS can provide hosting in the openstack context (refer to Romain said ECO) with a limited (should not impact on teaching course) amount of disk space. Check also with the INSA side of LIRIS.

### Hadoop learning curve
 * le ticket d'entree pour un tutorial dans la sandbox (30h de cours pour etre degrossi)
 * ces plateformes ne sont pas tout a fait matures (si il faut la version 3.2.5 d'un package particulier alors cela peut etre tres compliqué).
 * il y a un ticket d'entree pour faire des choses qui ont du sens. Par exemple dans le Tutoriel pour faire du Kafka un composant est prepackagé pour un numéro de port un peu exotique et le composant suivant ne le
trouvera pas dans la distribution choisie...

## ETL engines:
 * Talend (execution engine is based on java)
   - base version is free (open source)
   - Enterprise version work on servers (not open source)
 * Le Grand Lyon (allexandro) utilise Kafka avec des exctrateurs dans son ecosysteme Hadoop

Warning: hadoop reunifie que des bases de donnees qui sont toutes tabulaires.
Si dans le paquet y'a du RDF alors l'abstraction ne machera pas.

JDBC fait des access en java sur des bases de donnees relationnelles


La maniere d'acceder a un graphe est tres different de l'acces a un graphe.

La sandvox de base 8G
16Go
virtual box

Il y a une version Docker peut demarer la sandbox HortonWorks.
Sous macOS Docker necessite une machine virtuelle linux.
Hyperkit est installé par DOcker sous macos.

