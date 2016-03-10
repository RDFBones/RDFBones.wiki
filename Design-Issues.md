### Introduction ###

The master thesis is written in the frame of the project, called Standards for Representing Data From Historical Collections in Physical Anthropology and Anatomy. The goal of the project is to build an Open Source web application to support research activity related to Physical Anthropology. 

A data management software allows the user to access the underlying data, without the understanding of applied technologies. So the software allows us to work on higher level, and hides the complexity of system, by the translation of the interactions on the interface to database operations. Conversely the software helps the user to  perform task on shorter time and with less effort. 

During the my work on the project I realised how tedious is the software development, I decided to design a software framework that can accelerate the development process. The idea is to desing an ontology the models the software functionality, so the application can be operated based on a configuration triple set. 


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
      <div style="background-color:green;" > ${user.name} </div>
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


The application allows the user to define data operations on higher level, name through the interface. As the software operates these higher level commands are translated to the data operations. In that sense we could employ the software to accelerate our software development process by defining a higher level language and program that translates it to the actual result.







As I mentioned that there is a lot of languages to use. To avoid that we can learn each of them, the best way is to design our own higher level language that will be translated to the levels of the above mentioned technologies. In our case the language is the definition of the software ontology, that models the functionality of the our web application. Our software ontology will consist of two main parts. The first is for the front-end and the second is for the back-end. Through the first part of the ontology we are able to store the webpages in RDF triples, and through the second part we can define what should happen if the ontology.


If we want to accelerate a process we have to define a higher level language, and write a program that can interprets it. So we can fasten. The definition of the languages is an ontology design 







gram the whole application by a higher level logic, that hides the complexity of the underlying technolgies, and could accelerate significantly the development process.






To generate the interface based on triples requires a universal template file, that interprets the config data and by produces the output data. So the our class not loads the static template file, but it queries the page configuration data and passes to the general template file. In the same way it is possible to store SPARQL queries by means of RDF triples. So the different page configuration classes are replaced by a general class that queries the template file structure and the queries to perform. On the same way would work the submission handler class. The submissions would contain the URI of the submission process, and it is queried, and based on the obtained data the server could perform the necessary operations.

 


### The master thesis ###

The master thesis is written in the frame of the project, called Standards for Representing Data From Historical Collections in Physical Anthropology and Anatomy. The goal of the project is to build an Open Source web application to support research activity related to Physical Anthropology. The main challenge in building research database is, the amount available data is always increasing, and new research methods and techniques are being continuously invented. Conversely the underlying data structure, as well as the web application has to be constantly adapted to be able to manage the increasing complexity.

For this context, the chosen data model is Resource Description Framework (RDF), because is the extension of the data scheme is convenient and capable of modeling complex connections. As basis software we are using VIVO, which is a Java based application framework using Apache Jena triple store.  The aim of the master thesis is to extend the VIVO framework; such that the user interface and the data operations could be completely configured by RDF triples. This would allow the researcher to customize and augment to the software without any programming.

