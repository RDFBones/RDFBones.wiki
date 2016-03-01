The conversion, or we can call mapping as well, contains three steps. In the first step the user has to upload the CSV file. The first row of the file should be the title of the columns. Through these titles can the data of the file referenced.
 After the uploading the file, the program extracts the titles and creates button for each. The next step is define what the type of the instances to be created by each row. To select the class in interface appears that allows to browsing of the existing classes by ontologies.

[[images/csv2rdf/classViewer.png]]

After selecting the class a link appears with an automatically generated name. This step can be repeated as many time as many instances is needed for our data structure. 

The next is the definition of the triples. Creating a triple starts always with the selection of the instance. After clicking on the the new triple button, the program offers us to select from the instance list.

[[images/csv2rdf/selectInstance.png]]

If it is done, then a property viewer appears, that allows selecting the predicate of the triples. The property viewer, like in the class viewer we can browse by ontology.


[[images/csv2rdf/propertyViewer.png]]


The user could choose either an object property or a data property. By an object property the object has to be selected from the instances, and in the case of a data property, we have to choose a literal.

[[images/csv2rdf/selectLiteral.png]]


Then we added triples as long as all of the literals from the CSV file appears in the data structure.