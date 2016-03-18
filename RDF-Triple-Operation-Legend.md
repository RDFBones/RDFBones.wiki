In this document I propose a graphical scheme to define SPARQL queries and new triple sturctures that has to be created.
The goal of the graphical representation of the RDF triple operations is to improve the readability and able to express such information, that through text would be more tedious.

### Graphical representation of SPARQL Queries ###

Since the SPARQL query consists of triples, it is possible represent it by means of a graph. The following list enumerates the possible nodes in a query: 


[[images/graphics/sparql.png]]


For example the following query : 

```SPARQL

SELECT ?BoneSection
WHERE {
?BoneSection       rdfs:subClassOf           rdfbones:EntireBone .
<Skeletal Region>  rdf:type                  ?SkeletalRegion .
?BoneOrgan         obo:systemic_part_of      ?SkeletalRegion .
?BoneSection       obo:regional_part_of      ?BoneOrgan .
}

````

can be modelled with the following graph: 

[[images/graphics/sparql1.png]]


In this way it much more clear how do we get from our input to the output. 


### New triples creation ###

In this case there are a little bit less elements in the model, because we do not have outputs, every triple goes into the database. A node can be a instance or predicate, and it has either a constant, or dependent from input or a new value.

In the case of new triples I propose a more compact representation, so that we do not display the instance with the class connected with the _rdf:type_ predicate, but we display only the class instead. By large amount of triples to be created it will be really useful for the readability.

[[images/graphics/abbreviation.png]]

So the elements of the graph are the following:  

[[images/graphics/triples.png]]




