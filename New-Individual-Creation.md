If we click on the add new individual, then the _EditRequestDispatchController_ is responsible for preparing the _EditConfigurationVTwo_ instance for the data operations.

In case of a new Individual we send the parameter _typeOfNew_ and _editForm_ parameters. The _typeOfNew: defines, what kind of class do we want to add to the system. The _editForm_ define the class, which needs to prepare the data.

In the EditConfigurationVTwo instances the we have an important list of string called _n3Required_. This list contains the triples, that needs to loaded into the system.

```
?newInd rdf:type getTypeOfNew(vreq) 
```

The N3 Optional 

```
?newInd rdfs:label ?label
```

There is a Map<String,String> newResources.


My approach is to allowing defining everything through datagetters. So we need a completely new EditConfigurationGenerator, which prepares Java for receiving the data from the form.



