
Till now we discussed the following FTL template : 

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

The problem is that in this way the number of columns, namely four cannot be dynamically modified. The idea is to pass not only one variable with the data to the template engine, but as well a list that contains the number of columns to show.

The idea is to achieve the following FTL file:
```FTL
<html>
    <#list tableData as data>  <--- This list creates the rows, based on the actual data
        <div class="rowContainer">    
            <#list tableElements as tableElement>  <--- This list creates the columns of the table based on the UI configuration data
               //Content
            </#list>
        </div>
    </#list>
</html>
```

Let us see how can we achieve this. The first step we need another dataset passed to the template engine as a basis for the inner f

[[images/softwareOntology/tableElements.png]]

[[images/softwareOntology/tableData.png]]

Important to notice, that the values in the tableElements maps are the keys in the tableData maps. So if we iterate on the tableElements then we can get the values for the _variableName_ key and access the values from the tableData.

It is necessary to mention a syntax trick in the FTL, which is in this case inevitable. So the field of a map were accessed till now like this:
````
${mapVariable.key}
````
But it there is an other way as well: 
```
${mapVariable["key"]}
````

So to access the data from the data list based on the tableElement list, can be done as follows:

```FTL
<html>
    <#list tableData as data>  <--- This list creates the rows, based on the actual data
        <div class="rowContainer">    
            <#list tableElements as tableElement>  <--- This list creates the columns of the table based on the UI configuration data
                <div>${data[${tableElement.variableName}]}</div>
            </#list>
        </div>
    </#list>
</html>
```

And if we want to consider the type of the element there is possibility to use if-else inside the FTL template.

```FTL
<html>
    <#list tableData as data>  <--- This list creates the rows, based on the actual data
        <div class="rowContainer">    
            <#list tableElements as tableElement>  <--- This list creates the columns of the table based on the UI configuration data
               <#if tableElement.type == "standardDiv"> 
                  <div>${data[${tableElement.variableName}]}</div>
               <#elif tableElement.type == "link">
                  <a href="" >${data[${tableElement.variableName}]}</a>
            </#list>
        </div>
    </#list>
</html>
```

So this was a simple example how can we achieve dynamic page generation. Now I do not explain a possibly ontology for the UI definition, because it will be much more complex than this example. But the most important is to know that the tableElements list is completely loaded from the database.

[Back](Dynamic List Definition)
