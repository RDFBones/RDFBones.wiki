[Back](Dynamic List Definition)

In this example the query 


The process starts with a creation of a controller class. The task of this class is to perform the specified SPARQL query, pass the results with the template file to the template engine and send the result to client.

### Query ###
Just to remind the ontology we want to query for the list looks like this : 

[[images/csv2rdf/subOntology.png]]

A SPARQL query written on an ontology subset, is nothing else then giving name to each node, choose the ones we want to select, and just write down the triples of the graph.

[[images/csv2rdf/query.png]]

If the query is executed, then we get a table, which has as many rows as many CSV2RDFScheme instance there are, and as 4 columns, the name, description, creator and data. A such data structure is represented in JAVA by means of a list of a map. The map is practically a list of elements, but the element are not accessed by numbers, but by their name. These name are called the keys of the map. In our case the keys are the variables selected by the query. 

### Templating ###

Next I show an example dataset and a FTL template to illustrate what happens in the template engine.
Data from the query: 

[[images/csv2rdf/javaVariable.png]]

FTL template file: 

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