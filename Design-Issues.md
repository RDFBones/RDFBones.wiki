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
