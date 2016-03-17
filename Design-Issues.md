[Master Thesis Proposal](Master Thesis Proposal)

### Introduction ###

The master thesis is written in the frame of the project, called Standards for Representing Data From Historical Collections in Physical Anthropology and Anatomy. The goal is to build an Open Source web application to support research activity related to Physical Anthropology. The main challenge of building research database is that the amount available data is always increasing, and new research methods and techniques are being continuously invented. Conversely the underlying data structure, as well as the web application has to be constantly adapted to rising complexity.

The chosen data model is the Resource Description Framework(RDF), because the extension of the data scheme is convenient and it is capable of modeling complex relations. As basis software we are using VIVO, a Java based application framework using Apache Jena triple store. The aim of the master thesis is to extend the VIVO framework, such that the user interface and the data operations could be completely configured by RDF triples. This would allow the researcher to customize and augment to the software without writing code.

### Generally about web applications ###

The three main units of the web applications are the interface, the server code and the database. The interface, called client as well, is in our case a webpage that allows the user to browse, insert, edit or delete data. The server code acts as a bridge between the client and the database. It has the responsibility to interpret the client request and perform the necessary operations on the database, and generate the response. 

Usually the web applications contain more pages, to display different subparts of the dataset. The design of the application is actually definition of how pages have to look like, which data they have to display. This is done by writing the template file and defining the queries to be performed before the page load. To be able perform data operations and jump to other pages, the interface contains links that can initiate the server request. The task is to equip each page with appropriate links, and define responding classes, by writing template files, queries and data operations.

### Templating ###

The template files and engines are inevitable elements of the modern web applications. They are used to display data on dynamic way. The template engine gets a dataset and the template file, and generates the response to the client. The template file is basically an HTML page, with logic definitions. Their advantage that it is possible to define any programming operations such as loops, conditional and subroutines that are performed on the input data. Due to this capability, a considerable amount of logic can be implemented in the template file, which will be exploited as well in the master thesis.


### Motivation ###

Our project has the peculiarity that our software has to be prepared to handle different problems and dataset of different institutes. Our extended VIVO version will be installed by the customers locally, and they will use for their on purpose. The project therefore does not aim to satisfy the requirements of each institute, but to develop an general application and design a core ontology. 
For these reason it is crucial that the institutes use our software, can extend and customize the it conveniently and rapidly. However during my work on the project, I realized how tedious the development of such web application is. It is necessary to write HTML, CSS, Javascript in combination with the Freemarker template files to design the interface, and write Java and SPARQL queries on the back-end. Moreover each new function of the application requires time-consuming planning and documentation. Therefore I decided to dedicate my Master thesis to the design of a framework that can accelerate the development by hiding the complexity of the underlying programming languages and structures.

### Software Ontology  ###

Let us discuss generally what do we have to consider during the design web application. The most important unit of the applications is the page. To load a page, we have to define its elements and the data that has to be shown on it. Then if the page is loaded, some of the elements are capable of initiating HTTP request. The server has to be able to interpret these requests, and perform data operations and return data or page according to if it is an AJAX or a normal call. To be able to substitute the template files and the Java code through RDF triples we have to create an ontology at first, that models or main elements and rules. The pilot structure of the ontology can be seen in the following image: 

[[images/softwareOntology/softwareOntology.png]]


### Process Plan ###

The idea is that the application logic is stored by means of these triples and application queries them and operates accordingly. Let us discuss how does a web application works based on the data of this ontology. Each web application has a main page. As each page, it the main page is represented as well by an instance of the _Page_ class. As I already explained, on a page we display particular data with a certain structure. The task of the server is to query the instances of the _Page Elements_ and _Dataset_ classes that define our page. After the desired data and page structure is obtained, they are passed to the template engine, together with the universal template file, to generate the desired output page.

By a conventional approach, the HTML elements on the page that can initiate server calls have always different URL-s, so they are processed by different classes. But in our case the idea is that each link is equipped with the URI of the instance of the _Server Request_ class. So by each arrival of the request the server does not directs them to different classes, but to a one general handler class that queries what to do with this request based its URI. As we see in the ontology, to the _Server Request_ class we can define _Data Operation_ instances through the _toPerform_ predicate, and according to its type we can define the return _Dataset_ or _Page_ configuration. 
