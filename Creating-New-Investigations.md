This document is written based on the following two documents 

1.  [Investigation Workflow](https://github.com/RDFBones/RDFBones/wiki/Investigations-Workflow) 
2. [Implementing Investigations](https://github.com/RDFBones/RDFBones-O/wiki/Implementing-investigation-types#relate-the-execution-class-to-the-investigation-type-class)

According to the first document, by the creation of new investigations the following triples has to be created.

![screen shot 2016-09-17 at 14 11 35](https://cloud.githubusercontent.com/assets/7580884/18608120/b53a16a0-7ce0-11e6-8e82-01a54a667409.png)

where,

![screen shot 2016-09-17 at 14 12 41](https://cloud.githubusercontent.com/assets/7580884/18608127/e7f06d2e-7ce0-11e6-9326-7b174ba945ba.png)


The expression _to evalute_ in this case means, that their value is dependent from an input parameter coming with the form submission. This dependency has to expressed with a SPARQL query. The following image shows the queries in a graph form
for the four classes.

![screen shot 2016-09-17 at 14 14 53](https://cloud.githubusercontent.com/assets/7580884/18608138/260bb442-7ce1-11e6-9b4f-e689f1982736.png)

where the red arrow here reflects not simply the triple established by two classes with a predicate, but a restriction between them on the predicate. So query for the variable ?studyDesignType, look as follows expressed with SPARQL 

````
SELECT ?studyDesignExecutionType
WHERE {
   ?studyDesignExecutionType   rdfs:subClassOf    obo:OBI_0000471 .
   ?studyDesignExecutionType   rdfs:subClassOf    ?restriction  .
   ?restriction                owl:onProperty     obo:BFO_0000050 .
   ?restriction                owl:allValueFrom   ?studyDesignType .
}
```












![screen shot 2016-09-17 at 14 01 52](https://cloud.githubusercontent.com/assets/7580884/18608091/b7ac9f3a-7cdf-11e6-9aa5-45f70cf9abb9.png)








----
[![](images/leftArrow.png)](Investigation Specification)
