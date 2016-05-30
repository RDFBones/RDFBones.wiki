Input
```SPARQL
?skeletalInventoryURI
?selectedBoneSegment 
```

Query : 

```SPARQL
select ?possibleBoneOrgans 
where {
   ?skeletalInventoryURI       rdf:type   ?skeletalInventoryType
   ?skeletalInventoryType      rdfs:subClassOf   [ a owl:Restriction,
         owl:onProperty   _has part_,
         owl:someValuesFrom   ?measurementDatum ]
   ?measurementDatum     rdfs:subClassOf   [ a owl:Restriction,
         owl:onProperty   _is about_,
         owl:someValuesFrom   ?selectedBoneSegment ]
}
````

[![](images/leftArrow.png)](Page Routine for Skeletal Inventory)