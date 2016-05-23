The first version of the display ontology looks like this : 

![screen shot 2016-05-17 at 23 40 23](https://cloud.githubusercontent.com/assets/7580884/15340261/d5e7bc6c-1c88-11e6-811b-ca614abd5441.png)

My approach is to query both the predicates and nodes in two different query : 

```SPARQL 
select ?predicate ?objectClass ?minCardinality ?cardinality ?maxCardinality . 
where {
  ?fauxDefinition sw:hasPredicate ?predicate .
  ?predicate   sw:object  ?object .
  ?predicate   sw:subject ?subject .
  OPTIONAL { ?predicate sw:objectClass ?objectClass }.
  OPTIONAL { ?predicate sw:minCardinality?minCardinality } .
  OPTIONAL { ?predicate sw:cardinality ?cardinality } .
  OPTIONAL { ?predicate sw:maxCardinality ?maxCardinality } .
}
```

```SPARQL 
select ?node ?objectClass ?minCardinality ?cardinality ?maxCardinality . 
where {
  ?fauxDefinition sw:hasNode ?node .
  OPTIONAL { ?fauxDefinition sw:class ?class } .
  OPTIONAL { ?fauxDefinition sw:interFaceSelection ?interface } .
}
```


The data loaded initially from the triple store to javascript

```JS
var nodes = {
    boneDivision : {
       interFaceSelection : true,
       class : obo:BoneDivision,
   },
   boneOrgan : {
        
   }
}

var predicates = {
     systemicPartOf  : {
        object : boneDivision,
        subject : boneOrgan,
        cardinality : 1,  
    },
    dummyPredicate : {
        object : boneOrgan,
        subject : individualUri,
        
    }
}

```


```JS
var getRequiredTriples = function(startNode){
   
     

}
```
**[Back to New Software Ontology Approach](New Software Ontology Approach)**