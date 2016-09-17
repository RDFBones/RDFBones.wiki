According to the document [Investigations](https://github.com/RDFBones/RDFBones-O/wiki/Investigations) the execution an investigation consists of the following four main elements :

![rdfbones-o_investigations_generalstructure](https://cloud.githubusercontent.com/assets/7580884/18609173/c3a360fa-7cfb-11e6-9ed4-10ccf275d9ba.png)

**Figure:** Elements of the investigations

From which at creation of a new study design the classes coloured with green were instantiated and the purple instances were added.

![screen shot 2016-09-17 at 17 28 00](https://cloud.githubusercontent.com/assets/7580884/18609191/3046f7ee-7cfc-11e6-8c94-e78f6ee0c42e.png)

**Figure:** - Visualisation of the created dataset after the study design creation

After the creation of the necessary instances the following page should appear, that let the research perform to execute the investigation. 

![screen shot 2016-09-17 at 17 41 13](https://cloud.githubusercontent.com/assets/7580884/18609249/f611e406-7cfd-11e6-9cb7-61b7f338e9c5.png)

**Figure:** - Outline of the page for page of the investigation

The last two elements are depicted with grey in order to illustrate that these options are not enable until the study design execution were performed. The following image shows a simplified illustration of the workflow within the study design execution :  

![screen shot 2016-09-17 at 17 49 23](https://cloud.githubusercontent.com/assets/7580884/18609301/17ef8dde-7cff-11e6-9e86-fad68eb21c14.png)

**Figure:** - Step of executing a study design

Therefore the next step on the study design execution page is to selection of the subprocesses.

![screen shot 2016-09-17 at 20 24 03](https://cloud.githubusercontent.com/assets/7580884/18610147/b20d63ae-7d14-11e6-91a1-425e605e5417.png)

**Figure:** - Outline of the page for specimen collection process, called from the study design execution page

As well the last three menu elements are disabled, since the operations require output of the previous step. The user then selects the specimen collection process, which page has to show the bone segments of those skeletal inventories that fulfil the material requirement. 

![rdfbones-o_specimencollection](https://cloud.githubusercontent.com/assets/7580884/18609592/c8f3fa2e-7d05-11e6-96bb-823f6508591a.png)

**Figure:**  Ontology snippet for the specimen collection process 

To determine the skeletal inventories, from which the bone segments can be selected as specimen, the software has to perform the following query: 

![screen shot 2016-09-17 at 18 34 04](https://cloud.githubusercontent.com/assets/7580884/18609575/7df26344-7d05-11e6-9411-b13f186dba8a.png)

**Figure:** - SPARQL Query for the admissible skeletal inventories.

Then the page for the selection offers the following list: 

![screen shot 2016-09-17 at 20 39 38](https://cloud.githubusercontent.com/assets/7580884/18610232/e46b0fd4-7d16-11e6-9f66-656df0544e81.png)

**Figure:** - Specimen selection entry form 



---
[![](images/leftArrow.png)](Investigation Specification)
