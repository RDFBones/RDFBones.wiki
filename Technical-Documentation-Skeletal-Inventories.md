About the ontological background of the skeletal inventories you can read [here](https://github.com/RDFBones/RDFBones-O/wiki/Skeletal-inventories). 



At the beginning I would like to introduce the basic structure of FMA ontology that model the human skeleton. One of the most important elements of the FMA ontology for us are the classes for the bone organs.

![screen shot 2016-07-11 at 15 11 11](https://cloud.githubusercontent.com/assets/7580884/16731695/bfc1952c-4779-11e6-90a1-e0375670fd4d.png)

Each of these classes are the subclasses of the FMA:5018 class. More detailed description of the anatomical model you can read [here](https://github.com/RDFBones/RDFBones-O/wiki/Anatomical model).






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


