### Introduction ###


As the human skeleton has a well defined structure, our application has to be aware of it. This document aims to introduce how the relations of the human skeleton is represented in the FMA ontology, and how can an application be built based on this information.

The goal of the skeletal inventories is to allow the users to create instances of different bone organs or skeletal divisions and add various information about them. This means, above the structure of the human skeleton it is important to know how the bone organs and skeletal divisions are addressed as dataset. About this issue you can read [here](https://github.com/RDFBones/RDFBones-O/wiki/Skeletal-inventories). 

### FMA Basics ###

The most fundamental elements of FMA ontology regarding the human skeleton are the _Bone Organs_. All individual bones can be found as the subclasses of the class "Bone Organ" (FMA:5018).

![screen shot 2016-07-11 at 15 11 11](https://cloud.githubusercontent.com/assets/7580884/16731695/bfc1952c-4779-11e6-90a1-e0375670fd4d.png)

A more detailed description of the anatomical model you can read [here](https://github.com/RDFBones/RDFBones-O/wiki/Anatomical model).

Moreover FMA contains not only the individual bone organs, but the different subdivisions of the skeleton. The subdivisions are stored as well in a subclass tree : 

![screen shot 2016-07-11 at 15 36 40](https://cloud.githubusercontent.com/assets/7580884/16732405/48921662-477d-11e6-84fa-559c7aefd54c.png)

### Restrictions ####

This section discusses how FMA stores information on which bone organ belongs to which skeletal division. So if we would like to store not only a bone organ, but a whole skeletal divisions and with the existing bone divisions, the application has to be aware of the anatomical model, in order to create only consistent datasets. For this purpose the ontology contains so-called restrictions. A restriction is set of triples that tells us the way in which we can connect different instances.

Let us see an example with the bone organ _Frontal Bone_ (FMA:52734) and the skeletal division _Neurocranium_ (FMA:53672). The FMA expresses the relationship between the bone organs and skeletal divisions with the _obo:systemic_part_of_, and _obo:regional_part_of_ predicates. So the task is to define that _Frontal Bone_ (FMA:52734) can be connected with the _obo:systemic_part_of_ predicate exclusively to instances to the _Neurocranium_ skeletal division. 

This is done in the following way : 

```N3
FMA:52734    rdfs:subClassOf [
    rdf:type           owl:Restriction .
    owl:onProperty     obo:systemic_parts_of .
    owl:hasValueFrom   FMA:53672 . ]
```

The advantage of the triple-based definition is that anatomical model can obtained through SPARQL queries as a dataset. So it is to build the web application dynamically, so that the interface elements were generated based on the results of queries on the ontology. In the following section discusses skeletal elements are added to the skeletal inventories


### Adding skeletal elements to skeletal inventories ###

In our application we provide the user the possibility to add _Single Bones_, _Coherent Skeletal Regions_ and _Skeletal Subdivision_. In the following parts I discuss briefly the triples generated during this cases.

**Single Bones**

The simplest case is when the user adds individual bones as the subject of the investigation. In this case the restrictions on the systemic_part_of and _regional_part_of do not play any role, because we do not create any instance of any skeletal subdivision.

Let us see what roughly how the process works. Please disregard for now how the interface were generated. In this case the user makes two decision : 

* Which _Bone Organ_ has to be added to inventory
* Is the selected _Bone Organ_ complete or partly present 

![screen shot 2016-07-11 at 14 32 28](https://cloud.githubusercontent.com/assets/7580884/16730668/8385d578-4774-11e6-8b7f-17fa4db9ce77.png)

[Explanation for the triple graph](RDF Triple Operation Legend)



**Coherent Skeletal Regions**

To this category the following skeletal divisions belong : 

* Skeleton of Pectoral Girdle
* Skeleton of Forearm
* Set of Carpal Bones
* Set of Metacarpal Bones
* Skeleton of Free Lower Limb
* Set of Tarsal Bones
* Set of Metatarsal Bones

In this case the restrictions has to be considered. The main difference that originally a skeletal subdivision is selected, then the user has choose at least one bone organ with the particular completeness state. Therefore the sent data structure contains a list (depicted with blue), from which server generates the appropriate instances : 

![screen shot 2016-07-11 at 16 20 47](https://cloud.githubusercontent.com/assets/7580884/16733839/773b0a40-4783-11e6-84d6-abb731726414.png)


**Skeletal Subdivisions**

To this category the following skeletal divisions belong : 

* Skull
* Vertebral Column
* Bony Pelvis


This case is really similar to the previous. The only difference that we add an additional skeletal division instance, whose systemic parts will be the selected skeletal divisions, bone organ systemic part. So the data object coming from client contains two lists : 

![screen shot 2016-07-11 at 16 34 55](https://cloud.githubusercontent.com/assets/7580884/16734330/6b19a51c-4785-11e6-88f7-4343a68c8567.png)


And accordingly the created data structure : 

![screen shot 2016-07-11 at 16 35 41](https://cloud.githubusercontent.com/assets/7580884/16734348/86f25f40-4785-11e6-9a3b-c38981f109a4.png)

Software implements Skeletal Subdivision [![](images/rightArrow.png)](Skeletal Subdivisions SW)

---

[![](images/leftArrow.png)](Technical Documentation Skeletal Inventories)
