The _Skull_, just like the [[Vertebral Column | Vertebral Column Primary Skeletal Inventory Interface]] and the [[Bony Pelvis | Bony Pelvis Primary Skeletal Inventory Interface]], is not a bone organ but a skeletal subdivision. The peculiarity of the _Skull_ and the above mentioned two subdivisions is, that they do not consist of bone organs, but of other skeletal subdivisions, and these 'sub' subdivisions consist of bone organs. These skeletal divisions are called in the documentation coherent skeletal divisions. 
So the skeletal inventory profile page offers the following three different possibilities: 

1. Adding single bones, which let the user add any bone organ, without associating it to any skeletal subdivision.
2. Adding skeletal subdivisions, where the page offers the bone organs of the skeletal division to select. Here the selected ones are associated with the automatically created skeletal subdivision instance. 
3. Adding coherent skeletal divisions, where the page offers the skeletal 'sub' subdivisions of the coherent skeletal division. In order to select a 'sub' subdivision, it is necessary to select its bone organs, just like in the previous case. Then the added 'sub' subdivisions are associated with the automatically created coherent skeletal division instance. 

### Content of _Skull_ tab ###

![screen shot 2016-09-19 at 00 31 54](https://cloud.githubusercontent.com/assets/7580884/18619580/7f28400c-7e00-11e6-8c03-e9ef2c1c8110.png)

**Figure:** Three fields of the _Skull_ tab

It can be seen on the previous image that there are three data fields for the three possibilities. The following section explains the functions of the corresponding entry forms, which can be called from the plus button on the top of each field.

### Adding Single Bones ###


![screen shot 2016-09-18 at 23 34 07](https://cloud.githubusercontent.com/assets/7580884/18619275/6ab3a204-7df8-11e6-80e4-57635f7e7f47.png)
**Figure:** Single bone entry form for _Skull_

The image above shows the state of the webpage when a _Mandible_ is added. The interface then offers a selector element that lets the user select if the bone is complete or partly present. We should note that there are some bones, such as the _Lacrimal Bone_, for which there are left and right variants. Thus, there is the possibility to add the left, the right or the neutral (neither left, nor right) one in the case if it is not decidable if the bone organ is the left or the right one.

![screen shot 2016-09-18 at 23 38 14](https://cloud.githubusercontent.com/assets/7580884/18619295/fd3592fe-7df8-11e6-8812-8293feca9837.png)
**Figure:** Selector for paired bones

Moreover in the case a bone organ was added, the selector field does not disappear, thus it is possible to add arbitrary many bones from the same type.

### Adding skeletal subdivision ###

The interface offers at the beginning the selection of the skeletal subdivision to add. 

![screen shot 2016-09-18 at 23 41 00](https://cloud.githubusercontent.com/assets/7580884/18619314/8155a376-7df9-11e6-9e98-c0f838a65d33.png)

**Figure:** Skeletal Subdivision Selector

After the selection, the bone organs of the selected subdivision appear, just like with the single bone entry form.

![screen shot 2016-09-18 at 23 42 34](https://cloud.githubusercontent.com/assets/7580884/18619322/9b84c326-7df9-11e6-89a0-1a0431e61afd.png)

**Figure:** Adding bone organs of the selected skeletal division

It is important to note that here it is allowed to add just one instance of each bone. So after the selection, the bone organ selector field disappears. However in the case of paired bones, the interface allows to add both the left bones.

![screen shot 2016-09-18 at 23 44 38](https://cloud.githubusercontent.com/assets/7580884/18619333/e297eef0-7df9-11e6-954a-558c00400776.png)
**Figure:** Added _Occipital Bone_

Moreover, the list icon next to the _Frontal Bone_ indicates that there are existing _Frontal Bones_ added to the skeletal inventory, thus it is possible to choose if an existing bone is to be selected or a new entry to be added.

After the submission, the application automatically creates an instance representing the skeletal subdivision and connects the added bone organs to it.

### Adding Coherent Skeletal Division

The addition of  coherent skeletal division have almost the same interface as the previous ones. 

![screen shot 2016-09-18 at 23 48 53](https://cloud.githubusercontent.com/assets/7580884/18619355/85a75522-7dfa-11e6-819b-04ee4485316c.png)

The rule is, if a new _Skull_ is to be created, then at least a _Viscerocranium_ or a _Neurocranium_ has to be added as well. And to add any of these, either an existing one has to be selected (which, in the example given, is possible for the the _Neurocranium_) 

![screen shot 2016-09-18 at 23 51 20](https://cloud.githubusercontent.com/assets/7580884/18619383/ddfc9c50-7dfa-11e6-8aef-e0ca8ca0026d.png)
**Figure:** After clicking on the list icon next to _Neurocranium_

or at least one bone organ has to be added to the newly created skeletal subdivision.


----
[![](images/leftArrow.png)](Skeletal Inventory User Manual)



