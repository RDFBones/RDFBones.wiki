This document is written based on the following two documents 

1.  [Investigation Workflow](https://github.com/RDFBones/RDFBones/wiki/Investigations-Workflow) 
2. [Implementing Investigations](https://github.com/RDFBones/RDFBones-O/wiki/Implementing-investigation-types#relate-the-execution-class-to-the-investigation-type-class)

According to the first document, by the creation of new investigations the following triples has to be created.


![screen shot 2016-09-17 at 19 47 45](https://cloud.githubusercontent.com/assets/7580884/18609982/aa7949a0-7d0f-11e6-8da4-db1b56c787e8.png)


**Figure:** - Triple set to create by new study design (cf. [interpretation of the graph elements](https://github.com/RDFBones/RDFBones/wiki/RDF-Data-Input-Graphs)).

The image shows SPARQL queries for the evaluation of the variables. 

![screen shot 2016-09-17 at 19 58 42](https://cloud.githubusercontent.com/assets/7580884/18610028/2a0031a6-7d11-11e6-8968-fe665321cdef.png)

**Figure:** - Evaluation rules for the variables (cf. [[SPARQL query graphical representation |Graphical SPARQL Query Representation]]).

Furthermore we have to note that the after the evaluation of the variable ?planningType, it will act as an input by the last two evaluation. This is the reason why it is coloured with red on the second two graphs.

----
[![](images/leftArrow.png)](Investigation Specification)
