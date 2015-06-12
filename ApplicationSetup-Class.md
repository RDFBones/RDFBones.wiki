This class defines the path to the config file :

```java
private static final String APPLICATION_SETUP_PATH = "config/applicationSetup.n3";
```
Here is the file [[applicationSetup.n3|ApplicationSetup-N3]]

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

