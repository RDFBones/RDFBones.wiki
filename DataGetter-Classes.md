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

Let see what the class itself does. 

```java

protected void configure(VitroRequest vreq, Model displayModel, String dataGetterURI) {
    	if( vreq == null ) 
    		throw new IllegalArgumentException("VitroRequest  may not be null.");
        if( displayModel == null ) 
            throw new IllegalArgumentException("Display Model may not be null.");
        if( dataGetterURI == null )
            throw new IllegalArgumentException("PageUri may not be null.");
                
        this.vreq = vreq;
        this.context = vreq.getSession().getServletContext();
        this.dataGetterURI = dataGetterURI;        
        this.classGroupUri = 	DataGetterUtils.getClassGroupForDataGetter(displayModel, dataGetterURI);
    }
```
Where the getClassGroupForDataGetter executes the following query :
```java
 private static final String classGroupForDataGetterQuery =
        PREFIX display: <http://vitro.mannlib.cornell.edu/ontologies/display/1.1#> 
        SELECT ?classGroupUri WHERE { 
          ?dataGetterURI display:forClassGroup ?classGroupUri .
        } 
```


Its most important method is the getData:

```java
@Override
    public Map<String, Object> getData(Map<String, Object> pageData) { 
    	  HashMap<String, Object> data = new HashMap<String,Object>();
          data.put("classGroupUri", this.classGroupUri);

          VClassGroupsForRequest vcgc = VClassGroupCache.getVClassGroups(vreq);
          List<VClassGroup> vcgList = vcgc.getGroups();
          VClassGroup group = null;
          for( VClassGroup vcg : vcgList){
              if( vcg.getURI() != null && vcg.getURI().equals(classGroupUri)){
                  group = vcg;
                  break;
              }
          }
          if( classGroupUri != null && !classGroupUri.isEmpty() && group == null ){ 
              /*This could be for two reasons: one is that the classgroup doesn't exist
               * The other is that there are no individuals in any of the classgroup's classes */
              group = vreq.getWebappDaoFactory().getVClassGroupDao().getGroupByURI(classGroupUri);
              if( group != null ){
                  List<VClassGroup> vcgFullList = vreq.getWebappDaoFactory().getVClassGroupDao()
                      .getPublicGroupsWithVClasses(false, true, false);
                  for( VClassGroup vcg : vcgFullList ){
                      if( classGroupUri.equals(vcg.getURI()) ){
                          group = vcg;
                          break;
                      }                                
                  }
                  
                  setAllClassCountsToZero(group);

                  log.debug("Retrieved class group " + group.getURI()
                        + " and returning to template");
                  if (log.isDebugEnabled()) {
                      List<VClass> groupClasses = group.getVitroClassList();
                      for (VClass v : groupClasses) {
                        log.debug("Class " + v.getName() + " - " + v.getURI()
                                + " has " + v.getEntityCount() + " entities");
                      }
                  }               
              }else{
                  throw new RuntimeException("classgroup " + classGroupUri + " does not exist in the system");
              }              
          }          
         
          data.put("vClassGroup", group);  //may put null
          
          //This page level data getters tries to set its own template,
          // not all of the data getters need to do this.
          data.put("bodyTemplate", "page-classgroup.ftl");
          
          //Also add data service url
          //Hardcoding for now, need a more dynamic way of doing this
          data.put("dataServiceUrlIndividualsByVClass", this.getDataServiceUrl());
          return data;
    }
```

