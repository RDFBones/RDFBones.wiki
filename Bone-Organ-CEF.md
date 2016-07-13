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

This part discusses the different types of interfaces and the handling of the data.

The first task that we need to decide, whose skeletal region's _Bone Organs_ has to be displayed for addition.

Here we have to hard code

**Upper Limb**  FMA:7183

* Forearm  : constitutional-subclass
* Carpal Bone : subClass3,
* Metacarpal Bone : subClass2,
* Phalanx of finger : customSubclasses,

**Subclass2**

Here we have to offer the parent class as well.
SubClassEditor 

**customSubclasses**

Here we start from the parent class. Its label is the title of the module. 
* Create a list from the direct subclasses
* If the direct subclass is there (not the proximal, distal, middle) then go on 
* And create a new index 


It gets an object. If the object does not have subclasses, then it does not go further.
Two type : On that 

**Multiple level subclass list**


**Default SubClass List**
 
* Adds the label as title
* Add one single adder element with the label, uri
* Add 3ary subclass list for all subclasses

For : **Metacarpal bone (FMA:9612)**,**Tarsal Bone (FMA:24491)**, **Metatarsal bone (FMA:24492)**,


**Primary Subclass List**

* Adds its label to the title
* Creates a list from the direct subclasses, incorporated itself 
* If the its subclass has subclass then appends a secondary list of

For : **Phalanx of finger (FMA:23914)**, **Phalanx of toe (FMA:24493)**, **Carpal Bone**, **Humerus**, **Femur**, **Tibia**, **Patella**, **Fibula**,


**Secondary Subclass List**

* Adds its label to the title 
* Call 3ary classList of its subclasses

For : **Forearm**, 

__3ary SubclassList__

* Create a list of the subclasses incorpored itself



### Classes with systemic part relations ###





---
[![](images/leftArrow.png)](Skeletal Inventory Pages)
