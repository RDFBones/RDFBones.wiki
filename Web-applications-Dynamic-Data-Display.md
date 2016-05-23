### Dynamic Case ###

As it was explained beforehand, the RDF ontology is set of RDF triples, therefore it is possible to query them. The most important for is the _rdfs:domain_ predicate, that defines which predicates can build triples with a particular class.

In on our ontology 

![screen shot 2016-05-23 at 10 14 45](https://cloud.githubusercontent.com/assets/7580884/15464371/30a17432-20cf-11e6-93cf-f3584105f0bf.png)

the following query

```SPARQL
select ?predicate ?predicateLabel
where {
   ?predicate   rdfs:label  ?predicateLabel .
   ?predicate   rdfs:domain foaf:Person .
}
```

is executed, then we get the predicates : 

* livesIn
* hasCar 
* studyAt


This query and the resulting dataset allows us to dynamically create the queries, by substituting the values into the following **default** query : 

```SPARQL
SELECT ?label
WHERE {
  ?instanceUri  ?predicate ?neighbour .
  ?neighbour    rdfs:label ?label
}
```


### Templateing ###

Let us remember on the main page article, where we have on dataset and we had to create one list. Then we had an

```JAVA
ArrayList<Map<String, String>> people
````

but now we have three from it : 

```JAVA
ArrayList<Map<String, String>> cars
ArrayList<Map<String, String>> cities
ArrayList<Map<String, String>> universities
````

To display this data we would need the following template engine : 

```FTL
<div> Cars </div>
<#list cars as car>
   <a href="http://myApplication.com/profilePage/uri=$(car.uri)">
     <div class = "myStyle"> $(person.label) </div>
   </a>
</#list>
<div> Cities</div>
<#list cities as person>
   <a href="http://myApplication.com/profilePage/uri=$(city.uri)">
     <div class = "myStyle"> $(city.label) </div>
   </a>
</#list>
<div> Universities </div>
<#list universities as university>
   <a href="http://myApplication.com/profilePage/uri=$(university.personUri)">
     <div class = "myStyle"> $(university.label) </div>
   </a>
</#list>
```






The advantage of this approach is if the ontology is extended with a predicates and classes, the application does not have to be extended at all.




```SPARQL
select ?predicate 
where {
   ?instanceURI rdf:type ?class .
   ?class  rdfs:subClassOf ?classes
   ?predicate   rdfs:domain ?classes .
}
```

Graphical representation :

![screen shot 2016-05-09 at 11 33 39](https://cloud.githubusercontent.com/assets/7580884/15109099/e7b8e75a-15d9-11e6-9be7-c194209227a0.png)

![screen shot 2016-05-06 at 21 30 14](https://cloud.githubusercontent.com/assets/7580884/15084123/c02e885c-13d1-11e6-9201-cf591d4b42fb.png)


**[Back to Web applications and VIVO](Web applications and VIVO)**