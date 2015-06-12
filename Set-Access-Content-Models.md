Important the in the previously at the [[Content Model Startup Section|ContentModelSetup-Class]] we got initially the model with the following line:
```java
 ContextModelAccess models = ModelAccess.on(ctx);
```

This ```ModelAcces``` as the name indicates repsonsible for accessing different Ontology models. I show how does it work. 

```java
public class ModelAccess {
...
public static ContextModelAccess on(ServletContext ctx) {
		Object o = ctx.getAttribute(ATTRIBUTE_NAME);
		if (o instanceof ContextModelAccess) {
			return (ContextModelAccess) o;
		} else {
			ContextModelAccess access = factory.buildContextModelAccess(ctx);
			ctx.setAttribute(ATTRIBUTE_NAME, access);
			return access;
		}
	}
...
}
```

We need to note there are different ```on(...)``` methods of the model.  For us the now 
```ContextModelAccess access = factory.buildContextModelAccess(ctx);```. The ```ContextModelAcces``` is an interface which is implemented by the ```ContextModelAccesImpl``` class.
is important. The ```factory``` object is an object of the ```ModelAccessFactory``` class.

```java 
public class ModelAccess {
//Class in class
public static class ModelAccessFactory {
		public ContextModelAccess buildContextModelAccess(ServletContext ctx) {
			return new ContextModelAccessImpl(ctx, combinedTripleSource);
		}
}
```

The ```combinedTripleSource``` object is the field of the ModelAcces, which is instantiated by the startup process's  ```edu.cornell.mannlib.vitro.webapp.application.ApplicationImpl$ComponentsSetup``` phase.

The ContextModelAccesImpl class has a lot of fields.

```java

public class ContextModelAccessImpl implements ContextModelAccess {
	private static final Log log = LogFactory
			.getLog(ContextModelAccessImpl.class);

	private static final String VITRO_DEFAULT_NAMESPACE = "Vitro.defaultNamespace";

	private final ConfigurationProperties props;

	private final CombinedTripleSource factory;

	private final Map<WhichService, RDFService> rdfServiceMap;
	private final Map<WhichService, Dataset> datasetMap;
	private final Map<WhichService, ModelMaker> modelMakerMap;
	private final OntModelCache ontModelCache;
	private final Map<ReasoningOption, OntModelSelector> omsMap;
	private final Map<ReasoningOption, WebappDaoFactory> wadfMap;

	/**
	 * Pull all of the items into maps, instead of fetching them from the
	 * factory on demand. We don't know that the factory wouldn't create fresh
	 * ones.
	 * 
	 * The exception is the OntModels, for two reasons: first, because the
	 * OntModelCache assures us that it won't create fresh copies, and second
	 * because we may not know the names of all of the models that will be
	 * requested.
	 */
	public ContextModelAccessImpl(ServletContext ctx,
			CombinedTripleSource factory) {
		this.props = ConfigurationProperties.getBean(ctx);
		this.factory = factory;

		this.ontModelCache = factory.getOntModelCache();
		this.rdfServiceMap = populateRdfServiceMap();
		this.datasetMap = populateDatasetMap();
		this.modelMakerMap = populateModelMakerMap();
		this.omsMap = populateOmsMap();
		this.wadfMap = populateWadfMap();
	}
```







