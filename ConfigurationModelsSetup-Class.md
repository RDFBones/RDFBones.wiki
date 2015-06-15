[[Back to Program Startup|Program-Startup]]

I start with a URI definition
```java
public static final String DISPLAY = "http://vitro.mannlib.cornell.edu/default/vitro-kb-displayMetadata";
```
By the way this String is defined [[ModelNames|ModelNames-Class]] class.

This function loads the models from some configuration .n3 files
```java
public void contextInitialized(ServletContextEvent sce) {
		ServletContext ctx = sce.getServletContext();
		StartupStatus ss = StartupStatus.getBean(ctx);

		try {
			setupModel(ctx, DISPLAY, "display");
			setupModel(ctx, DISPLAY_TBOX, "displayTbox");
			setupModel(ctx, DISPLAY_DISPLAY, "displayDisplay");
			setupModel(ctx, USER_ACCOUNTS, "auth");
			ss.info(this,  
					"Set up the display models and the user accounts model.");
		} catch (Exception e) {
			ss.fatal(this, e.getMessage(), e.getCause());
		}
	}

```
* rdf/displayDisplay/everyTime/[[displayDisplay.n3|display-Display-N3]]
* rdf/displayTbox/everyTime/[[displayTBOX.n3|display-TBOX-N3]]
* rdf/auth/everyTime/[[permission_config.n3|permission-config-N3]]



Let see what the ```setupModel(..)``` method does

```java
private void setupModel(ServletContext ctx, String modelUri,
			String modelPath) {
		try {
			OntModel ontModel = ModelAccess.on(ctx).getOntModel(modelUri);
			loadFirstTimeFiles(ctx, modelPath, ontModel);
			loadEveryTimeFiles(ctx, modelPath, ontModel);
		} catch (Exception e) {
			throw new RuntimeException("Failed to create the '" + modelPath
					+ "' model (" + modelUri + ").", e);
		}
	}
```
The ```modelUri``` will be uri mention at the beginning.
Based on the ```ServletContentext``` instance and the above mentioned ```modelUri```  we get the ```OntModel``` instance. Afterwards this instance is added to the loadFirstTimeFiles which loads the RDF files into Model.

```java

public static void loadEveryTimeFiles(String modelPath, OntModel model) {
		OntModel everytimeModel = ModelFactory
				.createOntologyModel(OntModelSpec.OWL_MEM);
		String home = locateHomeDirectory();
		Set<Path> paths = getPaths(home, RDF, modelPath, EVERY_TIME);
		for (Path p : paths) {
			log.info("Loading " + relativePath(p, home));
			readOntologyFileIntoModel(p, everytimeModel);
		}
		model.addSubModel(everytimeModel);
	}
```
It is a bit tricky. To the ```model```, which is got from the ```modelUri``` through the ```ModelAccess``` class, the ```everytimeModel``` is only added as SubModel.

The ```OntModelSpec.OWL_MEM``` variable is defined in Jena.
An important file is the [[menu.n3|Menu-N3]]. This defines the menu elements on the page, and the corresponding data getter classes. 

```java
private static void readOntologyFileIntoModel(Path p, Model model) {
		String format = getRdfFormat(p);
		log.debug("Loading " + p);
		try (InputStream stream = new FileInputStream(p.toFile())) {
			model.read(stream, null, format);
			log.debug("...successful");
		} catch (Exception e) {
			log.warn("Could not load file '" + p + "' as " + format
					+ ". Check that it contains valid data.", e);
		}
	}
```

The probably interesting files that are loaded to the models :
display/everytime/
* [[homePageDataGetters.n3| homePageDatagetters-n3]]
* [[localSelectionGUI.n3| localSelectionGUI-n3]]
* [[vivoConceptDataGetters.n3| vivoConceptDataGetters-n3]]
* [[vivoOrganizationDataGetters.n3| vivoOrganisationDataGetter-n3]]

Let see what happens in this n3 file. 
In the homePageDataGetter.n3 at the beginnig for the lib-home-page.ftl a dataGetter is defined. 
```<freemarker:lib-home-page.ftl> display:hasDataGetter display:academicDeptsDataGetter .```

this ```display:academicDeptsDataGetter``` is only a name. In the next line the corresponding class is defined.

```display:academicDeptsDataGetter
    a <java:edu.cornell.mannlib.vitro.webapp.utils.dataGetter.SparqlQueryDataGetter> ```

After comes a ```display:query``` predicat

```
display:query """
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX vivo: <http://vivoweb.org/ontology/core#>

    SELECT DISTINCT ?theURI (str(?label) as ?name)
    WHERE
    {
          ?theURI a vivo:AcademicDepartment .
          ?theURI rdfs:label ?label 
    }
 ```