### Introduction ###

The master thesis is written in the frame of the project, called Standards for Representing Data From Historical Collections in Physical Anthropology and Anatomy. The goal of the project is to build an Open Source web application to support research activity related to Physical Anthropology. The main challenge in building research database is, the amount available data is always increasing, and new research methods and techniques are being continuously invented. Conversely the underlying data structure, as well as the web application has to be constantly adapted to be able to manage the increasing complexity.

For this context, the chosen data model is Resource Description Framework (RDF), because is the extension of the data scheme is convenient and capable of modelling complex connections. As basis software we are using VIVO, which is a Java based application framework using Apache Jena triple store.  The aim of the master thesis is to extend the VIVO framework; such that the user interface and the data operations could be completely configured by RDF triples. This would allow the researcher to customise and augment to the software without any programming.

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


The idea of the master is to make the application completely programmable through RDF-triples. This would have the advantage the not only the data, and data ontology could be exchanged between institutes but the software that lets it use. This is a new way Open Linked Software.


Let us see the concept how can we generate pages dynamically from. The idea is that the server generates the page not by calling different template files, but by querying the template configuration data and passing it to the engine together with a universal template file. To achieve this, at first we have to design the template ontology that can model the elements of a page, and write the template file that can convert a data from such structure to HTML page.

The process can illustrated here: 

[[images/softwareOntology/pageConfiguration.png]]


However the web application is basically a large complicated loops of loop of pages. On each page there is at least one link to another page. Moreover there are lots of elements that send AJAX calls to the server to get or store new data. So if we want to define dynamically the operation of the web page, then we have to model the redirection loop.
This image show the basic structure of the application ontology:

[[images/softwareOntology/applicationOntology.png]]

The idea that if we click on the page, that initiates an HTTP request, then it URI is sent to the server. Then our main Java class queries what kind of data operations have to be performed and which page has to be displayed next. To display the page we query what kind of data and template data has to be passed to the engine.



Important to note that we have to handle the data submissions on the same way. For example the saving of the incoming data is done dynamically, so that the with the submission, the server gets the URI of the form. Then Java can query what kind of triples has to be stored from the form data.  


