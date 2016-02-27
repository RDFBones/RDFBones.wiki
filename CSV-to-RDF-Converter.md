[CSV to RDF converter Interface](CSV to RDF converter Interface)

As the title indicates, that part of the software allows the user load data from a comma separated file into the RDF store. The data in the CSV file is in textual form, therefore they have to be stored as RDF literals. A literals cannot stay in the triple store on their own, they have to be the object of triples, whose subjects are necessarily instances. So the interface has to offer a possibility to define the type of the new instances to be created for the literals, and of course the predicates, that form the triples to store.
The conversion, or we can call mapping as well, contains three steps. In the first step the user has to upload the CSV file. The first row of the file should be the title of the columns. After the upload, the program extracts the titles and create button for each. These titles will be used for definition of the triples to store. The next step is define what kind of new instances should be created by each row. The each instance has to belong to a specific class, so the interface opens an class viewer window.

[[images/csv2rdf/classViewer.png]]

After selecting the class a link appears whit an automatically generated name, that represent the instance. This step can be repeated as many time as many instances is need for our data structure. 
The next is the definition of the triples, by means of the previously made instances and literals. If click on the new instance button then, the interface offers us to select the subject for the triple. 

[[images/csv2rdf/selectInstance.png]]

If it is done, then a property viewer appears, that allows selecting the predicate of the triples. We have basically two possibilities, to choose an object property or choose an data property.

[[images/csv2rdf/propertyViewer.png]]

 If we have choose an object property then the object has to be selected from the instances, and in the case of a data property we have to choose a literal.

[[images/csv2rdf/selectLiteral.png]]
