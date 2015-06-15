[[Back|HomePageController-class]]

Let start with the ```ClassGroupPageData``` class. This defined in the ```menu.n3``` file.

```
display:peopleDataGetter
      a <java:edu.cornell.mannlib.vitro.webapp.utils.dataGetter.ClassGroupPageData>;
      display:forClassGroup
              vivoweb:vitroClassGrouppeople .

display:researchDataGetter
      a <java:edu.cornell.mannlib.vitro.webapp.utils.dataGetter.ClassGroupPageData>;
      display:forClassGroup
              vivoweb:vitroClassGrouppublications .

display:organizationsDataGetter
      a <java:edu.cornell.mannlib.vitro.webapp.utils.dataGetter.ClassGroupPageData>;
      display:forClassGroup
              vivoweb:vitroClassGrouporganizations .
                            
display:eventsDataGetter
      a <java:edu.cornell.mannlib.vitro.webapp.utils.dataGetter.ClassGroupPageData>;
      display:forClassGroup
              vivoweb:vitroClassGroupevents .
  
display:collectionDataGetter
      a <java:edu.cornell.mannlib.vitro.webapp.utils.dataGetter.ClassGroupPageData> .  
              
display:homeDataGetter
      a <java:edu.cornell.mannlib.vitro.webapp.utils.dataGetter.BrowseDataGetter> .

```

If we remember in the previous page the predicate in the SPARQL query ask for the predicate : ```display:hasDataGetter``` which is connected with the above listed subjects.