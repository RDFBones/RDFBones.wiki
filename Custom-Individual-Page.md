The source of the customisation of the profile page : 

https://wiki.duraspace.org/display/VIVO/Class-specific+templates+for+profile+pages

The first step is to assign an ftl file to the class : 
 
```
bibo:Document	vitro:customDisplayViewAnnot "documentProfilePage.ftl"^^xsd:string .
```

This custom ftl file aims to display information related to the instance of _bibo:Document_ classes. Let assume we have the following triples in the triplestore.

[[images/biboDataGetterDef.png]]


So if we want to display specific information on our custom profile page, then we need to assing a dataGetter to the class, whose instances have to be displayed in a new way. This dataGetter is responsible for querying the data for the new template files.





The problem is that we can choose only from the VClasses, whose instances will be displayed on the page. I think it only dependent on the interface. I mean if it were achieved, that each class is sent to the list, from where choose for the new page, then I believe the problem could be solved.

The next, which is more related to the file store, that it needs to be figured out, what are the possibilitie to show a predicate in the profile page.

There should be a branching in the uploadFileItem.ftl, according to where it is called. If it is called, from the DocumentIndividualPage, then it has to allow upload only one file. In case it is called from any other type of individual, to which we want to add more images for example to the user.

The ClassGroups are the solution for us. It would be great to define automatically the classgroup, with sparql queries. Right now we can add the classes only to one classgroup. This is just an interface issue.
Task for later. Convenient interface for adding multiple classes to a class group at the same time. This requires an interface that shows all classes in the system.



Every modification on the interface, which influence the data model, should be dowloaded. The reason, is to be able to transfer the knowledge between insititutes.


If we want to add individuals to system, we can only do it directly only for VClasses. So the extension from VClasses to any class is important here as well. This task is important for Page management as well. 
Then if it is there, we should be able to create custom upload forms as well. This are really poor right now. For each class they are the same, except the foaf:Person and its subclasses, where first-, middle- and lastname field appears. 

So the problem is that there is no property group to Video. Thus its profile is quite poor.

These custom view form would similar to the custom entry form, with the difference that they would be connected to classes in the display ontology.


Do it with the fileUploader class simply. 
Then the dataGetters are coming, which helps to find the uploaded files and show it.

Then figure out how 
Second : Then use the /edit/process 


