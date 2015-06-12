This class defines the path to the config file :

private static final String APPLICATION_SETUP_PATH = "config/applicationSetup.n3";

This string is used to read in the classes.

````private void loadApplicationConfigFile() {````
		````try (InputStream in = Files.newInputStream(this.configFile)) {````
			````Model m = ModelFactory.createDefaultModel();````
			````m.read(in, null, "N3");````
			````this.configModel = new LockableModel(m);````
		````} catch (Exception e) {````
			````throw new RuntimeException("Failed to read '" + this.configFile````
					````+ "'", e);````
		````}````
	````}````
