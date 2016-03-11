### Introduction ###

The master thesis is written in the frame of the project, called Standards for Representing Data From Historical Collections in Physical Anthropology and Anatomy. The goal is to build an Open Source web application to support research activity related to Physical Anthropology. The main challenge of building research database is that the amount available data is always increasing, and new research methods and techniques are being continuously invented. Conversely the underlying data structure, as well as the web application has to be constantly adapted to increasing complexity.

For this context, the chosen data model is the Resource Description Framework(RDF), because the extension of the data scheme is convenient and it is capable of modelling complex connections. As basis software we are using VIVO, a Java based application framework using Apache Jena triple store. The aim of the master thesis is to extend the VIVO framework, such that the user interface and the data operations could be completely configured by RDF triples. This would allow the researcher to customise and augment to the software without any programming.

### Generally about web applications ###

The three main units of the web applications, are the interface, the server code and the database. The interface is in our case a webpage, that allows the user to browse and add new data, by communicating with the server. The interface called client as well. The server code acts as a bridge between the client and the database. It has the responsibility to interpret the client request and perform the necessary on the database, and generate the response. 

Usually the web applications contain more different pages, to display different subparts of the dataset. The design of the application is definition of which page has to display which kind of data. Furthermore as I mentioned the user has to be able to perform data operations as well, and for this reason, there are elements on the page as well that can initiate request to ask the server to do particular operations. All of these elements has a URL which is constant, and parameter list that is dependent from the user interactions. The task is to program the server so that it can interpret these requests coming from the client, and can perform the wanted operations.

### Templating ###

templating is fundamental, it is used 

### Motivation ###

Leirni hogy miert erdemes teljesen konfiguralhatova tenni.

Java, FTL, 
queries, template.



### Thesis idea ###

Let us discuss generally what do we have to consider if we want to model a complete web application. The most important unit of the applications are the page. To load a page we have to define its elements and the data that has to be shown on it. The next is has to be defined what which elements on the page can initiate server request, and what kind of types are there. The server has to be able to interpret these request, and perform data operations and return data or page accordingly. To be able to substitutes the template files and the Java code with RDF triples we have to create an ontology. The pilot structure of the ontology can be seen in the following image: 

[[images/softwareOntology/softwareOntology.png]]


The idea is that the application logic is stored by means of these triples and application queries them and operates accordingly. Let us discuss how doest a web application work based on data of this ontology. Each web application has a main page. As each page, it the main page is represented as well by instance of the _Page_ class. The application generates the main page by querying the page elements and data definition dataset. To obtain the dataset need to display on the page, the server performs the queries defined in the configuration triples. Then results of the queries and the dataset describing the page elements, are passes to the template engine, together with the universal template file, that is able convert the input data into the wanted output page.

In conventional approach, the HTML elements on the page, that can initiate server calls have always different URL-s, thus they are processed by different classes. In our case, each links has the same url, and during the page generation, the server request URI set as a parameter of the links. Thus each request is processed by same class, but based on this parameter, the server can query what has to be done with the incoming request. The server interprets the configuration data and perform the defined operations. If the request was an AJAX call, then it return the desired dataset, if not, then we have to load a new page defined through the _redirectsTo_ then the process starts again with the querying of the page configuration data.



