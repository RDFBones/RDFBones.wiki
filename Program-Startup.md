[[Back to the Web Aplication|Web-application]]

When the VIVO software is at the first time called a list of Classes are instantiated. The process are substantial for the further operation.
Just a small cut from the [[startup-listeners.txt|Startup-Listeners.txt]] file :

edu.cornell.mannlib.vitro.webapp.servlet.setup.JvmSmokeTests
edu.cornell.mannlib.vitro.webapp.application.ApplicationSetup
edu.cornell.mannlib.vitro.webapp.config.ConfigurationPropertiesSetup
edu.cornell.mannlib.vitro.webapp.config.ConfigurationPropertiesSmokeTests
edu.cornell.mannlib.vitro.webapp.utils.developer.DeveloperSettings$Setup

The effect of some classes are explained here. 
* [[ApplicationSetup|ApplicationSetup-Class]]
* [[ConfigurationModelsSetup|ConfigurationModelsSetup-Class]]
* [[ContentModelSetup|ContentModelSetup-Class]]
* [[Setting and accessing the Content Models|Set-Access-Content-Models]]


If the application is opened in the browser, the ```HomePageController.java``` class is called.
[[HomePageController.class|HomePageController-class]]

[Description of the FTL files](FTL-files)

[Class Hierarchy](Class-Hierarchy)