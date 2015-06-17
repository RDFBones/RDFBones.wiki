[[Back to Program Startup|Program-Startup]]

The most important method :


```java
protected ResponseValues processRequest(VitroRequest vreq) throws InstantiationException, IllegalAccessException, ClassNotFoundException, NoSuchMethodException, InvocationTargetException { 
        
        Map<String, Object> body = new HashMap<String, Object>();    
        
        List<DataGetter> dgList = DataGetterUtils.getDataGettersForPage(vreq, vreq.getDisplayModel(), DisplayVocabulary.HOME_PAGE_URI);

        for( DataGetter dg : dgList){            
            Map<String,Object> moreData = dg.getData(body);            
            if( moreData != null ){
                body.putAll(moreData);
            }
        }    
      
        body.put("dataServiceUrlVClassesForVClassGroup", UrlBuilder.getUrl("/dataservice? getVClassesForVClassGroup=1&classgroupUri="));
	    body.put("geoFocusMapsEnabled", getGeoFocusMapsFlag(vreq));
        
        return new TemplateResponseValues(BODY_TEMPLATE, body);
    }
```

Small reminder :
```java
public OntModel getDisplayModel(){
    	return ModelAccess.on(this).getOntModel(DISPLAY);
    }
``` 
Which model was already set in [[ConfigurationModelsSetup-Class|ConfigurationModelsSetup-Class]]

The ```DataGetterUtils``` class is responsible for the instantiation of the different dataGetterClasses, which are defined in the .n3 files.

```java
public final static String DATA_GETTERS_FOR_PAGE = "data_getters_for_page";
public static List<DataGetter> getDataGettersForPage(VitroRequest vreq, Model displayModel, String pageURI) 
			throws InstantiationException, IllegalAccessException, ClassNotFoundException, IllegalArgumentException, SecurityException, InvocationTargetException {

	    if( vreq.getAttribute(DATA_GETTERS_FOR_PAGE) != null){
	        return (List<DataGetter>) vreq.getAttribute(DATA_GETTERS_FOR_PAGE);
	    }else{
    		List<String> dgUris = getDataGetterURIsForAssociatedURI(displayModel, pageURI);
    		List<DataGetter> dgList = dataGettersForURIs(vreq, displayModel, dgUris);
    		log.debug("getDataGettersForPage: " + dgList);
    		vreq.setAttribute( DATA_GETTERS_FOR_PAGE , dgList );
    		return dgList;
	    }
	}
```
The VitroRequest has a parameter ```"data_getters_for_page"``` which is read or set by this function. Of course it set only once by the application startup.

The first the ```List<String> dgUri are set from the following query and the displaymodel :
```java
String query = prefixes + 
             "SELECT ?dataGetter WHERE { ?associatedURI display:hasDataGetter ?dataGetter }";
```
And based on the URI-s the DataGetter classes are instantiated.


Let us see the the dataGetter classes and the variables defined by them.

[[DataGetter Classes|DataGetter-Classes]]