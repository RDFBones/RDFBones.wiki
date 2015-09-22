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

To upload a new file we need to click on the add file button. This button is configured as any button for the predicates in the propertygroups. So I could assign to them a custom entry form. 

[[images/fileUploadTriples.png]]

The blue nodes denote the instances, the reds the classes and the green the literals. The point is that theoretically we are on the profile page of the documentInstance and we want to achieve the data structure in the 
grey box. At this time I do not go into details how it is stored, later I will write a nice documentation about.

So if store the data, then we need somehow retrieve it. As it was explained here [Custom Individual Page](Custom Individual Page) , dataGetters has to be defined to the _bibo:Document_ class to be able display the stored information. Of course the SPARQL query is completely corresponds to the above depicted data model. We should not that in this case there is no differentiation between document and image. This dataGetter relates to all document instance. 

```
@prefix display: <http://vitro.mannlib.cornell.edu/ontologies/display/1.1#> .
@prefix bibo:    <http://purl.org/ontology/bibo/> .


bibo:Document display:hasDataGetter display:documentsDataGetter.
display:documentsDataGetter a <java:edu.cornell.mannlib.vitro.webapp.utils.dataGetter.SparqlQueryDataGetter>;                       
    display:saveToVar "dg" ;
    display:query """
    PREFIX display: <http://vitro.mannlib.cornell.edu/ontologies/display/1.1#> 
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX vitro-public: <http://vitro.mannlib.cornell.edu/ns/vitro/public#> 
    SELECT (str(?downloadLoc) AS ?downloadLocation) ?mimeType ?filename
    WHERE { 
        
        ?individualURI <http://vivo.mydomain.edu/individual/hasFile>  ?fileIndividual .
        ?fileIndividual vitro-public:filename ?filename .
        ?fileIndividual vitro-public:mimeType ?mimeType .
        ?fileIndividual vitro-public:downloadLocation ?byteStreamIndividual .
        ?byteStreamIndividual vitro-public:directDownloadUrl ?downloadLoc . 
     }        
     
     """ .

```

Let us see how our instances are display if file is uploaded to them. 

Image : 

[[images/imageUploaded.png]]


The document is just link for downloading : 

[[images/download.png]]