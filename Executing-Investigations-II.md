This page is the continuation of the page [[Execution Investigations I | Executing Investigations]]. It were finished by the point, where the interface for selecting the bone segments as output for specimen collection processes were dicussed. This page continuos with data operations regarding the selection.

### Specimen selection process 

> The criteria for the inclusion or exclusion of material in a specimen collection process are defined as specimen collection objectives (class obo:OBI_0001896) which are part of the study design.

Since it was not discussed in detail how these specimen collection objectives are defined, and how do they have to be considered by the researcher, I assume that the user just selects some of the bone segments.

![screen shot 2016-09-17 at 21 27 53](https://cloud.githubusercontent.com/assets/7580884/18610474/9c9666f2-7d1d-11e6-9f6b-737ee32025c6.png)

**Figure:** - Selecting Bone Segments as Specimen

> All elements that are output of a specimen collection process are defined as specimen (obo:OBI_0100051). There are several reasons why the output should not be defined by the same instances as the input to the process

> 1. The specimen collection process might involve modifications of the material, to the effect that objects given out by the process are no longer identical to objects entering it (e.g. application of chemicals).

> 2. The specimen collection process might produce a series of specimen from the same material entity, to the effect that the overall number of objects increases (e.g. preparation of a series of thin sections from the same skeletal element).

Due to these issues I suppose that it is necessary to create the following copies from the instances. 

![screen shot 2016-09-17 at 21 34 21](https://cloud.githubusercontent.com/assets/7580884/18610509/883d0a02-7d1e-11e6-8464-a0c2552d6ca2.png)


**Figure:** - Copy instances as specimen (cf. [[RDF Data Input Graphs | RDF Data Input Graphs]])

Since it is desired to perform some modifications on the specimen on some other page, then data of the bone segment has to available through the Specimen instance as well. Moreover the necessity of triple with the _copyOf_ predicate the connects the new specimen to the original bone segment can be discussed.


---
[![](images/leftArrow.png)](Investigation Specification)
