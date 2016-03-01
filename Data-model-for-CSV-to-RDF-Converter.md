[Back](CSV to RDF Converter)


As we want to store information about different CSV to RDF Conversion Schemes, it is reasonable to create the class _CSV2RDFConversion_. If a new scheme is a created, a new instance of this class created, and scheme definition is connected to this instance. The next step is to define the properties of the class. As it was explained in the [interface manual](CSV to RDF mapper Interface), we have the following three units that defines the conversion. 

1. Literals from the CSV file
2. New instances
3. Triples

The 1. and the 3. can be stored by means of literals, because they are just strings. However in the case of the new instances, we have to store the variable name and class uri as well. This means we cannot just connect the variable names and the classes to the CSV2RDFScheme instance, because it would not be clear which variable belongs to which class. Thus it necessary to introduce a mediator object  that makes possible the grouping of the information regarding the new instances.

[[images/csv2rdf/ontExplanation.png]]


Besides the scheme information we should be able to assign a name and a description, so that the other users could find, understand and reuse more easily the existing conversion processes. Moreover the person, who created the scheme, and the date of the creation can be useful as well for the same purpose. So the final ontology of the CSV to RDF Converter interface looks as follows:  

[[images/csv2rdf/ontology.png]]
