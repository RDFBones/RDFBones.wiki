[[Back to the models|N3-files-into-models]]

The most important is the following query string :

```java
private static final String dataGetterQuery =
        "PREFIX display: <http://vitro.mannlib.cornell.edu/ontologies/display/1.1#> \n" +
        "SELECT ?query ?saveToVar ?queryModel WHERE { \n" +
        "  ?dataGetterURI display:query ?query . \n" +
        "  OPTIONAL{ ?dataGetterURI display:saveToVar ?saveToVar } \n " +
        "  OPTIONAL{ ?dataGetterURI display:queryModel ?queryModel } \n" +
        "}";      

```
If we check the n3 files from the previous page, the three query was the savetoVar, queryModel, query.


This is the list of all values with ```saveToVar``` predicates.

homePageDataGetters.n3  - ```display:academicDeptsDataGetter display:saveToVar "academicDeptDG" ```
vivoConceptDataGetters.n3 - ```display:getDepartmentDataGetter display:saveToVar "departmentsResults"```
vivoConceptDataGetters.n3 - ```display:getVocabServiceDataGetter display:saveToVar "vocabularyService"```
