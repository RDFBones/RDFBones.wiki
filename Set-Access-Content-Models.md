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
```ContextModelAccess access = factory.buildContextModelAccess(ctx);```
is important. Based on the ServletContext object it gets the ContextModelAcces object.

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

The ContextModelAccesImpl 





