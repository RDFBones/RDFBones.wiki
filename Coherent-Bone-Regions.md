In the coherent bone region case, that most important task is to find which bone organs are the systemic parts of the selected bone division. This information is stored in the ontology by means of restrictions. A restriction is a set of triple, that can be queried just like any other data stored in triples. 

Let us the the Neurocranium as an example. The following bone organs are the systemic parts of it : 

* Frontal bone
* Occipital bone
* Left parietal bone
* Right parietal bone

_So we have to define that the ontology that the instances of these four classes can be connected with the systemic part predicate only to the instance of Neurocranium_ This is done in the following way : 


```N3
_Frontal Bone_    rdfs:label    [
     a     owl:Restriction .
     owl:someValuesFrom     _NeuroCranium_  .
     owl:onProperty         obo:systemic_part_of . 
]
```

```N3
_Occipital Bone_    rdfs:label    [
     a     owl:Restriction .
     owl:someValuesFrom     _NeuroCranium_  .
     owl:onProperty         obo:systemic_part_of . 
]
```

And so on..

** Loading the custom entry form page **

The application follows the VIVO idea and lets the user add data through custom entry form. Just roughly explained, the server get the URI of the bone division class, and it has to query its systemic parts and show them on the interface.
As we know the data structure of the restriction we can assemble the query : 


```SPARQL

select ?boneOrgan
where {
   ?boneOrgan rdfs:subClassOf  ?restriction .
   ?restriction   rdf:type     owl:Restriction .
   ?restriction   owl:someValuesFrom    ?boneDivision .
   ?restriction  owl:onProperty     obo:systemic_part_of .
}
````


By the application desing we have to be aware, that the user do not necessarily know that the bone the left or the right one. Thus we have to offer to add i.e by the parietal bones that the  












---

[![](images/leftArrow.png)](Skeletal Inventory Specification)
