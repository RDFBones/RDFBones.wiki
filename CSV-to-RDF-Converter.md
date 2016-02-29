The CSV to RDF converter interface is really important for the data input to our VIVO. A CSV file consist of solely textual data, which as itself cannot be just stored. In the RDF world the textual data is a so called Literal. Such element must be connected to instances with the help of triples. So the task is to define a scheme, according to the data entries are stored as triples.

[[images/csv2rdf/basics.png]]


The usage of the interface for such mapping is explained [here](CSV to RDF converter Interface) 

### Storing the mapping scheme ####

In the following I would like to discuss how can we use make the created conversion schemes reusable. If we want to reuse anything, then firstly the web application has to be able to save it, and secondly has to makes users possible to find the saved schemes. Both the saving and the recalling process work with an underlying ontology. The next part introduce the designed data structure for this purpose.


* [Data model for CSV to RDF Converter](Data model for CSV to RDF Converter)


### Tracing the created data ###

It can easily happen then during our conversion something goes wrong and what is stored is not exactly what we wanted. It can be especially nasty if a large number of triples were created. To facilitate the eventual debugging, we provide an interface the enumerates all the triples were created, and lets the user delete or modify them. How it is solved, can be read [here](Data model for CSV to RDF Conversion Process)

### Summary ###

So the interface consist of three subparts. Initially the user is directed to the main page, where there is possibility to add new scheme, choose an existing existing one, or edit the triples of the preformed process. On the scheme page can be the actual conversion performed. After we automatically redirected to the main page where our new process has to be already displayed.

[[images/csv2rdf/summary.png]]

