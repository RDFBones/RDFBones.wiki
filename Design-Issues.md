### Generally about web applications ###


The main task of the web applications is to enable the users to access data in a convenient way. This means there has to be web pages that show the data and there are ones that allows the insertion, modification or deletion of the data. In the output case, the underlying data is converted to web page elements by means of queries and template files, and in the input case the the user interactions are converted to data. In both case the operation is strongly relies on the underlying data structure. This defines how do we query the data and how do we store it. The task of the developer is to design the pages that each segment of the data can be accessed. In the following I discuss the two processes in a bit more details

### Displaying data ###

The process starts with the definition of the SPARQL query. By the SPARQL query we have to define a subgraph of the ontology and add names to nodes we want to query. These names allows us to access the data from the result set after the query execution. 
If the data is obtained, we have to generate the webpage for the client. For this purpose the template engine is used, which can generate the HTML document dynamically from a template file and dataset. The template file is basically an HTML document, but with a peculiarity that data operations are defined as well according to the template logic. Here is some examples: 

_Data_
```
List<String> elements = ["First Element", "Second Element", "Third Element"] 
```
_Template_
```
<#list elements as element>
  <div> ${element} </div>
</#list>
```
_Result_
```  
<div> First Element </div>
  <div> Second Element </div> 
  <div> Third Element </div>
```
But it is possible to pass map data structure.
_Data_
```
List<Map<String,String>> elements = [
      type = "textField"  , value = "This is a textfield" ;
      type = "textField"  , value = "This is another textfield" ;
      type = "checkBox"   , value = "false";
]
```
_Template_
```
<#list elements as element>
   <#if  element.type == "textField" >
      <div> ${element.value} </div>
   </#elif element.type = "checkBox">
       <input type="checkbox" value="${element.value}">
   </#if>
</#list>
```
_Result_
```
<div> This is a textfield </div>
<div> This is another textfield </div>
<input type="checkbox" value="false">
```


### Saving data ###


### Goal of the thesis ###

So in such application where the main task is related to data operations, the majority of the effort goes into the interface programming and ontology design. And Java actually just passes the data from the between the data structure and the interface. So such application model allows u


Here comes that the explanation that the template engine can be programmed so that it generates the input elements can be totally configured 




 