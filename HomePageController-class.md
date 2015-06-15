The most important method :

??? The displayModel is in the VitroRequest. Where did we define it.
```java
public OntModel getDisplayModel(){
    	return ModelAccess.on(this).getOntModel(DISPLAY);
    }
(public static final String DISPLAY = "http://vitro.mannlib.cornell.edu/default/vitro-kb-displayMetadata";)
```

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

The ```DataGetterUtils``` class is responsible for the instantiation of the different dataGetterClasses.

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


