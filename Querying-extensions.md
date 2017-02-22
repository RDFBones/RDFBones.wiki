##Introduction##

In our extensions there different types of restriction appear. The restrictions are defined through blank nodes.

**1. owl:someValuesFrom**

The following restriction expresses that a football team has to have at least one football player. 

```N3
@prefix eq : <http://example.org/> .

eq:FootballTeam rdfs:subClassOf [
    rdf:type                   owl:Restriction .
    owl:onProperty             eq:hasPlayer .
    owl:someValuesFrom         eq:FootballPlayer .
]
```

A query that asks in which type of type team can football player play:

```SPARQL
prefix eq : <http://example.org/> 
PREFIX owl: <http://www.w3.org/2002/07/owl#> 
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#> 

SELECT ?playerType 
WHERE {
    ?teamType         rdfs:subClassOf          ?restriction .
    ?restriction      owl:onProperty           eq:hasPlayer .
    ?restriction      owl:someValuesFrom       ?playerType .
    FILTER ( ?teamType = eq:FootballTeam ) .
}
```
Or the other way around getting in which type of type team can football player play:

```SPARQL
SELECT ?teamType 
WHERE {
    ?teamType         rdfs:subClassOf          ?restriction .
    ?restriction      owl:onProperty           eq:hasPlayer .
    ?restriction      owl:someValuesFrom       ?playerType .
    FILTER ( ?playerType = eq:FootballPlayer ) .
}
```

**2. owl:allValuesFrom**

The following restriction expresses that a football team can have only football players. 
```
@prefix eq : <http://example.org/> .

eq:FootballTeam rdfs:subClassOf [
    rdf:type                   owl:Restriction .
    owl:onProperty             eq:hasPlayer .
    owl:allValuesFrom          eq:FootballPlayer .
]
```
The queries are the same.

**3. qualified cardinality restrictions**

The following restriction expresses that a football team must have exactly 11 football players. 

N3:
```N3
@prefix eq : <http://example.org/> .
eq:FootballTeam rdfs:subClassOf [
    rdf:type                   owl:Restriction .
    owl:onProperty             eq:hasPlayer .
    owl:qualifiedCardinality   11^^xsd:nonNegativeInteger.
    owl:onClass                eq:FootballPlayer .
]
````
OWL:
```OWL
 <owl:Class rdf:about="http://example.org/FootballTeam>
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://example.org/hasPlayer"/>
               <owl:qualifiedCardinality rdf:datatype="http://www.w3.org/2001/XMLSchema#nonNegativeInteger">11</owl:qualifiedCardinality>
                <owl:onClass rdf:resource="http://example.org/FootballPlayer"/>
            </owl:Restriction>
        </rdfs:subClassOf>
</owl:Class>
```

Thus the query that asks how many and which players can play in a football team.

```SPARQL
prefix eq : <http://example.org/> 
PREFIX owl: <http://www.w3.org/2002/07/owl#> 
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#> 

SELECT ?playerType ?cardinality 
WHERE {
    ?teamType         rdfs:subClassOf           ?restriction .
    ?restriction      owl:onProperty            eq:hasPlayer .
    ?restriction      owl:qualifiedCardinality  ?cardinality .
    ?restriction      owl:onClass               ?playerType .
    FILTER ( ?teamType = eq:FootballTeam ) .
}
```


### Study Design Execution ###

The task in the case of study design execution profile is to find the bone segments that are defined as inputs for the specimen collection process. As we agreed to each assay belongs only one specimen and specimen collection process. In the FrSexEst extensions the following restrictions are defined for the assays.

The specimen is assigned to the assay _ExternalOccipitalProtuberance_ with qualified cardinality restriction: 

```XML
 <owl:Class rdf:about="http://w3id.org/rdfbones/extensions/FrSexEst#Assay.ExternalOccipitalProtuberance">
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/OBI_0000293"/>
                <owl:qualifiedCardinality rdf:datatype="http://www.w3.org/2001/XMLSchema#nonNegativeInteger">1</owl:qualifiedCardinality>
                <owl:onClass rdf:resource="http://w3id.org/rdfbones/extensions/FrSexEst#Specimen.ExternalOccipitalProtuberance"/>
            </owl:Restriction>
        </rdfs:subClassOf>
