rdf/display/everytime/*

```
display:ClassGroupPage a owl:Class .
```


```
display:forClassGroup
      a       owl:ObjectProperty .
```

```
:uriFinder_forClassGroupChange
    a   <java:edu.cornell.mannlib.vitro.webapp.searchindex.indexing.IndexingUriFinder> ,
        <java:edu.cornell.mannlib.vitro.webapp.searchindex.indexing.URIsForClassGroupChange> .

```

displayTbox/everytime/displayTBOX.n3
```
<java:edu.cornell.mannlib.vitro.webapp.utils.dataGetter.ClassGroupPageData>
    a owl:Class ;
    rdfs:comment "A data getter for a VClassGroup page" .
```