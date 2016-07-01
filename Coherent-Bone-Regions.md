### Ontological Background ###

In the coherent bone region case, that most important task is to find which bone organs are the systemic parts of the selected bone division. This information is stored in the ontology by means of restrictions. A restriction is a set of triple, that can be queried just like any other data stored in triples. 

Let us the the Neurocranium as an example. The following bone organs are the systemic parts of it : 

* Frontal bone
* Occipital bone
* Left parietal bone
* Right parietal bone


The definition of the restriction look as follows (simplified because I used the labels instead of the uris) : 

```N3
_Frontal Bone_    rdfs:label    [
     a     owl:Restriction .
     owl:someValuesFrom     _Neurocranium_  .
     owl:onProperty         obo:systemic_part_of . 
]
```

```N3
_Occipital Bone_    rdfs:label    [
     a     owl:Restriction .
     owl:someValuesFrom     _Neurocranium_  .
     owl:onProperty         obo:systemic_part_of . 
]
```

As everything is stored in triples, we can write a query that returns the systemic parts of a particular bone division : 

```SPARQL
select ?boneOrgan
where {
   ?boneOrgan     rdfs:subClassOf        ?restriction .
   ?restriction   rdf:type               owl:Restriction .
   ?restriction   owl:someValuesFrom     ?boneDivision .
   ?restriction   owl:onProperty         obo:systemic_part_of .
}
````

This is the really basics of the generation of the custom entry forms of the different bone divisions. In the following part I go into a more details of the special cases.


### Different types of custom entry forms ###


**Symmetric bone divisions**

I called the first group of bone division symmetric bone divisions. In this case there are three bone divisions to choose from. The left, the right and the general. 

The general illustration of the structure : 

![screen shot 2016-07-01 at 00 42 53](https://cloud.githubusercontent.com/assets/7580884/16506756/d4c1613a-3f24-11e6-9d40-b347a6dfd0a0.png)


Implementation of the custom entry form for such bone divisions  [![](images/rightArrow1.png)](Symmetric Bone Divisions)


**Partly Symmetric Bone Divisions**

In this case we have only one type of bone division (no left and right), but it contains such bone organs that could have left and right parts. We would like to offer the possibility, to add general bone organs of these types if the user do not know exactly if the bone organ left or right. 

In the ontology these type of bones looks like this : 

![screen shot 2016-07-01 at 10 56 28](https://cloud.githubusercontent.com/assets/7580884/16516829/966542e8-3f7a-11e6-9054-db76ddc46a9f.png)


Implementation of the custom entry form for such bone divisions  [![](images/rightArrow1.png)](Party Symmetric Bone Divisions)


**Divided Bone Divisions**

In this case the bones are not divided by left and right, but by an other scheme. The ontology generally looks like this : 

![screen shot 2016-07-01 at 11 16 38](https://cloud.githubusercontent.com/assets/7580884/16517370/4d8f939a-3f7d-11e6-8250-d998992259c3.png)


Implementation of the custom entry form for such bone divisions  [![](images/rightArrow1.png)](Divided Symmetric Bone Divisions)



---
[![](images/leftArrow.png)](Skeletal Inventory Specification)
