## Data model ##

For the initial implementation of a research workflow, we use a standardized and simplified approach. Herby, all investigations (or more precise the study design execution) follows the pattern outlined in the figure ([Fig 1](Figure 1)) below:


![screen shot 2017-02-18 at 14 49 18](https://cloud.githubusercontent.com/assets/7580884/23093651/843b88ea-f5e9-11e6-85a1-ca03d620b6eb.png)

**Figure 1** - Scheme of ontology for study design execution. The dotted red arrows denote restrictions. 

The following image illustrates the scheme of the dataset in a bit more detail addressing the cardinalities as well.

![screen shot 2017-02-18 at 11 30 06](https://cloud.githubusercontent.com/assets/7580884/23092530/a91c90c6-f5cd-11e6-8fd5-19e165c07e1f.png)

**Figure 2** - Data model

The predicate labels are omitted for the sake of simplicity, but from **Figure 1** and the variable names it is clear which arrow stands for which property. The single arrow means that this triple appears only ones in the resulting dataset, and the double line arrow in turn means, that it can appear multiple times. So since the predicate between the _?subjectUri_ (which will be investigation instance) and _?studyDesignExecution_ is a single arrow, only one study design execution instance will be created by the form. To the study design execution in turn can be multiple assays defined, while to one assay multiple measurement datums and bone segments, and only one specimen collection process and specimen can belong.

**This is the pattern that the investigation has to follow, so that the data input works with the current implementation**.

The triple surrounded with grey rectangle is the main triple (or graph). The variable _?subjectUri_ will be the URI of the investigation, from whose profile page entry form has been called. The _?studyDesignExecution_ will be a new instance, and
its type can be retrieved from the extension. Thus the main graph do not appear on the interface at all.

The following image aims to capture the content of **Figure 1** and **Figure 2**, and adding additional information regarding the data entry form.

![screen shot 2017-02-18 at 20 48 10](https://cloud.githubusercontent.com/assets/7580884/23096380/a7678e0e-f61b-11e6-8f1c-a551e2cb79c7.png)

**Figure 3** - Complete data model

Where the grey nodes are the ones that are coming from the form.

## Form layout and functionality ##

The data input starts with the creation of an instance of the _Investigation_ class. In VIVO a faux property has been created for the property **OBO:BFO_00000051** "has part", with the name _study design execution_.

![screen shot 2017-02-18 at 14 59 35](https://cloud.githubusercontent.com/assets/7580884/23093708/e88f922c-f5ea-11e6-871e-d5efa1c49588.png)

**Figure 4** - Profile page of an investigation in VIVO

The data entry form is advanced in a sense that it allows to add multiple assays, measurement datums and bone segments at once.

![screen shot 2017-02-18 at 11 45 52](https://cloud.githubusercontent.com/assets/7580884/23092638/d26df008-f5cf-11e6-8c77-27de4d6a817f.png)

**Figure 5** - Form layout (_left_: main form - _right_: instance selector pop up window)

The data entry starts with the selection of the assay type. After click the _Add_ button, a subform appears which let the user select the bone segment and add the measurement datums. The bone segments can be selected on pop up window, while for the measurement datums there is same type of subform adder like by the assay. The difference that the subform for the measurement datum contains only one selector for the categorical label.

Important task of the form is to provide options of the selector fields based on the ontology extensions. The following four data dependencies has to be considered by the form: 

1. Assay types from the investigation URI 
2. From the selected assay the bone segments
3. From the selected assay the measurement datums
4. From the selected measurement datum the categorical labels.

The image shows the queries for the 4 dependencies:

![screen shot 2017-02-19 at 14 26 38](https://cloud.githubusercontent.com/assets/7580884/23103072/4d292a2a-f6b5-11e6-89b9-7552a71de00a.png)

**Figure 6** - Form data dependencies

where the strong black contours denote the input variable.

## Saving Data ##

During the data input process that JavaScript running on the browser generates a data object that has the same structure as the form.

![screen shot 2017-02-19 at 13 14 56](https://cloud.githubusercontent.com/assets/7580884/23102212/8436dcb6-f6a5-11e6-85a5-3aee29ae9ed4.png)

**Figure 8** - Structure of the JSON object on the form

Each object stores the data by keys (grey rectangles). The main object contains two keys, the _subjectUri_ and the _has_part_. The _subjectUri_ is a string for storing URI for example, while the __has_part__ denotes a list (blue box). This list contains the objects representing the different assays. The object for an assay contains its type (_assayType_), and further lists for the bone segments and the measurement datums. Important to note that the data generated on the form follows the same scheme as the graph structure on **Figure 4**.

The following image show the JSON object generated by form from **Figure 5**

![screen shot 2017-02-18 at 21 45 25](https://cloud.githubusercontent.com/assets/7580884/23096761/96b41002-f623-11e6-9a06-eb8b4df81563.png)

**Figure 9** - JSON object generated by the form filling

As this object arrives to the server, it starts substitute the values into graph model starting with main graph. Above the variable substitution there are mainly two tasks by the data generation. First is to get unused URIs for the new instances, and evaluate the URIs of the classes that do not appear on the interface.  

![screen shot 2017-02-19 at 19 09 01](https://cloud.githubusercontent.com/assets/7580884/23104913/07cbd500-f6d7-11e6-9d3c-019d15255c83.png)

**Figure 10** - The generated dataset

Where the rectangles with _#_ denotes the new instances, and blue ellipses in turn the classes whose URI were evaluated through SPARQL queries.

 