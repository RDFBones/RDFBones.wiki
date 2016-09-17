This document is written based on the following two documents 

1.  [Investigation Workflow](https://github.com/RDFBones/RDFBones/wiki/Investigations-Workflow) 
2. [Implementing Investigations](https://github.com/RDFBones/RDFBones-O/wiki/Implementing-investigation-types#relate-the-execution-class-to-the-investigation-type-class)

According to the first document, by the creation of new investigations the following triples has to be created.

![screen shot 2016-09-17 at 17 00 06](https://cloud.githubusercontent.com/assets/7580884/18609032/3da43d42-7cf8-11e6-91c9-875f99af305f.png)

where,

![screen shot 2016-09-17 at 14 26 46](https://cloud.githubusercontent.com/assets/7580884/18608184/ca291b72-7ce2-11e6-8e7e-17031e342555.png)


The expression _to evalute_ in this case means, that their value is dependent from an input parameter coming with the form submission. This dependency has to expressed with a SPARQL query. The following image shows the queries in a graph form
for the four classes.

![screen shot 2016-09-17 at 14 27 18](https://cloud.githubusercontent.com/assets/7580884/18608187/e1383960-7ce2-11e6-8f87-43dc35be74ee.png)


where the red arrow here reflects not simply a triple established by two classes with a predicate, but a restriction between them on the predicate. So for example the query for the variable ?studyDesignExecutionType expressed with SPARQL, look as follows.

````
SELECT ?studyDesignExecutionType
WHERE {
   ?studyDesignExecutionType   rdfs:subClassOf    obo:OBI_0000471 .
   ?studyDesignExecutionType   rdfs:subClassOf    ?restriction  .
   ?restriction                owl:onProperty     obo:BFO_0000050 .
   ?restriction                owl:allValueFrom   ?studyDesignType .
}
```

Furthermore we have to note that the after the evaluation of the variable ?planningType, it will act as an input by the last two evaluation. This is the reason why it is coloured with red.

----
[![](images/leftArrow.png)](Investigation Specification)
