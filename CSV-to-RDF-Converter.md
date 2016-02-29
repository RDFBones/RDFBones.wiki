The CSV to RDF converter interface is really important for the data input to our VIVO. A CSV file consist of solely textual data, which as itself cannot be just stored. In the RDF world the textual data is a so called Literal. Such element must be connected to instances with the help of triples. So the task is to define a scheme, according to the data entries are stored as triples.

[[images/csv2rdf/basics.png]]


The usage of the interface for such mapping is explained [here](CSV to RDF converter Interface) 

### Storing the mapping scheme ####

In the following I would like to discuss how can we use make the created conversion schemes reusable. If we want to reuse anything, then firstly the web application has to be able to save it, and secondly has to makes users possible to find the saved schemes. Both the saving and the recalling process work with an underlying ontology. The next part introduce the designed data structure for this purpose.


* [Data model for CSV to RDF Converter](Data model for CSV to RDF Converter)

In the following I will address some interface issues. As it is a requirement that user can choose from existing schemes, we have to offer the possibility for the choice between creating a new, or use existing scheme. This means our interface for the actual conversion scheme definition has to be preceded with the page, that displays a button for the new scheme, and lists the existing ones. 


* [Data model for CSV to RDF Conversion Process](Data model for CSV to RDF Conversion Process)

