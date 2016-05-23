### Dynamic Case ###


This article discusses how can we build an application that can show the information of an individual so that we do not hard code neither the queries and the template file.

As it was mentioned beforehand, the RDF ontology is set of RDF triples, therefore it is possible to query them. If we would like to display data of person, then we have to query what are the predicates whose domain is the _foaf:Person_ class. 
Just as reminder the ontology : 

![screen shot 2016-05-23 at 10 14 45](https://cloud.githubusercontent.com/assets/7580884/15464371/30a17432-20cf-11e6-93cf-f3584105f0bf.png)

So we can get the domain predicates by the following query : 

```SPARQL
select ?predicate ?predicateLabel
where {
   ?predicate   rdfs:label  ?predicateLabel .
   ?predicate   rdfs:domain foaf:Person .
}
```

For our ontology we get the following three predicates : 

* livesIn
* hasCar 
* studyAt

This query and the resulting dataset allows us to dynamically create the queries, by substituting the URI of the predicates into the following **default** query to the _?predicate_ variable : 

```SPARQL
SELECT ?uri ?label
WHERE {
  ?instanceUri  ?predicate ?uri .
  ?uri    rdfs:label ?label
}
```

This means in our case we have three different queries and thus three different dataset.

### Templating ###


If we are aware of that a person has three different predicates then the following template file could display the information about our individual.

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

**But this is already a hard coding!** We have to write a general FTL file that creates as many tables, as many predicates was found with query for the domain predicates. We know that there is a list of predicates, and with each predicate a query is executed that results another list. So one data set consist of the predicate definition and of the data connected to the individual through this particular predicate.


![screen shot 2016-05-23 at 12 35 05](https://cloud.githubusercontent.com/assets/7580884/15468146/ce6fe492-20e2-11e6-97ef-ceb1e50abd29.png)

(where blue is the array, the red is the map, orange is the key, white is the string)


Just for illustration, let assume we have the following dataset after the execution of the query for the domain predicates, and the default queries for each found predicate :  


![screen shot 2016-05-23 at 12 11 08](https://cloud.githubusercontent.com/assets/7580884/15467558/798293ba-20df-11e6-9515-356acf0ae7cb.png)

This means that in the template file we need two loops. On for the predicates, and an inner loop for the data display :  

``````FTL
<#list pageData as pagedata>
    <div> ${pageData.predicateLabel} </div>
    <#list pagedata.data as data>
      <a href="http://myApplication.com/profilePage/uri=$(data.personUri)">
        <div class = "myStyle"> $(data.label) </div>
      </a>
   </#list>
</#list>
```

The advantage of this approach is if the ontology is extended with a predicates and classes, the application does not have to be modified at all.


**[Back to Web applications and VIVO](Web applications and VIVO)**