[Back](Dynamic List Definition)
 
### Design issues of the Ontology ###

To design an data structure for storing queries there we have to investigate, what are the elements that query consist of, and what properties these elements have. 
The most important part of the query is the enumeration of the triples in the _WHERE_ clause. 
Each triple consists of subject, predicate and object. The subject is always an RDF instance. The type of the object varies based on the type of the predicate. The predicate is either an object property, then the object must be an RDF instance, or can be data property, then the object must a RDF Literal. Moreover each node as subject or object, has to have a variable name or a value, and boolean field to store if it selected or. 


[[images/softwareOntology/queryOntology.png]]


Of course an initial class, the _SPARQLQuery_ is added, whose instances will be the access points for the saved query structures.

### An example for modelling a query ###

To see this ontology is able to model an arbitrary query, it shown how the following SPARQL query is represented by instances of the query ontology.



[[images/softwareOntology/queryTest.png]]

The representation of the query using RDF triples: 

[[images/softwareOntology/queryDataset.png]]






