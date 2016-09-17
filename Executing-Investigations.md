According to the document about [investigations](https://github.com/RDFBones/RDFBones-O/wiki/Investigations), their execution consists of the following four main elements:

![rdfbones-o_investigations_generalstructure](https://cloud.githubusercontent.com/assets/7580884/18609173/c3a360fa-7cfb-11e6-9ed4-10ccf275d9ba.png)

**Figure:** Subprocesses of investigations

By the creation of new investigation the classes with green outline were instantiated, and the blue instances were selected from the ontology extension.

![screen shot 2016-09-17 at 20 45 35](https://cloud.githubusercontent.com/assets/7580884/18610254/b7bc7e86-7d17-11e6-925b-7315658bae9a.png)

**Figure:** - Visualisation of the created dataset after the study design creation

After the creation of the necessary instances, the following page should appear to let the researcher to execute the investigation. 

![screen shot 2016-09-17 at 17 41 13](https://cloud.githubusercontent.com/assets/7580884/18609249/f611e406-7cfd-11e6-9cb7-61b7f338e9c5.png)

**Figure:** - Outline of the page for page of the investigation process

The last two elements are depicted with grey in order to illustrate that these options are not enabled until the study design execution were performed. The following image shows a simplified illustration of the workflow within the study design execution:  

![screen shot 2016-09-17 at 17 49 23](https://cloud.githubusercontent.com/assets/7580884/18609301/17ef8dde-7cff-11e6-9e86-fad68eb21c14.png)

**Figure:** - Steps of executing a study design

Therefore the next step on the study design execution page is to selection of the subprocesses.


![screen shot 2016-09-17 at 20 48 07](https://cloud.githubusercontent.com/assets/7580884/18610274/0dc75ef4-7d18-11e6-9059-33a8322a9e41.png)


**Figure:** - Outline of the page for specimen collection process, called from the study design execution page

Again the last menu elements are disabled, since their operations require output of the previous step. The user then selects the specimen collection process, which page has to show the bone segments of those skeletal inventories that fulfil the material requirement of the specimen collection process.

![rdfbones-o_specimencollection](https://cloud.githubusercontent.com/assets/7580884/18609592/c8f3fa2e-7d05-11e6-96bb-823f6508591a.png)

**Figure:**  Ontology snippet for the specimen collection process and material requirements

To determine the skeletal inventories, from which the bone segments can be selected as specimen, the software has to perform the following query: 

![screen shot 2016-09-17 at 20 53 35](https://cloud.githubusercontent.com/assets/7580884/18610300/d2b6bab6-7d18-11e6-8a63-6542b3c7c2c2.png)

**Figure:** - SPARQL Query for the admissible skeletal inventories.

Then the page for the selection offers the following list: 

![screen shot 2016-09-17 at 20 39 38](https://cloud.githubusercontent.com/assets/7580884/18610232/e46b0fd4-7d16-11e6-9f66-656df0544e81.png)

**Figure:** - Specimen selection entry form 



---
[![](images/leftArrow.png)](Investigation Specification)
