### Dynamic Case ###

As it was explained beforehand, the RDF ontology is set of RDF triples, where the predicates are from a particular set. In 
that sense the ontology works as a descriptor for the data. Take this two together, if it is a description and it is in a 
queryable form, then I can ask the what kind of information is connected to the page.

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

This query returns all the predicates, with which our instance can build a triple. In our case the goal the answer to this 
query is the following list : 

* livesIn
* hasCar 
* studyAt

The these predicates and the instance uri will be substituted to the **default** query, that looks like this:

```SPARQL
SELECT ?label
WHERE {
  ?instanceUri  ?predicate ?neighbour .
  ?neighbour    rdfs:label ?label
}
```

The advantage of this approach is if the ontology is extended with a predicates and classes, the application does not have to be extended at all.





![screen shot 2016-05-06 at 21 30 14](https://cloud.githubusercontent.com/assets/7580884/15084123/c02e885c-13d1-11e6-9201-cf591d4b42fb.png)


**[Back to Web applications and VIVO](Web applications and VIVO)**
