I started the implementation with creating a new class group, the _Files_. Then I added the _bibo:Document_ and
three other subclasses to it. So on the administrator page the following can be seen.

[[images/fileStore1.png]]


Then I added a new page in the following way.

[[images/fileStore12.png]]

So each individual that added to this the classes of the _Files_ class group will be displayed on the Filestore page. Like this :

[[images/fileStore2.png]]


The next step was to create individual profile pages for the _Document_ instances. This is described here :
* [Custom Individual Page](Custom Individual Page)
But there is a little extension to it. Namely I differentiate the images from the other documents, since the images can be displayed nicely on the page. Let me explain through the next image :

[[images/customClassView.png]]

We can see the to the _bibo:Document_ and to the _bibo:Image_ were an 
