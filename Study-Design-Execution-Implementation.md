The aim of the document is to explain roughly how the data input works based on ontology extension. The document incorporates information about the scheme of the extensions that works properly with the interface. 

![screen shot 2017-02-18 at 10 51 31](https://cloud.githubusercontent.com/assets/7580884/23092319/3b889816-f5c8-11e6-98c7-f4e6aee28b1a.png)

Where the ellipses denote the classes of the ontology and it dotted arrows are restrictions.
The dataset looks as follows:

![screen shot 2017-02-18 at 11 29 47](https://cloud.githubusercontent.com/assets/7580884/23092578/3b569dc4-f5ce-11e6-8ce3-481f5dd00e9d.png)


The previous image display actually a SPARQL query. 
But the following image illustrates the actual data structure. 

![screen shot 2017-02-18 at 11 30 06](https://cloud.githubusercontent.com/assets/7580884/23092530/a91c90c6-f5cd-11e6-8fd5-19e165c07e1f.png)

The new element in the last picture is the double line arrow. This means that the triple appears in the resulting multiple time. 
 * The main triple (or graph) is the one with the node ?subjectUri
 * Only one study design execution instance will be created
 * But to the ?studyDesignExecution belong multiple ?assay instance
 * To each assay belongs exactly one ?specimen and ?specimen collection process
 * And the further is straightforward with the bone segment.


![screen shot 2017-02-18 at 11 45 52](https://cloud.githubusercontent.com/assets/7580884/23092638/d26df008-f5cf-11e6-8c77-27de4d6a817f.png)



![screen shot 2017-02-18 at 11 48 04](https://cloud.githubusercontent.com/assets/7580884/23092653/235092b4-f5d0-11e6-8a61-ab38698c7f98.png)


