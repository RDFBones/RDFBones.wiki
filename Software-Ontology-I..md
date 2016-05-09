[Back](Design Issues)

On the Skeletal Inventory Page there should appear two types of data list. On is the Coherent Bone Regions, and the second is the Single Bones. Both dataset connected to the Skeletal Inventory instance with the predicate obo:part_of predicate.

Let me start with the coherent bones. In this case the bones are organised into skull subdivisions. Thus I have to create a small tree a display the data sorted into the leaf nodes of the tree. Like this : 

![screen shot 2016-05-09 at 19 37 12](https://cloud.githubusercontent.com/assets/7580884/15122027/73866e5e-161d-11e6-800b-a1389485b8fa.png)

The goal of the software ontology is to try to generalise problems, and let the developer make the application on a higher level logic. The idea is that the application could work based on triples of the software ontology. So the developer not necessarily had to write everything, but the framework would make it based on the triples.

Let us model this tree structure problem. My first step is to create a class called _sw:SubClassTree_ (sw is the prefix for the software ontology), that has predicate to, by means the parent class of the tree structure is defined. The following image shows the ontology an the dataset : 

![screen shot 2016-05-09 at 19 44 22](https://cloud.githubusercontent.com/assets/7580884/15122267/8a68d1e2-161e-11e6-938f-b01cb1e5feba.png)

Let us go further with the modelling. On the skeletal inventory page we have a section where we would like to add the display the single bones. This requires as well a tree structure but a more complex one because to the Bone Organ classes to select are not defined by _rdfs:subClassOf_ but by a restriction on the predicate obo:systemic_part_of. 

![screen shot 2016-05-09 at 19 14 44](https://cloud.githubusercontent.com/assets/7580884/15121314/4f20bf68-161a-11e6-8674-df6b670f6433.png)

This has to loaded from the following ontology subset : 

![screen shot 2016-05-09 at 19 21 16](https://cloud.githubusercontent.com/assets/7580884/15121490/38c289f8-161b-11e6-8749-eaf5b1e89f3e.png)

To be able to model this tree structure I have to be able to model this advanced tree I need to create an extension to the above describen _sw:SubClassTree_, so that I can define that the tree has to goes on after subclass relations with the searching for the classes that appear in a restriction with the leaf nodes.

![screen shot 2016-05-09 at 19 58 00](https://cloud.githubusercontent.com/assets/7580884/15122660/5bcdeb18-1620-11e6-820a-3dd656d96110.png)

