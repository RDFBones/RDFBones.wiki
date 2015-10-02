## Creating VClassgroup


rdf/applicationMetadata/firsttime/classgroups.rdf

```
<rdf:Description rdf:about="http://vivoweb.org/ontology#vitroClassGrouppublications">
    <rdf:type rdf:resource="http://www.w3.org/2002/07/owl#Thing"/>
    <rdfs:label xml:lang="en-US">research</rdfs:label>
    <vitro:modTime rdf:datatype="http://www.w3.org/2001/XMLSchema#dateTime">2009-12-27T08:36:28</vitro:modTime>
    <rdf:type rdf:resource="http://vitro.mannlib.cornell.edu/ns/vitro/0.7#ClassGroup"/>
    <vitro:displayRank rdf:datatype="http://www.w3.org/2001/XMLSchema#int">8</vitro:displayRank>
  </rdf:Description>
```
```
display:eventsDataGetter
      a <java:edu.cornell.mannlib.vitro.webapp.utils.dataGetter.ClassGroupPageData>;
      display:forClassGroup
              vivoweb:vitroClassGroupevents .
```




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

## Definition of a class being in the class groups

productMOds/WEB-INF/ontologies/update16to17/oldAnnotations/initialTBoxAnnotations.n3

```
obo:ERO_0000071
      rdfs:label "Software"@en-US ;
      vitro:inClassGroup <http://vivoweb.org/ontology#vitroClassGrouppublications> .
```


## Definition of a Class Group page


rdf/display/firsttime/menu.n3 :

```
display:People 
    a display:Page ;    
    a display:ClassGroupPage;
    display:forClassGroup vivoweb:vitroClassGrouppeople ;
    display:title "People" ;
    display:urlMapping "/people" ;
   	display:hasDataGetter display:peopleDataGetter .
```