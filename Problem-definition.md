On the skeletal inventory page, we have two types of case. The first where we add Single Bones and One where we add Coherent Bone regions.


The profile page should look like this : 


We create two tabs and a content div : 

![screen shot 2016-05-31 at 10 59 38](https://cloud.githubusercontent.com/assets/7580884/15669102/dabfbf8c-271e-11e6-98d1-994e62a09465.png)


Specification : 

* There has to be an initial selected tab - It could be the always the first one in the lists
* The selected tab should be disabled
* After selecting the other the currently showed tab has to fade out, and the new tab has to fade in


### Tab content ###


In the content we would like to display a list of data.

Single bones

```SPARQL
          + "SELECT  DISTINCT ?boneOrgan ?label ?type ?description (COUNT(?boneSegment) AS ?boneSegmentCount)
          + " WHERE { \n"
          + "    ?completeness    obo:BFO_0000050   ?skeletalInventory .\n"
          + "    ?completeness    obo:IAO_0000136   ?boneSegment . \n"
          + "    ?boneSegment  obo:regional_part_of  ?boneOrgan. \n"
          + "    ?boneOrgan  vitro:mostSpecificType  ?type .\n"
          + "    ?type rdfs:label  ?classLabel .\n"
          + "    OPTIONAL { ?boneDivision  rdfbones:description  ?description  . } \n"
          + " FILTER NOT EXISTS { ?boneOrgan obo:systemic_part_of  ?boneDivision } .\n"
          + "} ORDER BY(?boneOrgan) ";
````

Representation in JS : 
```JS
var queryResult = {
   boneOrgan : "",
   label : "",
   type : "",
   description : "",
   boneSegmentCount : "",
}
```



Coherent Bones  

```SPARQL
          + "SELECT  DISTINCT ?boneDivision ?label ?type ?description (COUNT(?boneOrgan) AS ?boneOrganCount)
          + " WHERE { \n"
          + "    ?completeness    obo:BFO_0000050   ?skeletalInventory .\n"
          + "    ?completeness    obo:IAO_0000136   ?boneSegment . \n"
          + "    ?boneSegment  obo:regional_part_of  ?boneOrgan . \n"
          + "    ?boneOrgan obo:systemic_part_of  ?boneDivision .\n"
          + "    ?boneOrgan  vitro:mostSpecificType  ?type .\n"
          + "    ?type rdfs:label  ?classLabel .\n"
          + "    OPTIONAL { ?boneDivision  rdfbones:description  ?description . } \n"
          + "} ORDER BY(?boneOrgan) ";
```

```JS
var queryResult = {
   boneDivision : "",
   label : "",
   type : "",
   description : "",
   boneOrganCount : "",
}
```


The table definition looks the following in JavaScript : 


tables["coherentBones"] = {
   titles : [ "Type", "Label", "Description", "Number of Bone Organs"]
   fields : [  
     { key : "type",  type : "literalField" },
     { key : "label",  type : "literalField" },
     { key : "description",  type : "literalField" },
     { key : "type",  type : "literalField" },
     { type : "editButton", input : "boneDivision" , dataProcess : "deleteCoherentBones"}
     { type : "deleteButton", input : "boneDivision" , dataProcess : "deleteCoherentBones"}
      
}

### Editing Coherent Bones ###

If we click on the edit of an entry of the coherent bone table, then we have to land on the profile page of the bone, where its data, in our case the coherent bones are displayed.

The page has the following inputs : 

?skeletalInventory
?boneOrgan

```SPARQL

```SPARQL
          + "SELECT  DISTINCT ?boneSegment ?description ?label ?type ?typeLabel 
          + " WHERE { \n"
          + "    ?completeness    obo:BFO_0000050   ?skeletalInventory .\n"
          + "    ?completeness    obo:IAO_0000136   ?boneSegment . \n"
          + "    ?boneSegment  obo:regional_part_of  ?boneOrgan . \n"
          + "    ?boneSegment  vitro:mostSpecificType  ?type .\n"
          + "    ?type rdfs:label  ?typeLabel .\n"
          + "    ?boneSegment rdfs:label  ?label .\n"
          + "    OPTIONAL { ?boneSegment  rdfbones:description  ?description . } \n"
          + "    ?segment   rdfBones:images    ?images .
          + "} ORDER BY(?boneOrgan) ";
```

### Ontology Dependent Interface ###

Inputs : 

?skeletalInventoryUri
?boneSegmentUri

Querying restrictions : 


Challange :

The VIVO reasoner adds all specific classes to 

```SPARQL

select ?measurementDatum
where {
    
}






[![](images/leftArrow.png)](Skeletal Inventory Specification)