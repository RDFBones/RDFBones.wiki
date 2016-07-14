In the first case we have get a parent class. For example the _Vertebra_. Then we as for each subClasses and create a list from it. A bone organ editor list.

This is simple and always same. We do not care about existing bone organs. We can add as many as we want.
This is the assembly of multiple custom entry forms, so we send JSON Object to the server. 
Let see the different cases : 


### The discussion of the configuration of the different skeletal regions ###

* [Vertebral Column](Vertebral Column Single Bone Config)
* [Skull](Skull Single Bone Config)
* [Upper Limb](Upper Limb Single Bone Config)
* [Lower Limb](Lower Limb Single Bone Config)
* [Thoracic Bones](Thoracic Bones Single Bone Config)
* [Pelvic Girdle](Pelvic Girdle Single Bone Config)
* [Shoulder Girdle](Shoulder Girdle Single Bone Config)



### UI Generation ###

**Default SubClass List**
 
* Adds the label as title
* Add one single adder element with the label, uri
* Add 3ary subclass list for all subclasses

**Primary Subclass List**

* Adds its label to the title
* Creates a list from the direct subclasses, incorporated itself 
* If the its subclass has subclass then appends a secondary list of

For : _Phalanx of finger (FMA:23914)_, _Phalanx of toe (FMA:24493)_, _Carpal Bone_, _Humerus_, _Femur_, _Tibia_, _Patella_, _Fibula_,

**Secondary Subclass List**
* Adds its label to the title 
* Call 3ary classList of its subclasses

**3ary SubclassList**
* Create a list of the subclasses incorporated itself


**PartlySymmetric**
* Adds itself as title 
* Add for each systemicPart PartlySymmetric 1 

**PartlySymmetric 1**
* Adds itself as title 
* Add for each systemicPart PartlySymmetric 2

**Partly Symmetric 2** 
* List if the object has subclass, otherwise simple adder


### Data Operations ###

```JS
inputClass = {
        value : "this.uri",
        name : "inputClass",
     }
```

``` 
dataOperations.subClass1 = {
   type : "query",
   queryType : "subClassWithout",
   parameters : [inputClass]  
} 
```
```JS
dataOperations.subClass2 = {
    type : "query",
    queryType : "subClassWithout",
    parameters : [inputClass] 
    subClasses : dataOperations.subClass1, 
} 
```
```JS
dataOperations.subClass2 = {
   type : "query",
   queryType : "subClassWithout",
   parameters : [inputClass] 
   subClasses : {
        type : "query",
        queryType : "subClassWithout",
        parameters : [inputClass] 
        subClasses : dataOperations.subClass1,    
]
```





```



``JS
dataInit = [{
  object : "pageData.inputClasses",
  operation : {
     type : "query",
     queryType : "subClass2",
     parameters : [{
         type : sw.gloabal,
         key : "classUri",
         value : "inputClass",
     }]
 }
```




---
[![](images/leftArrow.png)](Skeletal Inventory Pages)
