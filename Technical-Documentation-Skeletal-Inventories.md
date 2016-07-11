About the ontological background of the skeletal inventories you can read [here](https://github.com/RDFBones/RDFBones-O/wiki/Skeletal-inventories). 

### FMA Basics ###

At the beginning I would like to introduce the basic structure of FMA ontology that model the human skeleton. One of the most important elements of the FMA ontology for us are the classes for the bone organs.

![screen shot 2016-07-11 at 15 11 11](https://cloud.githubusercontent.com/assets/7580884/16731695/bfc1952c-4779-11e6-90a1-e0375670fd4d.png)

More detailed description of the anatomical model you can read [here](https://github.com/RDFBones/RDFBones-O/wiki/Anatomical model).

So each distinct bone of the human can be found in the subclass tree of the FMA:5038 'Bone Organ'. Moreover FMA contains not only the individual bone organs, but the different subdivisions of the skeleton. The subdivisions are stored as well 
in subclass tree : 

![screen shot 2016-07-11 at 15 36 40](https://cloud.githubusercontent.com/assets/7580884/16732405/48921662-477d-11e6-84fa-559c7aefd54c.png)


### Restriction ####


In this sections I will discuss how FMA stores which bone organ belongs to which subdivision. So if we would like to store not only a bone organ, but a whole bone divisions and with the existing bone divisions, the application has to be aware of the anatomical model, so that the user cannot create inconsistent dataset. For this purpose the ontology defines so-called restrictions. Restriction is set of triples that restricts the way how we can connect different instances.


Let us see an example with the bone organ _Frontal Bone_ (FMA:52734) and the bone division _Neurocranium_ (FMA:53672) . FMA expresses the relationship between the bone organs and bone divisions with the _obo:systemic_part_of_, and _obo:regional_part_of_ predicates. So the task is define the _Frontal Bone_ (FMA:52734) can be connected with the _obo:systemic_part_of_ predicate to only _Neurocranium_( bone division instances. 

This is done in the following way : 

```N3
FMA:52734    rdfs:subClassOf [
    rdf:type    owl:Restriction .
    owl:onProperty   obo:systemic_parts_of .
    owl:hasValueFrom  FMA:53672 . ]
```












In this document I will focus on how can we add _CompletenessDatum_, _BoneSegment_ and _Bone Organ_ instances to a particular skeletal inventory. 

### Single Bones ###

The simples case is when the user adds individual bones as the subject of the investigation. In this case the user has to make two decisions : 

* Which _Bone Organ_ has to be added to inventory
* Is the selected _Bone Organ_ complete or partly present 

Now the interface are not discussed. The following image shows what request comes from the client and how the triples
are created : 

![screen shot 2016-07-11 at 14 32 28](https://cloud.githubusercontent.com/assets/7580884/16730668/8385d578-4774-11e6-8b7f-17fa4db9ce77.png)

[Explanation for the triple graph](RDF Triple Operation Legend)




So in case adding more bone organs to the skeletal inventory the created data structure looks like this : 

![screen shot 2016-06-29 at 00 02 42](https://cloud.githubusercontent.com/assets/7580884/16433896/df1632ee-3d8c-11e6-9de6-8367e9e36b50.png)


### Coherent Skeletal Regions ###

The next type is the coherent skeletal regions. On this part of the software, the user can add complete coherent bones and can define which bone organs are existing from it.


