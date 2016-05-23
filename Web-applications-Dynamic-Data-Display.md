### Dynamic Case ###


This article discusses how can we build an application that can show the information of an individual so that we do not hard code neither the queries and the template file.

As it was explained beforehand, the RDF ontology is set of RDF triples, therefore it is possible to query them. The most important for is the _rdfs:domain_ predicate, that defines which predicates can build triples with a particular class.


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

But let assume that we do not know the class of the individual, on the uri.

```SPARQL
select ?predicate ?predicateLabel
where {
   ?instanceURI rdf:type ?class .
   ?predicate   rdfs:domain ?classes .
   ?predicate   rdfs:label  ?predicateLabel .
}
```

This query and the resulting dataset allows us to dynamically create the queries, by substituting the values into the following **default** query : 


```SPARQL
SELECT ?uri ?label
WHERE {
  ?instanceUri  ?predicate ?uri .
  ?uri    rdfs:label ?label
}
```

This means in our case we have three different queries and thus three different dataset.

### Templateing ###

The task here is to write a such template file that handles that adopts to predicates queried from the ontology. So the following FTL file would **NOT** work if the ontology is extended : 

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

But we have to write a general FTL file that creates as many tables for the data. However the first step is the creation of the dataset used by the new general template file. 

We know that there is a list of predicates, and with each predicate a query is executed that results another list. So the data structure contains the following elements : 


![screen shot 2016-05-23 at 12 35 05](https://cloud.githubusercontent.com/assets/7580884/15468146/ce6fe492-20e2-11e6-97ef-ceb1e50abd29.png)

(where blue is the array, the red is the map, orange is the key, white is the string)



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



**But this is hard coded as well, and we want to avoid it**. So the solution is to generate a more complex data structure for the template and use two list.

The datatype is Java : 

```JAVA
ArrayList<Map<String, Object>>> pageData 
````
where the _Object_ could be an array or string. So the idea is that we have one data in Java that contains each piece of information about our individual. 


### Dynamic Page Load - Complete ###


![screen shot 2016-05-09 at 11 33 39](https://cloud.githubusercontent.com/assets/7580884/15109099/e7b8e75a-15d9-11e6-9be7-c194209227a0.png)





The advantage of this approach is if the ontology is extended with a predicates and classes, the application does not have to be extended at all.






Graphical representation :


![screen shot 2016-05-06 at 21 30 14](https://cloud.githubusercontent.com/assets/7580884/15084123/c02e885c-13d1-11e6-9201-cf591d4b42fb.png)



![screen shot 2016-05-23 at 12 11 08](https://cloud.githubusercontent.com/assets/7580884/15467558/798293ba-20df-11e6-9515-356acf0ae7cb.png)


**[Back to Web applications and VIVO](Web applications and VIVO)**