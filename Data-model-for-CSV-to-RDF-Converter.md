[Back](CSV to RDF Converter)


As we want to store information about different CSV to RDF Conversion Schemes, it is reasonable to create the class _CSV2RDFConversion_. If a new scheme is a created, a new instance of this class created, and scheme definition is connected to this instance. The next step is to define the properties of the class. As it was explained in the [interface manual](CSV to RDF mapper Interface), we have the following three units that defines the conversion. 

1. Literals from the CSV file
2. New instances
3. Triples

The 1. and the 3. can be stored by means of literals, because they are just strings. However in the case of the new instances, we have to store the variable name and class uri as well. This means we cannot just connect the variable names and the classes to the CSV2RDFScheme instance, because it would not be clear which variable belongs to which class. Thus it necessary to introduce a mediator object  that makes possible the grouping of the information regarding the new instances.

[[images/csv2rdf/ontExplanation.png]]


Besides the scheme information we should be able to assign a name and a description, so that the other users could find, understand and reuse more easily the existing conversion processes. Moreover the person, who created the scheme, and the date of the creation can be useful as well for the same purpose. So the final ontology of the CSV to RDF Converter interface looks as follows:  

[[images/csv2rdf/ontology.png]]



### Extended version ###

It can happen that a field in the CSV file is not supposed to be stored, but considered as indicator, that asserts what kind of type of instance should be created. Imagine the following table : 


| type        | name           | birth_date  |
| ------------- |:-------------:| -----:|
| professor     | Bob | 02.03.1956 |
| docent     | John      |  12.11.1971  |
| student   | Bob      |    09.05.1994 |

Now we do not want to store the type column as it is, just it has to be considered by the creation of the new instances. So we want to create (just an example) a _foaf:Professor_ if the value of the type column in the row is _"professor"_, 
and so on. 

| professor     | foaf:Professor |
| docent     | foaf:docent  |
| student   | foaf:Studen|


So this requires an extension of the ontology so that an instance does not belong to a constant class, but it is dependent on the value of from the CSV.

[[images/csv2rdf/indicator1.png]]

So the new ontology looks as follows: 

[[images/csv2rdf/newCSVOntology.png]]

