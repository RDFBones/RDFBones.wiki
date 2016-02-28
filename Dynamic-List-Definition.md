
To understand the idea behind the dynamic list definition it is necessary it understand how can we display a list of a specific dataset statically. The following document describes the main steps of generating a page with a specific list.

[Page generation](Page Generation)

I mean under static definition, that the programmer is needed to change the Java cone and the FTL template file in case new requirements. But the approach I propose, allows to configure the web application based on RDF triples. This practise has several advantage

* The code does not change, so it does not have to be recompiled
* Thus web server does not have to be stopped and restarted
* The application is programmable through the interface
* It is not necessary to have any kind of programming knowledge in (Javascript, Java or in FTL)
* The page configuration triples can be exchanged between institutes

## Static page creation ##

So let us see how can we display a list that shows the existing CSV to RDF conversion schemes with name, description, creator name, and creation date.

The process starts with a creation of a controller class. The task of this class is to perform the specified SPARQL query, pass the results with the template file to the template engine and send the result to client.
Just to remind the ontology we want to query for the list looks like this : 

[[images/csv2rdf/subOntology.png]]

A SPARQL query written on an ontology subset, is nothing else then giving name to each node, choose the ones we want to select, and just write down the triples of the graph.

[[images/csv2rdf/query.png]]

If the query is executed, then we get a table, which has as many rows as many CSV2RDFScheme instance there are, and as 4 columns, the name, description, creator and data. A such data structure is represented in JAVA by means of a list of a map. The map is practically a list of elements, but the element are not accessed by numbers, but by their name. These name are called the keys of the map. In our case the keys are the variables selected by the query. 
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
So the elements of a such controller class in one image: 

[[images/csv2rdf/listController.png]]

