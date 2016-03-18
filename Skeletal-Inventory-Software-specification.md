### Feedback to current the specification ###

Generally I understand what is meant, but the it took long time to understand how the software should really realise it. In the following I go step by step and explain my interpretation, and suggest method how the graph could be improved.

Let us start with the following part of the chart: 

[[images/skeletalInventory/original1.png | width=600px ]]]


The first problem is in the black box. Right now I can understand what you meant, but we should denote that there is a list, whose elements are coming from the result of the query written in the box.  It is from the software point of view important because this query has to be performed during the page load.

The next that this black box, according to the Flow Chart Legend, means that the user creates a new triple, and the other triples are created by the software. This is not way how a web application works, because the user can just interacts with the software and this interaction may trigger an HTTP request, that ask the server to store the triples. So the model that a subset of the triples is created by user, and a subset is not really appropriate.

In the following list I enumerate the most important issues we have to consider in a web application:  

1. **What kind of elements do we have on the page**
1. **How the page is assembled by the server**
1. **What kind of request do these elements generate**
1. **How the generated requests are processes by the server**
 

Using these four steps I translated the first part of your chart to a more clear version. Moreover I replaced the textual representation of the queries and triples to the graphical ones. They are self explanatory, but what the colors stand for you can read [here](RDF Triple Operation Legend).

[[images/skeletalInventory/new1.png]]

To generate the HTTP requests, it is necessary to think about the needed variables during the page design. It is sufficient for you to understand that we can load the URIS to the client at the page load, and we can program the webpage so that it send the appropriate ones.


Let us see the next part of the graph : 

[[images/skeletalInventory/original_1.png]]


From this graph 

At the beginning the rhombus the denotes the user decision is completely okay. But I think the approach is overcomplicated. You do not need two steps in this problem. The

```SPARQL
SELECT ?BoneSection
WHERE {
?BoneSection       rdfs:subClassOf           rdfbones:EntireBone .
<Skeletal Region>  rdf:type                  ?SkeletalRegion .
?BoneOrgan         obo:systemic_part_of      ?SkeletalRegion .
?BoneSection       obo:regional_part_of      ?BoneOrgan .
}
````

query uses the previously created, instance to find the class that was created before. We can simply do everything in one step by sending the selected class URI after the decision of completeness. And then we just substitute the class coming from the client into ?SkeletalRegion variable.
So the query looks so:
```SPARQL
SELECT ?BoneSection   ?BoneOrgan 
WHERE {
?BoneSection       rdfs:subClassOf           rdfbones:EntireBone .
?BoneOrgan         obo:systemic_part_of      ?SkeletalRegion .
?BoneSection       obo:regional_part_of      ?BoneOrgan .
}
````

And just create the "SkeletalRegion" instance afterwards with the type of the selected class.

```SPARQL
"SkeletalRegion" rdf:type  ?SkeletalRegion 
````

The next over complicated part is the query right below the first one. It aims to find the ?BoneOrgan class form the previously created "RegionBonesSections" instances, to create "RegionTypes" objects. But the ?BoneOrgan class have already occurred in the previous query. So I believe we can completely omit the second query, by selecting the ?BoneOrgan as well from the first query: 

```SPARQL
SELECT ?BoneSection   ?BoneOrgan 
WHERE {
?BoneSection       rdfs:subClassOf           rdfbones:EntireBone .
?BoneOrgan         obo:systemic_part_of      ?SkeletalRegion .
?BoneSection       obo:regional_part_of      ?BoneOrgan .
}
````

And create the "RegionBone" instances from the ?BoneOrgan result set.

Furthermore I think the _ obo:systemic_part_of _ predicate should have a * after it because in the complete case we want to create all bone organ that is a systemic part of the selected skeletal region. So to discover the graph like this: 

[[images/skeletalInventory/systemic.png]]

we need a query: 

```SPARQL
SELECT ?BoneSection   ?BoneOrgan 
WHERE {
?BoneSection       rdfs:subClassOf           rdfbones:EntireBone .
?BoneOrgan         obo:systemic_part_of*     ?SkeletalRegion .
?BoneSection       obo:regional_part_of      ?BoneOrgan .
}
````



