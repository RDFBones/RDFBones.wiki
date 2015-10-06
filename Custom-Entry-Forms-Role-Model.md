Each predicate click on any VIVO profile page is processed by the _EditRequestDispatchController_  class. 

The most important inputs of this Java class are the following
* _subjectUri_ : this is the URI if the individual, from whose page the predicate is clicked.
* _predicateUri : the uri of the predicate
* _domainUri_ : the domain of the predicate
*_rangeUri_ : the range of the predicate


The example is that we are on the profile page of a 

```
?project <http://purl.obolibrary.org/obo/BFO_0000055>  ?projectRole .
?projectRole  a <http://vivoweb.org/ontology/core#ResearcherRole> .
?projectRole <http://purl.obolibrary.org/obo/BFO_0000054> ?project . 
?projectRole <http://www.w3.org/2000/01/rdf-schema#label> ?roleLabel . 
```

We should not the _obo:BFO_0000055_ and obo:BFO_0000054 are inverse properties. So we create two triples.




