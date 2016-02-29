The CSV to RDF converter interface is really important for the data input to our VIVO. A CSV file consist of solely textual data, which as itself cannot be stored on its own. In the RDF world the textual data is a so called Literal and element must be connected to instances through triples. This means if we want to store the data in our CSV file, it necessary to create at least one instance, to which this data can be attached. 
[[images/csv2rdf/basics.png]]

So the task is to define a scheme, according to the data entries are stored as triples. The usage of the interface for is explained [here](CSV to RDF converter Interface) 

### Storing the mapping scheme ####

The creation of a mapping scheme can be a tedious process, so it is desirable that the application remembers the created schemes and allow the reuse of them. The following document 
* [Data model for CSV to RDF Converter](Data model for CSV to RDF Converter)


### Tracing the created data ###

It can easily happen then during our conversion something goes wrong and what is stored is not exactly what we wanted. It can be especially nasty if a large number of triples were created. To facilitate the eventual debugging, we provide an interface the enumerates all the triples were created, and lets the user delete or modify them. How it is solved, can be read [here](Data model for CSV to RDF Conversion Process)

### Summary ###

So the interface consist of three subparts. Initially the user is directed to the main page, where there is possibility to add new scheme, choose an existing existing one, or edit the triples of the preformed process. On the scheme page can be the actual conversion performed. After we automatically redirected to the main page where our new process has to be already displayed.

[[images/csv2rdf/summary.png]]

