[Back to Custom Entry Forms](Custom Entry Forms)

The custom entry forms (CEF) are essential part of the VIVO structure. They allow they user to upload triples to the system in a more convenient way. This article explain the mechanism of this feature.

###Definition of a Custom Entry Form ###

Unfortunately the process of a CEF is not configurable by N3 triples. To define what kind of input fields appear on the CEF, and what kind of triples have to be created after the submission is defined a CEF Generator java class. The name of the class is attached to the property with the _vivo:CustomEntryForm_ predicate. For instance like this : 

```N3
vivo:relatedBy       vivo:CustomEntryForm       "RelatedByCustomFormGenerator.java"
```

If we click on a property on a profile page, then VIVO runs a query to find out, if there is CEF defined to the property. If the query return result then the defined class is instantiated and returns the appropriate response. A CEF generator class basically contains two type of information : 

* The FTL template for the form
* And the triples that have to be created after the submission

The next image illustrates the process of the template loading : 

[[images/sw/cefLoad.png]]


In an HTML form each input field has a name. This names correspond to the triple definitions of the class, therefore the server can substitute the submitted values into triples. 


[[images/sw/cefClient.png]]

After the submission the previously instantiated triple 

[[images/sw/customEntryForm.png]]



### Ontology for replacing CEF Generator Classes ###

The problem is with the Java implementation of the generators, that for the creation or modification of CEFs software developer is needed and the whole VIVO application has to be recompiled. To avoid this tedious process for the extension of the webapp, I propose an ontology based custom entry form definition, which would allows to define each element of the CEF through RDF triples. 


The first sketch of the proposed CEF ontology is illustrated on the following image : 

[[images/sw/genericCEF.png]]

In the middle we can see the original definition, with the small modification that the _vivo:CustomEntryForm_ predicates does not point to a class definition, but to a CEF instance.
The specification is divided into two parts. On the left (green) the form specification can be seen. Java would query all the elements that are connected to the CEF instance with the _formElement_ predicate. Then we would iteratively look through the elements and according to their type, we would perform additional queries. For instance if the element is _TableFormElement_ then we have to query further for the additional definition. 

After each peace of information regarding the entry form is obtained, then the the FTL logic assembles the actual response web page for us. Really important the URI of the CEF instance is sent as well to the client, and by the submission it sent back to the server, in order to the server can find the corresponding data definition of the CEF.
