### Introduction ###

The master thesis is written in the frame of the project, called Standards for Representing Data From Historical Collections in Physical Anthropology and Anatomy. The goal of the project is to build an Open Source web application to support research activity related to Physical Anthropology. The main challenge in building research database is, the amount available data is always increasing, and new research methods and techniques are being continuously invented. Conversely the underlying data structure, as well as the web application has to be constantly adapted to be able to manage the increasing complexity.

For this context, the chosen data model is Resource Description Framework (RDF), because is the extension of the data scheme is convenient and capable of modelling complex connections. As basis software we are using VIVO, which is a Java based application framework using Apache Jena triple store.  The aim of the master thesis is to extend the VIVO framework, such that the user interface and the data operations could be completely configured by RDF triples. This would allow the researcher to customise and augment to the software without any programming.

### Generally about web applications ###

The main task of the web applications is to enable the users to access data in a convenient way. This means there has to be web pages that show the data and there are ones that allows the insertion, modification or deletion of the data. In the output case, the underlying data is converted to web page elements by means of queries and template files, and in the input case the user interactions are converted into RDF triple operations. 

The most fundamental part of the web application is the underlying ontology. The ontology defines how the queries has to be formulated, and how the new data has to be stored. After the ontology is defined, the next step is to design the pages and figure out what kind of data has to be shown or submitted on them. 

To show a particular dataset on a page, we need two steps. The first is to write the SPARQL query that gets the desired data, and define a template file that defines how the result set has to be displayed. The query is nothing else then a subgraph, where some of the nodes are variables. These variables represent the desired data, and their names allows us to access the values from the result set. Then the result set, together with the template file, is passed to the template engine which generates the page. The great is in the templating that we can apply almost any kind of programming operation based on the input data, such as loops, conditionals and subroutines. This capability has to be taken into account during design phase, because with templating a considerable amount of the application logic can be implemented outside the Java code. Let us see the following example, where the users has to display, and according to their gender the colour of the element is set:

```
List<Map<String,String>> users = [
       {name = "Bob"  , gender = "male"} ;
       {name = "Jane"  , gender = "female"} ;
       {name = "Jack"  , gender = "male"} ;
]
```
```
<#list users as user>
   <#if  user.type == "male" >
      <div style="background-color:blue;" > ${user.name} </div>
   </#elif user.gender = "female">
       <div style="background-color:red;" > ${user.name} </div>
   </#if>
</#list>
```
_Output_
```
<div> This is a textfield </div>
<div> This is another textfield </div>
<input type="checkbox" value="false">
```

In the input case the workflow is a reversed. Then the not the server sends data to client, but the client send new data to the server.  So in this case not the query result are substituted into webpage elements, but the values of input elements on the webpage into RDF triples. So the server has to interpret the incoming request, and get the parameters and store on a predefined way.


### The thesis idea ###


As it was mentioned already in the introduction, the goal of the thesis is to build an extensible web application. Usage of RDF as data model allows us to extend the data structure conveniently, since the ontology is defined by means of triples. But the challenge is to adapt the interface and the data operations to the extending ontology.

The idea is that the operations and page structures are not stored in Java classes and in template files, but in the triple store in form of configuration triples. 

 At first let us see the concept how can we generate only pages dynamically. The idea is that the server generates the page not by calling different template files, but by querying the template configuration data and passing it together with a universal template file to the template engine. To achieve this, at first we have to design the template ontology that can model the elements of a page, and write the template file that can convert a data from such structure to HTML page.

A really simplified process can be seen on the following image:

[[images/softwareOntology/pageConfiguration2.png]]

But in most pages we want to display particular dataset, which can be accessed with the query. To model this dynamically the philosophy is the same, we have to query what kind of query we want to display. So if a particular page has to be opened then Java queries the page elements and queries of the page. Then the obtained queries are executed and passed to the template engine as well. To show data properly without any modification in Java, is the task of the page element configuration and the universal template.

The last thing to model is the handling of different request coming from the client. Since each element sent to the client has URI, each client request for any data operation can contain the element URI. The handling routine in Java queires what kind of data operations has to be executed by the arrived element, and performs according to the result. Moreover this elements we can assign to which page should be the user redirected. To model this application structure the following simplified ontology is designed :



[[images/softwareOntology/applicationOntology.png]]

The idea that if we click on the page, that initiates an HTTP request, then it URI is sent to the server. Then our main Java class queries what kind of data operations have to be performed and which page has to be displayed next. To display the page we query what kind of data and template data has to be passed to the engine.
