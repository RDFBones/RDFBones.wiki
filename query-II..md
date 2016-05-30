Input
```SPARQL
?skeletalInventoryURI 
?selectedBoneOrgan
```

Query : 

```SPARQL
select ?customBoneSegments 
where {
   ?skeletalInventoryURI       rdf:type   ?skeletalInventoryType
   ?skeletalInventoryType      rdfs:subClassOf   [ a owl:Restriction,
         owl:onProperty   _has part_,
         owl:someValuesFrom   ?measurementDatum ]
   ?measurementDatum     rdfs:subClassOf   [ a owl:Restriction,
         owl:onProperty   _is about_,
         owl:someValuesFrom   ?customBoneSegments ]
   ?customBoneSegments    rdfs:subClassOf   [ a owl:Restriction,
         owl:onProperty   obo:regional_part_of,
         owl:someValuesFrom   ?selectedBoneOrgan]
}
```

[![](images/leftArrow.png)](Page Routine for Skeletal Inventory)