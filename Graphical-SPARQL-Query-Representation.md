A SPARQL query consists of a set of triples. Each triple consist a subject, predicate and object. Each three types could be either constant or variable. In web applications most of the queries contains such variables that are coming with the HTTP request and its value has to be substituted into the query. By the graphical representation these variable will be get.



![screen shot 2016-09-17 at 19 02 53](https://cloud.githubusercontent.com/assets/7580884/18609716/5d7e6082-7d09-11e6-9e7c-c909784977be.png)


**Restrictions**



```SPARQL 
?classA     rdfs:subClassOf    ?restriction .
?restriction   owl:onProperty   :someProperty .
?restriction   owl:allValuesFrom   ?classB 
```

```SPARQL 
?classA          rdfs:subClassOf        ?restriction .
?restriction     owl:onProperty         :someProperty .
?restriction     owl:someValuesFrom     ?classB 
```






