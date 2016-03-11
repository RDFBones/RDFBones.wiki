### Introduction ###

The master thesis is written in the frame of the project, called Standards for Representing Data From Historical Collections in Physical Anthropology and Anatomy. The goal is to build an Open Source web application to support research activity related to Physical Anthropology. The main challenge of building research database is that the amount available data is always increasing, and new research methods and techniques are being continuously invented. Conversely the underlying data structure, as well as the web application has to be constantly adapted to increasing complexity.

For this context, the chosen data model is the Resource Description Framework(RDF), because the extension of the data scheme is convenient and it is capable of modelling complex connections. As basis software we are using VIVO, a Java based application framework using Apache Jena triple store. The aim of the master thesis is to extend the VIVO framework, such that the user interface and the data operations could be completely configured by RDF triples. This would allow the researcher to customise and augment to the software without any programming.

### Generally about web applications ###

The three main units of the web applications, are the interface, the server code and the database. The interface, called client as well, is in our case a webpage, that allows the user to browse, insert, edit or delete data. The server code acts as a bridge between the client and the database. It has the responsibility to interpret the client request and perform the necessary operations on the database, and generate the response. 

Usually the web applications contain more pages, to display different subparts of the dataset. The design of the application is actually definition of how pages have to look like, which data they have to display. This is done by writing of the template file and defining the queries to be performed before the page load. To be able perform data operations and jump to other pages, the pages contain links, that can initiate the server request. The task is to equip each pages with appropriate links, and define responding classes, by writing template files, queries and data operations.

### Templating ###

The template files and engines are inevitable elements of the modern web application. They are used to display data on dynamic way. The template engine gets a dataset and the template file generates, and generates the response to the client. The template file is basically an HTML page, with logic definitions. Their advantage, that it is possible to define any programming operations such as loops, conditional and subroutines, that are performed on the input data. Due to this capability, in our case the template engine  employed to convert a descriptor dataset into a webpage.
 

### Motivation ###

Our project has the peculiarity, that our software has to be prepared to handle different problems and dataset of different institutes. Our extended VIVO version will be installed by the customers locally, and they will use for their on purpose. The project therefore does not aim to satisfy the requirements of each institute, but to develop an general application and design a core ontology. 
For these reason it is crucial that the institutes, that will use or software can extend and customise the software conveniently and rapidly. However during my work an the project I realised how tedious the development of such web application is. It is necessary to write HTML, CSS, Javascript in combination with the Freemarker to design the interface, and write Java and SPARQL queries on the back-end. Moreover each new function of the application requires time-consuming planning and documentation.Therefore I decide to dedicate my Master thesis to the developing of a framework that can both accelerate the development by hiding the complexity of the underlying programming languages and structures.

### Implementation plan ###

Let us discuss generally what do we have to consider if we want to model a complete web application. The most important unit of the applications is the page. To load a page, we have to define its elements and the data that has to be shown on it. Then if the page is loaded, some of element are capable of initiating HTTP request. The server has to be able to interpret these request, and perform data operations and return data or page according to if it is an AJAX or a normal call. To be able to substitutes the template files and the Java code with RDF triples we have to create an ontology. The pilot structure of the ontology can be seen in the following image: 

[[images/softwareOntology/softwareOntology.png]]


The idea is that the application logic is stored by means of these triples and application queries them and operates accordingly. Let us discuss how does a web application works based on the data of this ontology. Each web application has a main page. As each page, it the main page is represented as well by an instance of the _Page_ class. The application generates the main page by querying dataset describes the page elements and data to display. To obtain the dataset need to display on the page, the server performs the queries obtained from the configuration triples. Then results of the queries and the dataset describing the page elements, are passed to the template engine, together with the universal template file, that is able convert the input data into the desired output page.

In conventional approach, the HTML elements on the page, that can initiate server calls have always different URL-s, thus they are processed by different classes. In our case, each links has the same url, and during the page generation, the server request URI set as a parameter of the links. Thus each request is processed by same class, but based on this parameter, the server can query what has to be done with the incoming request. The server interprets the configuration data and performs the defined operations. If the request was an AJAX call, then it returns the desired dataset, if not, the process starts again with the querying the configuration data of the page to return.

### Summary ###

The general goal of the master thesis is to lay down the foundations of extensible can be applied in wide range of probelms.



