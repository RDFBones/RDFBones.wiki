This subpart of the Wiki aims to discuss different design issues related to the ontology and the application.




According to the VIVO philosophy on the custom entry form there is a possibility to create a new instance or assign existing ones. So there is a choice as the CEF is loaded, if we want to select or create new. In the latter there should exist a form for new creation. 

The first to topic is about a custom entry form(CEF) for the _rdfBones:depicts_ predicate


In VIVO there can be a lot of elements and queries that are used frequently. We can call it query schemes. They perform the same query but with different inputs.
For example on a default custom entry form we should should the instances that come into question. Each predicate has a range class, so by each form we have to query the instances of this range class.



Generally the GUI elements are written in template file, by developers with experience in HTML and CSS. The process of the UI design is quite tedious. The idea is to develop a software framework that could allow users to make their page without front-end programming experience.
The most important element of our system is the Freemarker template engine. It works quite simple.
The idea is that we can just pass them a dataset and it display us in the appropriate way. It can handle arrays, conditionals and so on.

````
List<String> elements = ["First Element", "Second Element", "Third Element"] 
```

test.ftl:
````
<#list elements as element>
  <div> ${element} </div>
</#list>
````

But let us see how can the template engine helps us to spare the front-end programming. Let us start with a more complex data sturcture.

````
List<Map<String,String>> elements = [
      type = "textField"  , value = "This is a textfield" ;
      type = "textField"  , value = "This is another textfield" ;
      type = "checkBox"   , value = "false";
]
````

The ftl logic that iterates throught the array an decides based on the type: 
```
<#list elements as element>
   <#if  element.type == "textField" >
      <div> ${element.value} </div>
   </#elif element.type = "checkBox">
       <input type="checkbox" value="${element.value}">
   </#if>
</#list>
```

So this allows us generate a page from a dataset. Since we can store any kind of dataset in the triple store it is possible to create dynamic web pages, whose configuration lies in triples. 



###Implementation Plan###


Generally the template engines are applied to display the result of different queries in a dynamic way. This means regardless how many rows the query returned, the output will show each peace. This is achieved by a small engine that assembles the webpage based on a particular dataset and template file. The template engine works as small programming environment that operates based on the input data.


Generally the template engines are applied to display the result of different queries in a dynamic way. The template engines has to get the template file and the dataset. The basis of the template files are HTML and CSS, but they contain as well logical elements that can helps us achieve dynamic pages based on different data. 

Here you can see some examples for templating.

Mostly the page elements are static, and only the data rows are dynamic. But the idea is to define everything dynamically, so that the user can underst


### Generally about web applications ###


The main task of the web applications is to enable the users to access data in a convenient way. This means there has to be web pages that show the data and there are ones that allows the insertion, modification or deletion of the data. In the output case, the underlying data is converted to web page elements by means of queries and template files, and in the input case the the user interactions are converted to data. In both case the operation is strongly relies on the underlying data structure. This defines how do we query the data and how do we store it. The task of the developer is to design the pages that each segment of the data can be accessed. 





I spoke about conversion. The SPARQL query is nothing else then the definition of the subgraph of the dataset, by giving names to the nodes. 
In the case of an application whose main task is to perform data operations, the majority of the task consist 




 