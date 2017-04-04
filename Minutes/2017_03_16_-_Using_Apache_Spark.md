## Meeting description
 * Attendees: Emmanuel Coquery, Eric Boix
 * Date: 2017 / 03 / 16
 * **Topic**: what about using [Apache Spark](https://en.wikipedia.org/wiki/Apache_Spark) as an abstraction layer for computational models ?

## Fuzzy description of the needs
Consider an organization developing Computational Models (CM aka Filter) working on city related data. Such an organization is facing different challenges:

### Challenge 1: how to define and use a [**CM type signature**](https://en.wikipedia.org/wiki/Type_signature)
A given CM (Computational Model aka Filter) needs a data context in order to be executed: it requires/relies/assumes that the data it will be provided with at execution time will fulfill/respect/provide some data structures (distinct for both input and output). 
Those needs are a characteristic of the considered CM and each CM should be conceived has requiring its own specific input and output Data Models (DMs).
When the CM will be executed the CM will concretely access some Data Repository (DR) at which point the data model interface between the DM of the CM should better match with the DM of the DR. The challenge is then: **through which description/mechanism does one assert (statically or dynamically) the alignment/fitting of the CM and DR models ?** In other terms how to describe and use the [**CM type signature**](https://en.wikipedia.org/wiki/Type_signature) ?

Notes:
 * This problem arises when moving away from the rigid but classic databases context (for which the logical schema guaranties the existence of attributes or relationships) to data contexts that are more abstract (like [Hadoop](http://hadoop.apache.org/), [Apache Spark](http://spark.apache.org/) of [Flink](https://flink.apache.org/)). The freedom offered by those loose environment impose to assert some preconditions (assert the existence of some attributes for an object) at treatment execution time (think of some equivalent of C++ concept checking but for the data structure).
   
### Challenge 2: abstracting the CM/DR IO interface (API)
The CM type signature says nothing about (doesn't require) the implementation details of the CM (e.g. in C/C++ think of the the distinction between the [function prototype](https://en.wikipedia.org/wiki/Function_prototype) and the function definition/body). 
Yet, a concrete CM implementation not only relies on its input/output data models but it also relies on the behavior ([accesors/mutators](https://en.wikipedia.org/wiki/Mutator_method)) as well as data structure means for traversal/walk (e.g. [graph traversal](https://en.wikipedia.org/wiki/Graph_traversal) or [tree traversal](https://en.wikipedia.org/wiki/Tree_traversal)). 
Additionally this says nothing of possible behaviors attached/associated with such data models: 
 * the behavior associated to the data structure when one does numerical simulations  
 * or more simply of behavioral decoration (e.g. with the [visitor technique](https://en.wikipedia.org/wiki/Visitor_pattern)). 
   
The concern of the CM producer is to **interface, through some data access API, with the data at an abstraction level that enables code recycling**. For example it shouldn't be the CM provider concern:
 * to deal with the data repository specifics/details belonging to data logical or even physical model
 * to hardwire in the CM code some given database query language requests (e.g. `SQL` and/or "spatial SQL"). 

### Challenge 3: how to evolve/extend the data server data model  
CityGML last specification is now defined as an abstract model in the form of an UML based description as opposed to previous specifications that were given as XML Schema (XSD)  based concrete form. 
Additionally CityGML accepts information model "extensions" (called ADE e.g. [Energy_ADE](http://www.citygmlwiki.org/index.php/CityGML_Energy_ADE)) themselves described in their abstract or concrete forms.

**When working (defining or producing data) with such ADE's what are the modular methods and tools to be used in order to maintain such an extensible data repository ?**  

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



La generation de code est une occasion de venir melanger des modeles.

Aller voir les mixing

Question: assemblage (pipeline) de briques de traitement (eventuellement
  avec des ou chaque modele dans le
    langage qui te plait

Cloudera, HortonWorks: distribution Hadoop (ce qui inclut Spark)
 qui est plus que HDFS (Hadoop FIle system) et Hadoop Map reduce,
 avec des notebook et toute une galaxie de composant.
Pour un mono post on prend une sandbox (machine virtuelle pres packagee)
dont l'objectif est le developpement pour passer sur du cluster.

Moteurs d'ETL:
 * Talend (execution engine is based on java)
   - base version is free (open source)
   - Entrprise version work on servers (not open source)
 * 

Talend fait du workflow.
MyExperiment.

Spark est un moteur de workflow qui n'est pas graphique.

Je veux :
 * executer des traitements


ON peut voir Hadoop comme une abstraction des donnees. Cependant il faut
faire attention pour le passage a l'echelle lorsque les donnees sont distribuees. If I have an algorithm that is not distributable then having distributed data
won't help. Big data means distributing the algorithm for them to be local. 
This is what map-reduce constrains you to do (a reduce happens on one machine
with mostly one cpu).
ONe must thus think at first the distribution of the data together with the
alroithm. When collecting the result of the first stage distributed computation
one should not kill the network.

On veut une distribution Hadoop avec eventuellement Spark:
 - gerer un cluster (avec la reprise d'incident en cas de crash calcul ou
   perte de donnees i.e. avec de la replication)
 - il faut un ETL pour charger ta donnee
 - reaprtir la donne de matiere transparente
 - gerer la merde des interconnection reseau

Le GL (allexandro) utilise Kafka avec des exctrateurs dans son ecosysteme 
Hadoop. On ne doit pas se preoccuper d'ou les donnees sont stockees

Attention:
 - le ticket d'entree dans la sandbox (30h de cours pour etre degrossi)
 - ces plateformes ne sont pas tout a fait matures (si il faut la version
   3.2.5 d'un package particulier alors cela peut etre tres compliqué).
 - il y a un ticket d'entree pour faire des choses qui ont du sens.
 
Exmple dans le Tutoriel pour faire du Kafka un composant est prepackagé 
pour un numéro de port un peu exotique et le composant suivant ne le
trouvera pas dans la distrib choisie...

Warning: hadoop reunifie que des bases de donnees qui sont toutes tabulaires.
Si dans le paquet y'a du RDF alors l'abstraction ne machera pas.

JDBC fait des access en java sur des bases de donnees relationnelles

Le job de sparc est d'effectuer des jobs distribuer. Mais avec Spark viennent
des facilitateurs.

La maniere d'acceder a un graphe est tres different de l'acces a un graphe.
Les couches d'abstraction ne serviront pas a masquer l'usage (qui est
different et que je veux en faire).
Cependant l'essentiel des donnes sont aujourd'hui tabulaires.
JSON permet de representer un bout d'arbre mais avec une structure tres
rigide (arbres, avec un nombre non prescrit de branche, mais tres regulier).
Note toto.building.wall[i]
Cela va bien vivre avec des Spark. 

Des donnees tres regulieres (arbre binaire) mais de profondeur arbitraires
sont par contre pas mapable facilement sur du Spark.

La sandvox de base 8G
16Go
virtual box

Il y a une version Docker peut demarer la sandbox HortonWorks.
Sous macOS Docker necessite une machine virtuelle linux.
Hyperkit est installé par DOcker sous macos.

LIRIS peu fournir un contexte dans l'openstack (voir Romain)
Il existe aussi des choses a l'INSA.
