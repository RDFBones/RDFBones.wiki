In the first case we have get a parent class. For example the _Vertebra_. Then we as for each subClasses and create a list from it. A bone organ editor list.

This is simple and always same. We do not care about existing bone organs. We can add as many as we want.


This is the assembly of multiple custom entry forms, so we send JSON Object to the server 


Least but one subclasses
```SPARQL
select ?subClass ?label 
where {
    ?subClass rdfs:subClassOf   ?inputClass .
    ?subClass rdfs:label        ?label .
    ?subClass1 rdfs:subClassOf   ?subClass .
} 
```


```JS
dataInit = [{
  object : "pageData.inputClasses",
  operation : {
     type : "query",
     dataOperation : "query",
     parameters : [{
         type : sw.gloabal,
         key : "classUri",
         value : "inputClass",
     }]
 }
}, {
  object : "pageData.inputClasses"
  operation : {
     type : "sw.merge",
     on : "uri", 
     with : "uri",
 }, {
    
 }
}]
```

This is in the case of vertebral column. In the case of skull we need to apply some magic. Unfortunately the 
we do not have this nice subclass relation as it is by the vertebral column.
So we need to select the single bone list by a different way. We need a two times systemic parts query starts
by the skull. 

And we have as hard coded dataset the symmetric bones of Neurocranium and Viscerocranium.

Here we have a differentDataSet

```JS
dataInit = [{
  object : "pageData.systemicParts",
  operation : {
     type : "query",
     dataOperation : "systemicParts",
     parameters : [{
         type : sw.global,
         key : "classUri",
         varName : "restrictionClass",
     }]
 }
},{
   object : "pageData.su


}, {
  object : "pageData.subClasses",
  operation : {
     type : sw.field,
     of : "pageData.symmetricClasses",
     key : "pageData.systemicParts",
}, {
   

}
}]


```












---
[![](images/leftArrow.png)](Skeletal Inventory Pages)
