Imagine that we have to following triples in our system.

[[images/assignInstance.png]]


Then we go the profile page of _instance1_ and want to add an existing individual with the predicate _objectProperty1_. 
The task is to find the individuals, which are the types of _Class2_ and offer them in a list. 

This is solved by using the following initial query : 

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#> 
            PREFIX rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
            SELECT DISTINCT ?document ?label ?mst WHERE { 
                ?document rdf:type  ?type  . 
                ?document vitro:mostSpecificType ?mst .
                ?document rdfs:label ?label .
            FILTER NOT EXISTS { ?subject ?predicate ?document } . 	
            } ORDER BY ?label";
```

The following substitutions are applied 
*  ?type <- URI of the `Information Content Entity` class.
*  ?subject <- The URI of the individual, whose page we were on 
*  ?predicate <- The uri of the `feutured in` property.

The not exist filter aims to exclude the documents that are already in the connected to the individual with the `featured in` property.

The results of this initial query are displayed in the following way : 

[[images/addInstance/notSelected.png]]


Moreover there is two possibility to filter the instances. The first is based on the label and the second is by choosing the class of it. For this purpose the folling query is used : 

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#> 
            PREFIX rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
            SELECT DISTINCT ?document ?label WHERE { 
            ?document vitro:mostSpecificType ?type .
            ?document rdfs:label ?label . 
            FILTER 	REGEX(?label, \"^(pattern)\") .
            FILTER NOT EXISTS { ?subject ?predicate ?document } . 
            ORDER BY ?label
```





The idea is to implement a modules which would list the possible instance to add on custom entry forms. So it would take care for displaying _i2_, _i3_ and _i4_ in a list on the custom entry form of the _objectProperty1_. Additionally it would care about the cardinalities. If we define the cardinality of the _objectProperty1_ is 1 then, we have to care that the user could only add one from _i2_, _i3_ and _i4_.

Moreover we have to care about the other direction. If the _objectProperty1_ has an inverse property i.e. _inverseObjectProperty1_, with the cardinality 1 as well, and one from _i2_, _i3_ and _i4_ has a connection to any instance of _Class1_ then it should be excluded from the offered files. Like this : 

[[images/assignInstance2.png]]