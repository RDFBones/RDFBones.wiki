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

The the local configModel ```java 
this.configModel ``` is created.