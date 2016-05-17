So we know that the both the _dummyPredicate_ and the systemic_part_of predicate is required. 


To the node definition we have to add the bone division class and this will be the interface. The goal 

So I have to define what kind of queries had to be performed based on the configuration ontology :  
Simplified triples : 


?boneDivision    sw:class   obo:BoneDivision;
                sw:classSelector   true .

As we defined the class obo:BoneDivision we have to create a tree structure. The default case is that the class that is defined is the parent class of the tree, thus just need to show its subclasses.

The next step is to check predicates whose object or subject is the ?boneDivision class and select the ones that has the cardinality 1.

How would it look like in JavaScript : 

[Ontology Representation in JavaScript](Ontology Representation in JavaScript)

```JS
var getRequiredTriples = function(startNode){
   
     

}









[Back to Software Ontology](Software Ontology)