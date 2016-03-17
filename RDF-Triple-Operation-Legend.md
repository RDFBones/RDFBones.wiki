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




[[images/graphics/triples.png]]




