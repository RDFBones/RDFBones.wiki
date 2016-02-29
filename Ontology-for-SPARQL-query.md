[Back](Dynamic List Definition)
 
### Design issues of the Ontology ###

To design an data structure for storing queries there we have to investigate, what are the elements that query consist of, and what properties these elements have. 
The most important part of the query is the enumeration of the triples in the _WHERE_ clause. These triples have subject, predicate and object. The subject is always an RDF instance. The type of the object varies based on the type of the predicate. If the predicate is an object property, then the query object must be an instance, and if it is a data property, then the object must a RDF Literal. These rules are omitted during the design of the ontology. 


[[images/softwareOntology/queryOntology.png]]


Of course an initial class, the _SPARQLQuery_ is added, whose instances will be the access points for the saved query structures. By each RDF Node (Literal or Instance) it is necessary to define if they are selected, so we want the exact value, it is just a mediator object that helps us access other nodes on the graph. For this purpose, above the variable name literal, there is a bool fields by the instances and Literals.

### An example for modelling a query ###

To see this ontology is able to model an arbitrary query, it shown how the following SPARQL query is represented by instances of the query ontology.



[[images/softwareOntology/queryTest.png]]

The representation of the query using RDF triples: 

[[images/softwareOntology/queryDataset.png]]






