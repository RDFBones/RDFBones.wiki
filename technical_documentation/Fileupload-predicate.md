Let assume we are on the profile page of the _instance1_. Then we click on the add button next to the _objectProperty1_ button. Since the range of the property is the _Class2_ therefore the we can create instances of _Class2_, _Class21_, _Class22_. 
But if we want to add an existing ones, we need to know that for example the i3 instance starts with the letter "i", unless we cannot add them. So I propose to implement a list on the entry forms, which offers all the instance that can be added to the individual.


[[/images/assignInstance.png]]



So in our case the _i1_, _i2_ and _i3_ instances in the grey box could be added.

This list would not just make the application more convenient, but it could prevent adding inconsistent data, by caring about the cardinalities. 
Imagine, that we have an _inverseObjectProperty1_ which has conversely the domain _Class2_ and the range _Class1_, and this inverse property have a cardinality 1. So if we have the following arrangement we can only offer the _i3_ and _i4_ instances.


[[/images/assignInstance2.png]]


Because we cannot a new _Class1_ instance to i2. 