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
Based on the ```ServletContentext``` instance and the above mentioned ```modelUri```  we get the ```OntModel``` instance. Afterwards this instance is added to the loadFirstTimeFiles which loads the RDF files into Model.

An important file is the [[menu.n3|Menu-N3]]. This defines the menu elements on the page, and the corresponding data getter classes. 