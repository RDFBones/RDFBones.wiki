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
Which return the classes from the VIVO ontology if they are exist in the displaymodel. This is the way how do we define in the n3 files different behaviour for the ClassGroupPageData class.


Its most important method is the getData, which is dependent on the ```classGroupUri``` field.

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
...  
```
The VClasses are cached at the startup, practically we just select one from it based on the ```classGroupUri``` from the ```DataGetterUtils```.

```java
...
         /* There is a part of the code which is not so important */          
  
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

And the bodyTemplate is set ```page-classgroup.ftl```.
