Due to the lack of data structure related specifaction of the FileStore issue I started the implementation by creating two predicates the hasImage and the hasDocument. These two predicates are in the newly created File ontology. By the way this does not matter a lot now.
In order to see this predicate in the profile pages of the person, we need to define the range class of the predicates to foaf:Person, and assign them to a property group, called File. If everything is done then we see the following image at profile page.

[[images/newPredicates.png]]

If we do not define any custom entry form for the hasImage or hasDocument predicates, and we click on the add button, then the default entry form appears. This is not so desirable for us, because we want to upload file, which need a certain form. To solve this problem, the custom entry form class has to be defined on the object property page. We see a cut from the object property edit page.

[[images/customEFDef.png]]

Into field the name of the class has to written. In our case, this is the FileUploadFormGenerator class. 
This means, if we send request, that we want to see the entry form of the hasImage orhasDocument predicate, then this FileUploadFormGenerator class will prepare us the response. We only need to define inside, that template file is fileUpload.ftl instead of default one. So if I click on the add button next to hasDocument predicate, the following entry form is shown.

[[images/customEntryForm.png]]


The next step is to define the class, which is responsible for the saving of the uploaded document in the filestore and corresponding data in the triple store. This class is the FileUploadController. I believe, for now it does not really matter how do I define it. Relevant is, that this class performs all the operations that is related to the file saving. Important to know, that apart the files uploaded by the user, the individual uri of the person - whose page are we in – is sent as well to the server.
Let us see the triples, during the saving process

```
individualUri		file:hasImage/hasDocument (dependind on the form)				**fileIndividual**.

```

