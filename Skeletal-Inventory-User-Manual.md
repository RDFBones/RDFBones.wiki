### Menu Page ###

On the menu elements of VIVO there is tab with the name _Skeletal Inventories_. Clicking on the link redirects us to the following page: 

![screen shot 2016-09-18 at 22 16 45](https://cloud.githubusercontent.com/assets/7580884/18618777/c6b226da-7ded-11e6-9ea0-5d7dce5f1ff6.png)

**Figure:** Menu Page for Skeletal Inventories

The page offers list where the type of the skeletal inventories can be selected, which has to be added. Furthermore a list which displays the existing skeletal inventories. Initially the following three types of skeletal inventories can be added:

![screen shot 2016-09-18 at 22 21 54](https://cloud.githubusercontent.com/assets/7580884/18618806/52485e44-7dee-11e6-8146-b883e6b2dea4.png)

**Figure:** Types of Primary Skeletal Inventories

It is important to note that _Primary SkeletalInventory_ is identical to the _Primary Skeletal Inventory for fresh bone material_.

### Primary Skeletal Inventory for fresh bone material ###

The profile page for _Primary Skeletal Inventory for fresh bone material_ show the added bones in seven tabs: 

![screen shot 2016-09-19 at 00 14 40](https://cloud.githubusercontent.com/assets/7580884/18619490/27cab8f0-7dfe-11e6-943a-530c3162d66c.png)
**Figure:** Skeletal Region Tabs

The following pages explain the usage of the different skeletal regions: 

* [[Skull | Skull Primary Skeletal Inventory Interface ]]
* [[Shoulder Girdle | Shoulder Girdle Primary Skeletal Inventory Interface ]]
* [[Upper Limb | Upper Limb Primary Skeletal Inventory Interface ]]
* [[Vertebral Column | Vertebral Column Primary Skeletal Inventory Interface ]]
* [[Thorax | Vertebral Column Primary Skeletal Inventory Interface ]]
* [[Bony Pelvis | Bony Pelvis Primary Skeletal Inventory Interface ]]
* [[Lower Limb | Lower Limb Primary Skeletal Inventory Interface ]]


Each individual bone of human skeleton is represented as subclass of the class _Bone Organ_ of the [FMA || https://github.com/RDFBones/RDFBones-O/wiki/Anatomical-model]] ontology. Moreover each bone organ belong as 
well to one ore more skeletal subdivision. In the case the user knows that certain added bone organs belong to one
specific individual then it is possible to create instances of these skeletal subdivisions and add to them their bone
organs. Furthermore there are some case where the skeletal division are actually the part of other skeletal division.






### Main Page ###

The main page for skeletal inventories is similar to the conventional VIVO pages. There are different tabs in order to structure the information to display. The tabs contain just like in VIVO data tables, on whose headers there is a link to jump on the entry form to add data.

<img src="https://cloud.githubusercontent.com/assets/7580884/18248914/74196bee-737b-11e6-8c91-de7fc82363f5.png" align="center" height="600">

The data of the skeletal inventories are divided into 7 tabs, for the seven main skeletal region of the human skeleton. 

### Entry Forms ###

To see what kind of data is stored to skeletal inventories it is necessary to understand the function of the entry forms. In the following the three types of entry forms are explained.

**Adding Coherent Skeletal Divisions**

In our case the skeletal divisions that contains other skeletal divisions are called coherent skeletal divisions.
To this group the following skeletal divisions belong: 

* _Skull_
* _Vertebral Column_
* _Pelvic Girdle_

The functionality of the forms for adding such data can be found on the following page : 

[Entry form for coherent skeletal divisions](Entry form for coherent skeletal division)

**Adding Skeletal Division**

The difference that we are adding here only one skeletal division, which contains the selected bone organs.

[Entry form for skeletal divisions](Entry form for skeletal regions)

**Adding Bone Organs**

For each tab on the skeletal inventory profile page, there exists one bone organ adder interface, that allows the addition of the bone organs of the skeletal regions. The usage of the interface is self-explanatory.

### Sub Profile Pages ###

As we have seen there are three levels of skeletal elements to add. For all these three there are different profile pages.

**Coherent Skeletal Division**

The profile page for _Coherent Skeletal Divisions_ has the following layout: 

![screen shot 2016-09-05 at 17 46 02](https://cloud.githubusercontent.com/assets/7580884/18252819/e7576c54-7390-11e6-816c-b412ac0a7bb7.png)

The first field is link to the skeletal inventory profile page, where the division belongs to. The second field is for the label, which is editable on page. The third field is for the images, which is editable as well on the page. Finally the data table that contains each sub skeletal division, which the skeletal division consists of.
The links of the data entries of the data table _Systemic Parts_: 
* Edit Link : Jump to the profile page of the sub skeletal division
* Delete Link : Delete the whole sub skeletal division with all of its bone organs
* X - Link : Delete the sub skeletal division just from the skeletal division

**Skeletal Division**

![screen shot 2016-09-05 at 18 04 19](https://cloud.githubusercontent.com/assets/7580884/18253215/3c023912-7393-11e6-934e-6d677d7227b6.png)

This is exactly the same like the previous, the only difference that the data table contains the bone organs. 
The links of the data entry : 
* Edit Link : Jump to the profile page of the bone organ
* Delete Link : Delete the bone organ
* X - Link : Delete the bone organ just from the skeletal division

**Bone Organ**

![screen shot 2016-09-05 at 18 08 38](https://cloud.githubusercontent.com/assets/7580884/18253296/cb4a7102-7393-11e6-9c08-b8ebe6093976.png)

This page is as well really similar. There is additionally the possibility for adding description to the bone organ. 
Moreover the completeness can be set on line.


---
[![](images/leftArrow.png)](User Manual)
