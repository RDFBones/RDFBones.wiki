[[Back|ConfigurationModelsSetup-Class]]

In the homePageDataGetter.n3 at the beginnig for the lib-home-page.ftl a dataGetter is defined. 

```<freemarker:lib-home-page.ftl> display:hasDataGetter display:academicDeptsDataGetter .```

this ```display:academicDeptsDataGetter``` is only a name. In the next line the corresponding class is defined.

```display:academicDeptsDataGetter a <java:edu.cornell.mannlib.vitro.webapp.utils.dataGetter.SparqlQueryDataGetter> ```

Let see what is in the [[SparqlQueryDataGetter.class|SparqlQueryDataGetter]]

After comes a ```display:query``` predicate

```
display:query """
    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX vivo: <http://vivoweb.org/ontology/core#>

    SELECT DISTINCT ?theURI (str(?label) as ?name)
    WHERE
    {
          ?theURI a vivo:AcademicDepartment .
          ?theURI rdfs:label ?label 
    }
 ```