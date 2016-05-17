[Back](Home)

As I already denoted our application uses an so called RDF-Store. RDF is the abbreviation for Resource Description Framework. 


[Semantic Web Based Application](Semantic Web Based Application)

### Ontology Basics ###

To be able to build an RDF based web application the very first step is to design an ontology, that defines how the RDF triples are stored in our system. The definition of such data scheme is inevitable for the formulation of the queries that show us the existing data.

Let us start with how can we design an ontology. The ontology defines how are we allowed to build a triples. Each triple consists of a subject, predicate and object. In the following image you can see an example for a really simple ontology.

![screen shot 2016-05-06 at 17 55 14](https://cloud.githubusercontent.com/assets/7580884/15078475/b8be2078-13b3-11e6-8c1f-99f631d2b8a6.png)



In the ontology definition, we actually create instances of owl:Class and and owl:Property classes. The next step is to define for each instance of the owl:Property class, that what are classes' instances can be the the subject and object in 
the triples where this predicates appear. With the predicate _rdfs:domain_ we denote the class of the subject, and with the _rdfs:range_ the object.
So in our example the property _hasCar_ can appear only in such triples where the subject is an instance of _Person_ class, the object is an instance of _Car_ class. Like this : 

![screen shot 2016-05-06 at 17 57 02](https://cloud.githubusercontent.com/assets/7580884/15078537/f639b78c-13b3-11e6-9636-fcdd062ae085.png)
