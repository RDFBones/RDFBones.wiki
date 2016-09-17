### Nodes ###
A SPARQL query consists of a set of triples. Each triple consists of a subject, a predicate and an object. Each three types could be either constant or variable. The nodes can represent either classes, objects or literals. Moreover what is important by web applications that most of the queries contain such variables coming with the HTTP request and their value has to be substituted into the query. To model these types the following element will be used for the graphical notation of the RDF nodes: 

![screen shot 2016-09-17 at 19 36 44](https://cloud.githubusercontent.com/assets/7580884/18609917/16579a16-7d0e-11e6-84a4-762bfbb68b39.png)

### Predicates

For the representation of the predicates there is no special notation. If they are defined with a question mark, then they are variables, otherwise they are constants, just like in SPARQL.

### Restrictions

However it is often necessary to query the restrictions on certain properties as well. A restriction in OWL consists of three triples and expressed by the following way :

```SPARQL 
?classA          rdfs:subClassOf        ?restriction .
?restriction     owl:onProperty         :someProperty1 .
?restriction     owl:allValuesFrom      ?classB .
```
For this case when the type of the restriction is _owl:allValuesFrom_, then the following simplified notation is used: 

![screen shot 2016-09-17 at 19 37 21](https://cloud.githubusercontent.com/assets/7580884/18609922/3356d866-7d0e-11e6-89f4-58895e7da207.png)

And in the case of _owl:someValuesFrom_ : 

```SPARQL 
?classA           rdfs:subClassOf        ?restriction .
?restriction      owl:onProperty         :someProperty2 .
?restriction      owl:someValuesFrom     ?classB .
```

the graphical notation is the following : 

![screen shot 2016-09-17 at 19 37 30](https://cloud.githubusercontent.com/assets/7580884/18609923/3371a6fa-7d0e-11e6-93b5-2d0396cabd51.png)

### Example

_Graphical representation_

![screen shot 2016-09-17 at 20 02 10](https://cloud.githubusercontent.com/assets/7580884/18610047/a6bd7dca-7d11-11e6-9102-747fbeacf352.png)

_SPARQL_
 
````
SELECT ?studyDesignExecutionType
WHERE {
   ?studyDesignExecutionType   rdfs:subClassOf    obo:OBI_0000471 .
   ?studyDesignExecutionType   rdfs:subClassOf    ?restriction  .
   ?restriction                owl:onProperty     obo:BFO_0000050 .
   ?restriction                owl:allValueFrom   ?studyType .
}
```
