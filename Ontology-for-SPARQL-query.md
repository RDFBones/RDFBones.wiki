[Back](Dynamic List Definition)
 
To design an data structure for storing queries there we have to investigate, what are the elements that query consist of, and what properties these elements have. 
The most important part of the query is the enumeration of the triples in the where clause. The type of the triple is defined by the type of its predicate. If the predicate is an object property, then the query object has to be a literal, and if the predicate is an object property then the object is an instance. The subject has to be an instance anyway. Furthermore after the select clause the variables are enumerated, that wanted to be selected. 
So the ontology design starts again with main class, whose instance is the access point to the query. Let us call the class _SPARQLQuery_. To this class the Triple class has to be connected with a predicate. This _Triple_ class has as many instance in the representation as many instance, as many triples are in the query. The next important classes are the QueryInstance and QueryLiteral class. The instances of these classes represent the data nodes in the query, and they will be connected to the _Triple_ instances with QuerySubject and QueryObject predicates. Additionally to all instances of these two classes has to be stored their variable name as a string, and boolean if they are selected or not.

The following image shows the ontology:

[[images/softwareOntology/queryOntology.png]]


To see this ontology is able to model an arbitrary query, it shown how the following SPARQL query is represented by instances of the query ontology.

[[images/softwareOntology/queryTest.png]]

The representation of the query using RDF triples: 

[[images/softwareOntology/queryDataset.png]]






