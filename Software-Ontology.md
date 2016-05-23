The creation of the triples on the page is much more complex issue than the display of them. Therefore I discuss it at first. Creating triples can be divided into two main types. The first when a new instance of a class is created, and to this instance some other instances are connected. For example when we add new Person, Organisation or Skeletal Inventory to the system. Currently in VIVO this can be done from the admin panel, where we can choose the class of the new instance. Then a form appears which in the most allows the user to add exclusively a label to the new instance. After if we would like to add information to the newly created instance, then the profile page offers the possible predicates. Hereby we arrived to the second type of information entry. When a new triple is created where the subject is an existing instance. 

Let us discuss this second type of the information addition.
This case can be divided again into two main cases. The first is when a new instance is created as object, and the second when the object is an existing instance. So in the second case the number of the instances does not increase, on just a new triple is created.

Specifying the application is nothing else, than the definition of possibilites for creating new triples. In the following I would like to discuss a first design of the software ontology which is capable of modelling of the use case of the primary skeletal inventory.

An add all button can trigger a series of steps. We should be able to define what are the possibilites.

[JavaScript Representation of the Constraints](JavaScript Representation of the Constraints)


If we want to add automatically a set of instances, then we have to check the triples with cardinality 1. And if one of the predicates with cardinality 1 can be only choose from a set of existing states, then ok.

So task is to write an algorithm that allows the add all button. 


[New approach (not complete)](New Software Ontology Approach)

[Simplified Use Case](Simplified Use Case)


**[Back to home](New Software Ontology Approach)**
