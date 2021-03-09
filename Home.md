Protégé’s plug-in architecture can be adapted to build both simple and complex ontology-based applications. It provides a graphic user interface to define ontologies.

I have created the below ontology using the steps provided in the presentation document.

![](https://github.com/Nithin46/KDM_ICP7/blob/main/Documents/Final%20Ontology.png)

### Entities ->

Select the entities tab and then select the Thing class. '**Thing**' is the root class for all OWL ontologies and it cannot be deleted in Protégé.
The entities tab is split into two halves. The left-hand side provides a suite of panels for selecting various entities in our ontology. When a particular entity has selected the panels on the right-hand side display information about that entity. The entities panel is context-specific, so if we have a class selected (like Thing) then the panels on the right are aimed at editing classes. As mentioned in the statistics, it has 

_**Classes: 9**_
* Ethnicity
* Gender
* Person - Daughter, Father, Mother, Offspring, Parent, Son

_**Object properties: 4**_ 
* hasChild
* hasGender
* hasParent
* hasSibling

_**Datatype properties: 1**_
* FullName

_**Individuals: 2**_
* Male
* Female

_**Nodes: 11**_

_**Edges: 14**_

### Predicates -> 
Relation between instances.

For eg: Mary is the daughter of the person. So "daughter of" is Predicate.

### Triples -> 
Subject, Predicate, Object

For eg: Mary is the daughter of the person.

Triple is Mary 'daughter of' person 

And I had printed the Female person's name using the SPARQL Query.

``
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX onturi:<http://www.semanticweb.org/nithin/ontologies/2021/2/untitled-ontology-5#>
SELECT ?subject 
	WHERE { ?subject onturi:hasGender onturi:Female }
``

![](https://github.com/Nithin46/KDM_ICP7/blob/main/Documents/SPARQL%20Query.png)

[### Youtube](https://youtu.be/R64GuwcqSu4)
[### Github](https://github.com/Nithin46/KDM_ICP7)
