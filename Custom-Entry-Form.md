


An input form is an HTML form that contains different fields. The fields could be text boxes, selector elements, datum field etc.. Really important that each data field has a name, so that the server can identify the data entered to the form. After the user clicks on the submit button, an HTTP request containing the data map, is generated.

The next image illustrates an HTML form that allows the user to upload new information to person : 

![screen shot 2016-05-24 at 12 41 42](https://cloud.githubusercontent.com/assets/7580884/15501282/ef74a7fc-21ac-11e6-8c5c-fb4abfe16fc1.png)

After the submission the depicted HTTP request is generated. Then the task of the server is interpret the data create the triple that has to be stored in the database.

### Custom Entry Form in VIVO ###

In VIVO it is possible to define so called Custom Entry Forms. Since each data entry process is initiated by clicking on predicates, the custom entry form definition is associated to the properties. As opposed to the data display, where the date from the database has to appear on the UI, here the data entered to the UI has to be stored in the database.

The definition of a VIVO custom entry form consist of two parts. The first is the template file, that is actually the form definition, and the second is the RDF triples to be stored in the database after form the submission. In VIVO these information is defined in a so called Generator class, and this generator class name is connected to the property with the predicate _vitro:customEntryFormAnnot_. An example for this : 

```N3
<http://vivoweb.org/ontology/core#featuredIn>
	vitro:customEntryFormAnnot 
	"edu.cornell.mannlib.vitro.webapp.edit.n3editing.configuration.generators.DocumentUploadFormGenerator"^^<http://www.w3.org/2001/XMLSchema#string> .
```

---
[![](images/leftArrow.png)](Web applications and VIVO)