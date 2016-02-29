[Back](Dynamic List Definition)
 
### Design issues of the Ontology ###

To design a data structure for storing queries, we have to investigate what are the elements that query consist of, and what properties these elements have. 
The most important part of the query is the enumeration of the triples in the _WHERE_ clause. Each triple consists of a subject, a predicate and an object. The subject is always an RDF instance. The type of the object varies based on the type of the predicate. The predicate is either an object property, then the object must be an RDF instance, or can be data property, then the object must be an RDF Literal. Moreover each node as subject or object, has to have a variable name or a value, and boolean field to store if it selected or not. 

[[images/softwareOntology/queryOntology.png]]


Of course an initial class, called _SPARQLQuery_ is added, whose instances will be the access points for the saved query structures.

### An example for modelling a query ###

The example query represented graphically and in SPARQL: 

[[images/softwareOntology/queryTest.png]]

The representation of the query using RDF triples: 

[[images/softwareOntology/queryDataset.png]]


The instance of the _SPARQLQuery_ class is neglected from the image for the sake of clearness. But in the reality each triple object will be connected to it.
The red ellipses are the instances of the owl:Property or the owl:Class classes. The ovals starts with #, they are the instances of the _Triple_ or _RDFNode_ classes. Please notice that only the first object triple's (_#ObjectTriple1_) object has a values. This value definition defines the type of _#instance1_



