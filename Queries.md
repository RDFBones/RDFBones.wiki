
When the first level subclasses has only one level subclasses more, then we can query the it : 


**Name**  : subClass2

```SPARQL
select DISTINCT ?subClass ?label 
where {
    ?subClass rdfs:subClassOf   ?inputClass .
    ?subClass rdfs:label        ?label .
    ?subClass1 rdfs:subClassOf   ?subClass .
} 
```

**Name** : subClass3
```SPARQL
select DISTINCT ?subClass ?label 
where {
    ?subClass rdfs:subClassOf   ?inputClass .
    ?subClass rdfs:label        ?label .
    ?subClass1 rdfs:subClassOf   ?subClass .
    ?subClass2 rdfs:subClassOf   ?subClass1 .
} 
```


**Name** : leafSubClasses
```SPARQL
select DISTINCT ?subClass ?label 
where {
    ?subClass rdfs:subClassOf   ?inputClass .
    ?subClass rdfs:label        ?label .
    FILTER NOT EXISTS { ?subClass1 rdfs:subClassOf   ?subClass }.
}
```
---
[![](images/leftArrow.png)](Data Display)

