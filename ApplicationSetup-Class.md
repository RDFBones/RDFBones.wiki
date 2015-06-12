This class defines the path to the config file :

private static final String APPLICATION_SETUP_PATH = "config/applicationSetup.n3";

Since the input file is in .n3 format, firstly it is loaded into Model object.

```java
private void loadApplicationConfigFile() {
		try (InputStream in = Files.newInputStream(this.configFile)) {
			Model m = ModelFactory.createDefaultModel();
			m.read(in, null, "N3");
			this.configModel = new LockableModel(m);
		} catch (Exception e) {
			throw new RuntimeException("Failed to read '" + this.configFile
					+ "'", e);
		}
	}
```

The the local configModel ```this.configModel``` is created.

```java
private void createConfigurationBeanLoader() {
		this.loader = new ConfigurationBeanLoader(configModel);
	}
```
Then based on the configModel a ConfigurationBeanLoader is instantiated.
The next function instantiate the classes which were defined in the ```application.n3``` file.
```java
private void instantiateTheApplication() {
		try {
			Set<ApplicationImpl> apps = loader.loadAll(ApplicationImpl.class);
			if (apps.isEmpty()) {
				throw new IllegalStateException("'" + this.configFile
						+ "' does not define an instance of "
						+ ApplicationImpl.class.getName());
			} else if (apps.size() > 1) {
				throw new IllegalStateException("'" + this.configFile
						+ "' defines " + apps.size() + " instances of "
						+ ApplicationImpl.class.getName());
			} else {
				this.app = apps.iterator().next();
			}
		} catch (ConfigurationBeanLoaderException e) {
			throw new IllegalStateException("Failed to setup the application",
					e);
		}
	}
```

```
VitroRequest vreq = new VitroRequest(req);
        if (vreq.getParameter("getEntitiesByVClass") != null) {
            if( vreq.getParameter("resultKey") == null) {
                new GetEntitiesByVClass(vreq).process(resp);
            } else {
            	new GetEntitiesByVClassContinuation(vreq).process(resp);
            }
        }else if( vreq.getParameter("getN3EditOptionList") != null ){
        	throw new IllegalArgumentException("The call invoked deprecated classes " +
        			"and the parameter for this call appeared nowhere in the code base, " +
        			"so it was removed in May, 2012.");
        }else if( vreq.getParameter("getSearchIndividualsByVClass") != null ){
            new GetSearchIndividualsByVClass(vreq).process(resp);
        }else if( vreq.getParameter("getVClassesForVClassGroup") != null ){
            new GetVClassesForVClassGroup(vreq).process(resp);
        } else if( vreq.getParameter("getSearchIndividualsByVClasses") != null ){
        	log.debug("AJAX request to retrieve individuals by vclasses");
        	new	GetSearchIndividualsByVClasses(vreq).process(resp);
        } else if( vreq.getParameter("getDataForPage") != null ){
            throw new IllegalArgumentException("The call invoked deprecated classes " +
                    "and the parameter for this call appeared nowhere in the code base, " +
                    "so it was removed in Aug 5th 2013.");                        
        }else if( vreq.getParameter("getRenderedSearchIndividualsByVClass") != null ){
            new GetRenderedSearchIndividualsByVClass(vreq).process(resp);
        }else if( vreq.getParameter("getRandomSearchIndividualsByVClass") != null ){
            new GetRandomSearchIndividualsByVClass(vreq).process(resp);
        } else if( vreq.getParameter("getAllVClasses") != null ){
            new GetAllVClasses(vreq).process(resp);
        }
```