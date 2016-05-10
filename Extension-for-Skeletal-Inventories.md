### Definition of the extension ###

A skeletal inventory extension should enable the researcher to define custom regional parts of the bones. The steps of the definition are the following : 

1. Create a new subclass of the _SkeletalInventory_ class. 
2. Create a new subclass of the _Measurement Datum_ class (It does not have to be necessarily a direct subclass)
3. Define by a restriction that our new _SkeletalInventory_ class can be connected with the _has_part_ predicate only to the new _Measurement Datum_ class
4. Define the new _Bone Segment_ subclasses
5. Define by a restriction that our new _Measurement Datum_ class can be connected with the _is about_ predicate only to the new _Bone Segment_ classes
6. Define by restriction that the new _Bone Segment_ classes are the regional parts of a certain _Bone Organ_ class

The listed steps are illustrated by an example where we want to define the _Front_ and _Back_ part of the _Left Parietal Bone_ as custom regional part


![screen shot 2016-05-10 at 18 32 09](https://cloud.githubusercontent.com/assets/7580884/15154384/8ad90a10-16dd-11e6-8842-1bfc94cbabbc.png)




### Skeletal Inventory Interface - Primary Skeletal Inventory ###

Here I would like to explain how the skeletal inventory page should take the custom skeletal inventory definitions into consideration. By the single bone case the page offers all bone organs grouped by subdivisions : 

![screen shot 2016-05-10 at 16 56 56](https://cloud.githubusercontent.com/assets/7580884/15151129/3adc97fa-16d0-11e6-88f8-19d2c6a8f16e.png)

After the selection of a _Bone Organ_ class, the program has to figure out, if by the skeletal inventory type the user works with, exist regional part definition of the the selected bone organ. Because if it exists then the interface has to 
offer the custom regional parts.

According to the previously defined configuration of the new type of skeletal inventory the query looks like this :
````
the inputs are the ?skeletalInventoryUri and ?selectedBoneOrgan
`````

```SPARQL
select ?customBoneSegments 
where {
   ?skeletalInventoryUri       rdf:type   ?skeletalInventoryType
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
````

After running this query we either get a set of custom regional parts or, we do not get any. If we get ones then we have to offer the user to select them on the bone editor. So in our example if the user clicked on the Left Parietal Bone the following interface should appear : 

![screen shot 2016-05-10 at 19 00 26](https://cloud.githubusercontent.com/assets/7580884/15155160/79bcee00-16e1-11e6-9028-f6911b481da3.png)


Then if we click on one of the regional parts the subeditor should appear the interface where we can select the completeness :

![screen shot 2016-05-10 at 18 49 53](https://cloud.githubusercontent.com/assets/7580884/15154855/089f9a66-16e0-11e6-8c12-ab79e2f287c6.png)

If we click on the done button, the done button the following dataset should appear : 

![screen shot 2016-05-10 at 18 54 53](https://cloud.githubusercontent.com/assets/7580884/15154985/b6a35d3c-16e0-11e6-9a14-0999a46f30ba.png)

And if we want to add the _Back_ regional part as well, then we do not create a new Left Parietal Bone instance, but connect it to the previously created.

![screen shot 2016-05-10 at 19 01 34](https://cloud.githubusercontent.com/assets/7580884/15155194/a2711f56-16e1-11e6-8718-2f2df90f7d80.png)

Now the question is what happens if the query does not result any regional part. Then my solution would be to display the following interface : 

![screen shot 2016-05-10 at 19 05 02](https://cloud.githubusercontent.com/assets/7580884/15155289/1e7a3e70-16e2-11e6-8d2f-eea7fc0659d3.png)

which has again completeness state selector interface. And after the done button store the following dataset : 

![screen shot 2016-05-10 at 19 07 09](https://cloud.githubusercontent.com/assets/7580884/15155352/6910b9e6-16e2-11e6-9549-b451638c0e67.png)

So I would suggest is to instead of defining all the certain Entire Bone subclasses, 


![screen shot 2016-05-10 at 19 15 31](https://cloud.githubusercontent.com/assets/7580884/15155616/96090344-16e3-11e6-8cc2-ff569410c45e.png)

but just leave it out, like this : 

![screen shot 2016-05-10 at 19 15 18](https://cloud.githubusercontent.com/assets/7580884/15155628/a1165034-16e3-11e6-8e85-ee32f2a61da3.png)

And if we operate on a primary skeletal inventory, then the above written query will not find any regional part definition to any Bone Organ subclasses, so the Entire Bone instance will be created automatically. And we do not loose any information because the regional part predicate will denote, to which bone organ our entire bone belongs.

