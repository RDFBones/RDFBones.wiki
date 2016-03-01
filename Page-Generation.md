[Back](Dynamic List Definition)


### Query ###

In this example I discuss the generation of the list of existing CSV to RDF mapping schemes. The task starts with the definition of data structure. The next image shows a part of the RDF to CSV mapper ontology:

[[images/csv2rdf/subOntology.png]]

A SPARQL query written on an ontology subset, is nothing else then giving name to each node, choose the ones we want to select, and just write down the triples of the graph.

[[images/csv2rdf/query.png]]

If the query is executed, then we get a table, which has as many rows as many CSV2RDFScheme instance there are, and as 4 columns, the name, description, creator and date. A such data structure is represented in JAVA by means of a list of a map. The map is practically a list of elements, but the elements are not accessed by their numbers in the row, but by their name. These name are called the keys of the map. In our case the keys are the variables selected by the query. 

### Templating ###

Next I show an example dataset and a FTL template to illustrate what happens in the template engine.
Data from the query: 

[[images/csv2rdf/javaVariable.png]]


In the template we access the these with the variables. The template engine gets the variables, and ables to perform different operations on them. If a list is passes then the template engine can iterate over all elements of it and generate output for each.
```FTL
<#list variable as var>
    ${var}
</#list>
```
In the case if the elements of the list are maps, then the different fields can be accessed like this: 
```FTL
<#list variable as var>
    ${var.key1} ... ${var.key2} ...
</#list>
```

So the FTL file that generates the list for us about the CSV to RDF Schemes: 

```FTL
<html>
    <#list  csv2rdfSchemes as csv2rdf>
        <div class="rowContainer">    
           <div class="dataField"> ${csv2rdf.name} </div>
           <div class="dataField"> ${csv2rdf.description} </div>
           <div class="dataField"> ${csv2rdf.creator} </div>
           <div class="dataField"> ${csv2rdf.date} </div>
        </div>
    </#list>
</html>
```
The result of the engine:
```HTML
<html>
      <div class="rowContainer">    
           <div class="dataField"> Sigtur </div>
           <div class="dataField"></div>
           <div class="dataField"> Felix  </div>
           <div class="dataField">  03.02 </div>
      </div>
      <div class="rowContainer">    
           <div class="dataField"> Vorsigtur </div>
           <div class="dataField"></div>
           <div class="dataField"> Stefan </div>
           <div class="dataField">  05.02 </div>
      </div>    
</html>
```

### Summary image ###

So each of these two steps are executed by a controller class. The schematic of the process: 
[[images/csv2rdf/listController.png]]


This means, that query is "hard coded" to the Java class, so that there is any modification in the query the programmer has to modify the a code and rebuild the whole web application. This is the same in the case of any modification in the FTL template file.