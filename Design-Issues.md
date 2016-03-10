### Introduction ###

The master thesis is written in the frame of the project, called Standards for Representing Data From Historical Collections in Physical Anthropology and Anatomy. The goal of the project is to build an Open Source web application to support research activity related to Physical Anthropology.  The main challenge in building research database is, the amount available data is always increasing, and new research methods and techniques are being continuously invented. Conversely the underlying data structure, as well as the web application has to be continuously adapted to be able to manage the increasing complexity.
  For this context, the chosen data model is Resource Description Framework (RDF), because is the extension of the data scheme is convenient and capable of modeling complex connections. As basis software we are using VIVO, which is a Java based application framework using Apache Jena triple store.  The aim of the master thesis is to extend the VIVO framework; such that the user interface and the data operations could be completely configured by RDF triples. This would allow the researcher to customize and augment to the software without any programming.


### Generally about web applications ###

The main task of the web applications is to enable the users to access data in a convenient way. This means there has to be web pages that show the data and there are ones that allows the insertion, modification or deletion of the data. In the output case, the underlying data is converted to web page elements by means of queries and template files, and in the input case the the user interactions are converted to data. In both case the operation is strongly relies on the underlying data structure. This defines how do we query the data and how do we store it. The task of the developer is to design the pages that each segment of the data can be accessed. In the following I discuss the two processes in a bit more details

### Displaying data ###

The process starts with the definition of the SPARQL query. By the SPARQL query we have to define a subgraph of the ontology and add names to nodes we want to query. These names allows us to access the data from the result set after the query execution. 
If the data is obtained, we have to generate the webpage for the client. For this purpose the template engine is used, which can generate the HTML document dynamically from a template file and dataset. The template file is basically an HTML document, but with a peculiarity that data operations are defined as well according to the template logic. Here is some examples: 

```
List<String> elements = ["First Element", "Second Element", "Third Element"] 
```
```
<#list elements as element>
  <div> ${element} </div>
</#list>
```
_Output_
```  
<div> First Element </div>
<div> Second Element </div> 
<div> Third Element </div>
```
But it is possible to pass map data structure.
```
List<Map<String,String>> elements = [
      type = "textField"  , value = "This is a textfield" ;
      type = "textField"  , value = "This is another textfield" ;
      type = "checkBox"   , value = "false";
]
```
```
<#list elements as element>
   <#if  element.type == "textField" >
      <div> ${element.value} </div>
   </#elif element.type = "checkBox">
       <input type="checkbox" value="${element.value}">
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




Here comes that the explanation that the template engine can be programmed so that it generates the input elements can be totally configured 




 