</owl:Class>
```

And the specimen types are assigned to the specimen collection process with owl:allValuesFrom restriction. 

```XML
<owl:Class rdf:about="http://w3id.org/rdfbones/extensions/FrSexEst#SpecimenCollectionProcess.ExternalOccipitalProtuberance">
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/OBI_0000299"/>
                <owl:allValuesFrom rdf:resource="http://w3id.org/rdfbones/extensions/FrSexEst#Specimen.ExternalOccipitalProtuberance"/>
            </owl:Restriction>
        </rdfs:subClassOf>
    </owl:Class>
```

For bone segment definition as input for specimen collection process either owl:allValuesFrom or owl:someValuesFrom restriction is used. An example with _owl:allValuesFrom_:

```XML
<owl:Class rdf:about="http://w3id.org/rdfbones/extensions/FrSexEst#SpecimenCollectionProcess.ExternalOccipitalProtuberance">
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/OBI_0000293"/>
                <owl:allValuesFrom rdf:resource="http://w3id.org/rdfbones/core#EntireBonyPartOfOccipitalBone"/>
            </owl:Restriction>
        </rdfs:subClassOf>
</owl:Class>

But for example by the _FrontalAndParietalEminences_ there are multiple bone segment types can be selected, thus _owl:someValuesFrom_ is used.

```OWL
 <owl:Class rdf:about="http://w3id.org/rdfbones/extensions/FrSexEst#SpecimenCollectionProcess.FrontalAndParietalEminences">
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/OBI_0000293"/>
                <owl:someValuesFrom rdf:resource="http://w3id.org/rdfbones/core#EntireBonyPartOfFrontalBone"/>
            </owl:Restriction>
        </rdfs:subClassOf>
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/OBI_0000293"/>
                <owl:someValuesFrom rdf:resource="http://w3id.org/rdfbones/core#EntireBonyPartOfParietalBone"/>
            </owl:Restriction>
        </rdfs:subClassOf>
</owl:Class>
```


So the query the retrieves the bone organ instances that can be assigned to an assay needs three restriction variables.
(_R0_assayType, R0_specimenCollectionProcessType, R1_specimenCollectionProcessType_).

```SPARQL
SELECT DISTINCT  ?boneSegment 
WHERE { 
	?boneSegment	rdf:type	?boneSegmentType.
	?specimenCollectionProcessType rdfs:subClassOf ?R0_specimenCollectionProcessType.
	?R0_specimenCollectionProcessType owl:onProperty obo:OBI_0000293.
	?R0_specimenCollectionProcessType ?restrictionType0 ?boneSegmentType.
	FILTER ( ?restrictionType0 = owl:allValuesFrom || ?restrictionType0 = owl:someValuesFrom) .
	?specimenCollectionProcessType	rdfs:subClassOf	obo:OBI_0000659.
	?specimenCollectionProcessType rdfs:subClassOf ?R1_specimenCollectionProcessType.
	?R1_specimenCollectionProcessType owl:onProperty obo:OBI_0000299.
	?R1_specimenCollectionProcessType owl:allValuesFrom ?specimenType.
	?specimenCollectionProcessType	rdfs:subClassOf	obo:OBI_0000659.
	?assayType rdfs:subClassOf ?R0_assayType.
	?R0_assayType owl:onProperty obo:OBI_0000293.
	?R0_assayType owl:onClass ?specimenType.
	FILTER ( ?assayType = <http://w3id.org/rdfbones/extensions/FrSexEst#Assay.MandibleAsAWhole> ) . 
 }
````

The whole structure illustrated: 

![screen shot 2017-02-22 at 15 42 07](https://cloud.githubusercontent.com/assets/7580884/23216260/b5495a78-f915-11e6-9125-4ea33cd1ae14.png)






