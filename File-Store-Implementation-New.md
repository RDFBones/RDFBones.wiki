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

We can see the to the _bibo:Document_ and to the _bibo:Image_ were an customDisplayViewAnnotation ftl assigned. Then I realised that only the Images (or its subclasses) are displayed on a different way, and all other subclasses of the _bibo:Document_ are displayed in same way. Later we will see images who they look.

Before uploading a File to the document item it looks like this :

[[images/noFileYet.png]]

To upload a new file we need to click on the add file button. This button is configured as any button for the predicates in the propertygroups. So I could assign to them a custom entry form, which has now much larger importance than before. With this class we can define, what should happen on the data level during the upload process. Let us see how our data structure looks. This was adopted from the profile page upload process.

[[images/fileUploadTriples.png]]




