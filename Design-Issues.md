### Introduction ###

The master thesis is written in the frame of the project, called Standards for Representing Data From Historical Collections in Physical Anthropology and Anatomy. The goal of the project is to build an Open Source web application to support research activity related to Physical Anthropology.  The main challenge in building research database is, the amount available data is always increasing, and new research methods and techniques are being continuously invented. Conversely the underlying data structure, as well as the web application has to be continuously adapted to be able to manage the increasing complexity.

For this context, the chosen data model is Resource Description Framework (RDF), because is the extension of the data scheme is convenient and capable of modeling complex connections. As basis software we are using VIVO, which is a Java based application framework using Apache Jena triple store.  The aim of the master thesis is to extend the VIVO framework; such that the user interface and the data operations could be completely configured by RDF triples. This would allow the researcher to customize and augment to the software without any programming.


### Generally about web applications ###

The main task of the web applications is to enable the users to access data in a convenient way. This means there has to be web pages that show the data and there are ones that allows the insertion, modification or deletion of the data. In the output case, the underlying data is converted to web page elements by means of queries and template files, and in the input case the user interactions are converted into RDF triple operations. 

The application design starts with the development of the ontology. Afterward we have to figure out how do we want to allow the users to interact with the data. By each page load it has to be clear what kind of queries has to performed, and how the page should look like. Moreover each request the server has to know how it can store the incoming data. Mostly to each page type there is a server class, that contains the SPARQL query and the template file where the results have to substituted. As well as the input operations are handled by classes, where not SPARQL queries are defined but triples to be stored. In both case the operation are dependent on the client request, because way of the communication between the user and database, is actually the substitution of the request parameters to the SPARQL queries or to the new triples. 




The application has to be designed so that the HTTP request initiated by links or form submission can be processed by the server. Each request have url pattern and different parameters. 



Based on the url pattern the server finds which class do we have to call, and the parameters are substituted to queries or new triples 



In both case the operations are strongly dependent on the underlying data structure. This defines how do we query and store the data.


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
      <div style="background-color:green;" > ${user.name} </div>
   </#elif element.gender = "female">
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
As we can see the template engine is capable of performing any programming instruction. Therefore it is possible define the look of the web pages only by means of configuration data and an general template file. 


### Saving data ###

In the case of data input the task of the server is to understand the HTTP request and substitute into a given data structure. Important to know that each element on a data input form has a specific name, based on they can be identified. 
So in such application where the main task is related to data operations, the majority of the effort goes into the interface programming and ontology design. 


### Goal of the thesis ###





 