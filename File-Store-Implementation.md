
## Upload of the files

Due to the lack of data structure related specifaction of the FileStore issue I started the implementation by creating two predicates, the _hasImage_ and the _hasDocument_. These two predicates are in the newly created _File_ ontology. By the way this does not matter a lot now.
In order to see these predicates on the profile pages of the person, we need to define the range class of the predicates to _foaf:Person_, and assign them to a property group, called File. If everything is done then we see the following image at profile page.

[[images/newPredicates.png]]

If we do not define any custom entry form for the _hasImage_ or _hasDocument_ predicates, and we click on the add button, then the default entry form appears. This is not so desirable for us, because we want to upload file, which needs a certain form. To solve this problem, the custom entry form class has to be defined on the object property page. A cut from the object property edit page :

[[images/customEFDef.png]]

The name of the class has to be written into field. In our case, this is the _FileUploadFormGenerator_ class. 
This means, if we send request, that we want to see the entry form of the _hasImage_ or _hasDocument_ predicate, then this FileUploadFormGenerator class will prepare us the response. We only need to define inside, that template file is _fileUpload.ftl_ instead of default one. So if I click on the add button next to hasDocument predicate, the following entry form is shown.

[[images/customEntryForm.png]]


The next step is to define the class, which is responsible for the saving of the uploaded document in the file store and corresponding data in the triple store. This class is the FileUploadController. I believe, for now it does not really matter how do I define it. Relevant is, that this class performs all the operations that is related to the file saving. Important to know, that apart the files uploaded by the user, the individual uri of the person - whose page are we in – is sent as well to the server.
Let us see the triples created during the saving process

```
individualUri file:hasImage/hasDocument (dependind on the form) fileIndividual.
```
```
fileIndividual	vitro:VClass vitro-public:File.
fileIndividual	vitro-public.downloadLocation byteStreamIndividual.
byteStreamIndividual	vitro:VClass vitro-public:FileByteStream.
byteStreamIndividual	vitro-public:directDownloadUrl	downLoadUrl.
byteStreamIndividual	vitro-public:mimeType	mimeType.
byteStreamIndividual	vitro-public:downloadlocation downoadLocation.

```

From these triples the file- and byteStremeIndividual are the newly created instances.The other nodes are coming from the request, or created in Java. 

Which is not yet implemented -but does not take a lot- is to add the description field to each file item. At first the fileUpload.ftl has to be extended with input text field. Then it is value is stored by the _FileUploadController_ class to the fileIndividual:

```
fileIndividual		ourOntology:fileDescription		description.
```

By the way it is almost the same, as triples created at the profile image upload process. The difference that in this case we do not have thumbnail image and predicate is _hasImage_ or _hasDocument_, instead _vitro-public:profileImage_.

Let us jump to the planing level from the implementation level of the file store!

We can consider the above mention 6 triples as a unit, that contains information about file, and its access point is the fileIndividual instance. In my opinion the task is define the predicates, that connect this fileIndividual with instances of the class, to which we want to upload any file.

So the data would like that :

[[images/fileStore.png]]

So as specification I would expect to define the class of the individual instances (depicted with black rectangle) and the predicates (black arrows). 

## The display of the files

To this we need to see how the profile page of an individual is generated. 
At first get the type of the individual (to which class does it belong to).
Then we check all superclasses of the found class.  Then we check all the predicates, whose domain class is at least among these classes. Then show the property groups, that contains at least one such predicate. Now comes the interesting part.  By default VIVO show only a link of the individual, which points to its profile page. But there is possibility to define so called custom view forms, which enables us to display data on the profile page, related to other individuals.
An example for the publication :

[[images/customView.png]]

To achieve this by the hasImage predicate, we need to assign a configuration xml file to the predicate by loading the following triple to the triple store.
The following triple is store in the rdf/display/everytime folder in the third tier :

```
(prefixes)
file:hasImage display:listViewConfigFile "listViewConfig-hasImage.xml" .
```

This xml file contains a query, that defines the data to be extracted for the custom view form, and the name ftl template file. This template file will be filled with the data got by the query. Short implementation note: To show images in html pages we need an <img src=”folder/image.png”>. Therefore only need to query the download location by means of the SPARQL query in the config xml file and substutitute the value into src parameter of the img tag. This is the way how the images are show in the custom vie. Of course it is not a big deal to extend the ftl file and sparql query for showing the description of the files.