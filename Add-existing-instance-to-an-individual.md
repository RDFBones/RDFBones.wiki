Image that we have to following triples in our system.

[[images/assignInstance.png]]


Then we go the profile page of _instance1_ and want to add an existing individual with the predicate _objectProperty1_. Then we can create a new, or choose from an existing one. If we want to add an existing one, then it is a little bit inconvenient. The problem is in the current VIVO implementation, that we need to no the starting letters of the instances, because unless VIVO does not offer them for the adding. 
The idea is to implement a modules which would list the possible instance to add on custom entry forms. So it would take care for displaying _i2_, _i3_ and _i4_ in a list on the custom entry form of the _objectProperty1_. Additionally it would care about the cardinalities. If we define the cardinality of the _objectProperty1_ is 1 then, we have to care that the user could only add one from _i2_, _i3_ and _i4_.

Moreover we have to care about the other direction. If the _objectProperty1_ has an inverse property i.e. _inverseObjectProperty1_, with the cardinality 1 as well, and one from _i2_, _i3_ and _i4_ has a connection to any instance of _Class1_ then it should be excluded from the offered files. Like this : 

[[images/assignInstance2.png]]
