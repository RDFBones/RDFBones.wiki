### Nodes ###
A SPARQL query consists of a set of triples. Each triple consist a subject, predicate and object. Each three types could be either constant or variable. The nodes can represent either class, object or a literal. Moreover what is important by web applications that most of the queries contain such variables that are coming with the HTTP request and its value has to be substituted into the query. So the for the representation of the nodes the following elements are used:

![screen shot 2016-09-17 at 19 35 58](https://cloud.githubusercontent.com/assets/7580884/18609909/fcc8c368-7d0d-11e6-9a8a-727cca2356b3.png)

### Predicates

For the representation of the predicates there is no special notation. If they are defined with a question mark, then they are variables, otherwise they are constants. 

### Restrictions

Moreover it is often necessary to query the restrictions on certain properties as well. The restriction in OWL consists of triples and expressed by the following way :

```SPARQL 
?classA          rdfs:subClassOf        ?restriction .
?restriction     owl:onProperty         :someProperty .
?restriction     owl:allValuesFrom      ?classB 
```
For this case when the type of the restriction is _owl:allValuesFrom_, then the following notation is used. 

![screen shot 2016-09-17 at 19 13 23](https://cloud.githubusercontent.com/assets/7580884/18609783/d6e28e48-7d0a-11e6-8518-043f5b2aa029.png)

And by the case of _owl:someValuesFrom_ : 

```SPARQL 
?classA           rdfs:subClassOf        ?restriction .
?restriction      owl:onProperty         :someProperty .
?restriction      owl:someValuesFrom     ?classB 
```

the graphical notation is the following : 

![screen shot 2016-09-17 at 19 15 05](https://cloud.githubusercontent.com/assets/7580884/18609804/0fbf5408-7d0b-11e6-8aa7-a6b6b7c8d1a2.png)





