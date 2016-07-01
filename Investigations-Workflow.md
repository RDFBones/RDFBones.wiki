In RDFBones, all processes that generate research data as such are referred to as 'investigations' (read more about the modelling of data from investigations in the [RDFBones-O wiki](https://github.com/RDFBones/RDFBones-O/wiki/Investigations)). This page describes processes during data entry.

[[/images/flowCharts/RDFBones_Investigations_FlowChart.png]]  
**Figure**: Processes in entering information on investigations, part 1 (cf. [[key to symbols in flow charts | Flow Chart Legend]]).

By way of illustration, it is assumed that a certain type of investigation ('investigation type 1') is implemented in an RDFBones extension (namespace prefix ext:) as class ext:InvestigationType1. This extension is used to enter data from a specific investigation ('Study A'), which is of this type.

The user will initiate data entry by creating a new instance ('Study A') of the subclass of class obo:OBI_0000066 ('Investigation') that defines the required investigation type (here: ext:InvestigationType1) and entering a string for the label (here: "Study A").

The creation of instance 'Study A' triggers the automatic creation of other instances that are mandatory for modelling data from an investigation (cf. [Investigations](https://github.com/RDFBones/RDFBones-O/wiki/Investigations) in the RDFBones-O wiki).

'Planning A' is created as an instance of the subclass of obo:OBI_0000066 ('Planning') that defines the planning process which is part of (obo:BFO_0000050) investigations of type 1:

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX ext: <RDFBones extension defining investigation type 1>
SELECT ?PlanningInvestigationType1
WHERE {
  ?PlanningInvestigationType1 rdfs:subClassOf obo:OBI_0000066
  ?PlanningInvestigationType1 obo:BFO_0000050 ext:InvestigationType1
}
```

In the current example, this is ext:PlanningInvestigationType1. 'Planning A' is automatically related to 'Study A' with the object property obo:BFO_0000050 ('part of').

The same goes for 'Study design execution A' which is created as instance of the subclass of class obo:OBI_0000471 ('Study design execution') that defines the execution process which is part of investigations of type 1:

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX ext: <RDFBones extension defining investigation type 1>
SELECT ?ExecutionInvestigationType1
WHERE {
  ?ExecutionInvestigationType1 rdfs:subClassOf obo:OBI_0000471
  ?ExecutionInvestigationType1 obo:BFO_0000050 ext:InvestigationType1
}
```

In the current example, this is ext:ExecutionInvestigationType1. 'Study design execution A' is automatically related to 'Study A' with the object property obo:BFO_0000050 ('part of').

Each investigation, no matter of which type, has an instance of obo:OBI_0000260 ('Plan') for giving information on how the study design of a certain investigation type is to be applied in a specific investigation (cf [Investigation planning](https://github.com/RDFBones/RDFBones-O/wiki/Investigation-planning) in the RDFBones-O wiki). As a consequence, 'Plan A' is automatically created as an instance of that class and related to the instance representing the study design execution process of the investigation (here: 'Study design execution A') with the object property obo:BFO_0000054 ('realized in').

Depending on the definition of an investigation type in the RDFBones extension that implements it, planning processes of investigations might have one or more instances of class obo:OBI_0001908 ('Testable hypothesis') as specified input (obo:OBI_0000295 'is specified input'). This relationship is defined with restrictions on the inverse property obo:OBI_0000293 ('has_specified_input') for the class specifying the planning process of a certain investigation type (here: ext:PlanningInvestigationType1). If a planning process has hypotheses as input, these can be identified as follows:

```sparql
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX ext: <RDFBones extension defining investigation type 1>
SELECT ?TestableHypothesis
WHERE {
  ?TestableHypothesis a obo:OBI_0001908
  ext:PlanningInvestigationType1 obo:OBI_0000293 ?TestableHypothesis
}
```

In the current example, this is 'Hypothesis 1'. As the restrictions on the class defining the planning process have instances in their ranges, these relations formally also apply to all instances of the class. Software that does not evaluate such axioms will have to re-created them automatically.

Similarly, the class defining the planning process of an investigation (here: ext:PlanningInvestigationType1) has a restriction on object property obo:OBI_0000299 ('has specified output') with an instance of class obo:OBI_0500000 ('Study design') or one of its subclasses in the range. This relation applies to all instances of the planning class but might have to be re-created for the instance relating to the current investigation (here: 'Planning A'). The instance specifying the study design for a specific investigation can be found like this:

```sparql
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX ext: <RDFBones extension defining investigation type 1>
SELECT ?StudyDesign
WHERE {
  ?StudyDesign a obo:OBI_0500000
  ext:PlanningInvestigationType1 obo:OBI_0000299 ?StudyDesign
}
```