### Definition of the extension ###

A skeletal inventory extension should enable the researcher to define custom regional parts of certain bones. The bones, to them regional parts are defined, are the subclasses of class _Bone Organ_, and the regional parts in turn the subclasses of _Bone Segment_. The steps of the definition are the following : 

1. Create a new subclass of the _SkeletalInventory_ class. 
2. Create a new or use an existing subclass of the _Thaponomic state datum_ or _Completenes datum_ class (It does not have to be necessarily a direct subclass) 
3. Define by a restriction that our new  _SkeletalInventory_ class can be connected with the _has_part_ predicate only to the defined _Thaponomic state datum_ or _Completenes datum_ class
4. Define the new _Bone Segment_ subclasses - OPTIONAL
5. Define by a restriction that our _Measurement Datum_ class can be connected with the _is about_ predicate only to the selected _Bone Segment_ classes
6. Define by restriction that the new _Bone Segment_ classes are the regional parts of a certain _Bone Organ_ class

The listed steps are illustrated by an example where we want to define the _Front_ and _Back_ part of the _Left Parietal Bone_ as custom regional part : 


![screen shot 2016-05-12 at 23 12 34](https://cloud.githubusercontent.com/assets/7580884/15230728/7f71fc70-1897-11e6-8e5d-29f3d79cee7d.png)


### Skeletal Inventory Interface - Custom Inventory###

Here I would like to explain how the skeletal inventory page should take the custom skeletal inventory definitions into consideration. By the single bone case the page offers all bone organs grouped by subdivisions : 

![screen shot 2016-05-10 at 16 56 56](https://cloud.githubusercontent.com/assets/7580884/15151129/3adc97fa-16d0-11e6-88f8-19d2c6a8f16e.png)

After the selection of a _Bone Organ_ class, the program has to figure out, if any regional part definition of the selected bone organ exists. **Because if any exists then the interface has to offer the custom regional parts**. Since this information is stored in the configuration triples, it is straightforward that we have to perform a query. By most of the queries, there are variables acting as inputs,that needs to be substituted into the query string. In our case the first input is the URI (**?skeletalInventoryURI**) of the skeletal inventory - on whose page are we operating - and the second is the URI (**?selectedBoneOrganURI**) of the selected _Bone Organ_ class.
According to the previously defined configuration of the custom skeletal inventory, the query for the custom bone segments can be formulated as follows.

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
         owl:someValuesFrom   ?selectedBoneOrganURI]
}
````

After running this query we either get a set of custom regional parts or we do not get any. If we get any result then we have to offer the user to select them on the bone editor. In our example if the user clicked on the Left Parietal Bone the following interface should appear : 

![screen shot 2016-05-10 at 19 00 26](https://cloud.githubusercontent.com/assets/7580884/15155160/79bcee00-16e1-11e6-9028-f6911b481da3.png)

Then if we click on one of the regional parts the subeditor should appear the interface where we can select the completeness :

![screen shot 2016-05-10 at 18 49 53](https://cloud.githubusercontent.com/assets/7580884/15154855/089f9a66-16e0-11e6-8c12-ab79e2f287c6.png)

If we click on the done button, the following dataset has to be created :  

![screen shot 2016-05-10 at 18 54 53](https://cloud.githubusercontent.com/assets/7580884/15154985/b6a35d3c-16e0-11e6-9a14-0999a46f30ba.png)

And if we want to add the _Back_ regional part as well, telling the database that it is present as well, then we do not create a new Left Parietal Bone instance, but connect it to the previously created : 

![screen shot 2016-05-10 at 19 01 34](https://cloud.githubusercontent.com/assets/7580884/15155194/a2711f56-16e1-11e6-8718-2f2df90f7d80.png)


Now the question is what happens if the query does not result any regional part. This means we did not define any segment of selected _Bone Organ_ so that we can add the bone only as whole. And this case will always happen by the primary skeletal inventories. So for me the simplest solution would be, that in such cases just to add an _Entire Bone_ instance so that we denote that our _Bone Organ_ have been given as whole. For example the user wants to add an _Occipital Bone_, which does not have any defined regional parts, then the following dataset would be created : 
 
![screen shot 2016-05-10 at 22 11 42](https://cloud.githubusercontent.com/assets/7580884/15160901/32ae0362-16fc-11e6-8a84-afbdb290eb6f.png)

And we would not loose any information because we have the type of the _Bone Organ_ instance as Occipital bone. Moreover in such cases the interface would show the completeness choice immediately : 

![screen shot 2016-05-10 at 19 05 02](https://cloud.githubusercontent.com/assets/7580884/15155289/1e7a3e70-16e2-11e6-8d2f-eea7fc0659d3.png)

So I would suggest is to instead of defining all the certain Entire Bone subclasses, 

![screen shot 2016-05-10 at 19 15 31](https://cloud.githubusercontent.com/assets/7580884/15155616/96090344-16e3-11e6-8cc2-ff569410c45e.png)

but just leave it out, like this : 

![screen shot 2016-05-10 at 19 15 18](https://cloud.githubusercontent.com/assets/7580884/15155628/a1165034-16e3-11e6-8e85-ee32f2a61da3.png)