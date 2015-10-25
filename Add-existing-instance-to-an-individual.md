Imagine that we have to following triples in our system.

[[images/assignInstance.png]]


Then we go the profile page of _instance1_ and want to add an existing individual with the predicate _objectProperty1_. In the used VIVO release, we could add the exsiting instance, only if we knew the the first 3 character of their labels. The idea is to query the existing instances at the page load, and display in a list to make it the addition a little bit more convenient. Of course the searching functionality is still there.


The implementation is done for the case when the _obejctProperty1_ is the _featured_ in property, and the _Class2_ is the _Information Content Entitity_. 

The following initial query loads the existing triples : 

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#> 
            PREFIX rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
            SELECT DISTINCT ?document ?label ?mst WHERE { 
                ?document rdf:type  ?type  . 
                ?document vitro:mostSpecificType ?mst .
                ?document rdfs:label ?label .
            FILTER NOT EXISTS { ?subject ?predicate ?document } . 	
            } ORDER BY ?label
```

The following substitutions are applied 
*  ?type <- URI of the `Information Content Entity` class.
*  ?subject <- The URI of the individual, whose page we were on 
*  ?predicate <- The URI of the `featured in` property.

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

Now the `?type` in this case will be the URI of the selected class, and the pattern is the string in the filter input text.

It look like this : 

[[images/addInstance/filteredText.png]]
[[images/addInstance/filteredClass.png]]

And if it is not found : 

[[images/addInstance/filteredNotFound.png]]

