The definition of restriction in OWL works through blank nodes.

N3:
```N3
@prefix eq : <http://example.org/> .

eq:FootballPlayer rdfs:subClassOf [
    rdf:type                   owl:Restriction .
    owl:onProperty             eq:playsIn .
    owl:onClass                eq:FootballTeam .
]  

````
OWL:
```OWL
 <owl:Class rdf:about="http://example.org/FootballPlayer>
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://example.org/playsIn"/>
                <owl:onClass rdf:resource="http://example.org/FootballTeam"/>
            </owl:Restriction>
        </rdfs:subClassOf>
</owl:Class>
```

Thus the query that asks in which type of type team can football player play:

```SPARQL
prefix eq : <http://example.org/> 
PREFIX owl: <http://www.w3.org/2002/07/owl#> 
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#> 

SELECT ?teamType 
WHERE {
    ?playerType       rdfs:subClassOf   ?restriction .
    ?restriction      owl:onProperty    eq:playsIn .
    ?restriction      owl:onClass       ?teamType .
    FILTER ( ?playerType = eq:FootballPlayer ) .
}
```

Or the other way around getting which type of player can play in a football team:

```SPARQL
SELECT ?playerType 
WHERE {
    ?playerType       rdfs:subClassOf   ?restriction .
    ?restriction      owl:onProperty    eq:playsIn .
    ?restriction      owl:onClass       ?teamType .
    FILTER ( ?teamType = eq:FootballTeam ) .
}
```

The task in the case of study design execution profile is to find the bone segments that are defined as inputs for the specimen collection process. As we agreed to each assay belongs only one specimen and specimen collection process. In the FrSexEst extensions the following restrictions are defined for the assay ExternalOccipitalProtuberance.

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

```XML
<owl:Class rdf:about="http://w3id.org/rdfbones/extensions/FrSexEst#SpecimenCollectionProcess.ExternalOccipitalProtuberance">
        <rdfs:subClassOf rdf:resource="http://purl.obolibrary.org/obo/OBI_0000659"/>
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/OBI_0000293"/>
                <owl:allValuesFrom rdf:resource="http://w3id.org/rdfbones/core#EntireBonyPartOfOccipitalBone"/>
            </owl:Restriction>
        </rdfs:subClassOf>
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/OBI_0000299"/>
                <owl:allValuesFrom rdf:resource="http://w3id.org/rdfbones/extensions/FrSexEst#Specimen.ExternalOccipitalProtuberance"/>
            </owl:Restriction>
        </rdfs:subClassOf>
    </owl:Class>
````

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

The whole structure visualised: 

![screen shot 2017-02-22 at 14 53 34](https://cloud.githubusercontent.com/assets/7580884/23214364/b98818b0-f90e-11e6-966a-03a3c50c9504.png)



