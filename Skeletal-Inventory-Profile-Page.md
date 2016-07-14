
* Tabs 
 * [Skeletal SubDivision Tab](Skeletal Subdivision Tab)
 * [Coherent Skeletal Division Tab](Coherent Skeletal Division Tab)
 * [Bone Organ Tab](Bone Organ Tab)


### Single Bones ###

One of the most important task of the skeletal inventory page is to differentiate the single bones from the coherent bones. This is really simple, because we need to add an additional row that we exclude each bone organs that to a skeleton division belong : 

```SPARQL
{
...
FILTER NOT EXISTS { ?boneOrgan obo:systemic_part_of ?skeletonDivision }
} 
```

By the creation of the single bones we have to create always an additional triple that denotes which skeletal division the bone belongs to. With the predicate  _rdfbones:boneOrganOf_


This means we can ask by the sinlgebone query this parameter, and the sort can be performed by this.


So we have to which are the main classes of the skeletal divisions : 

```JS
var mainBoneOrgans : [
     "http://purl.obolibrary.org/obo/FMA_9914"  : "vertebra",
     "http://purl.obolibrary.org/obo/FMA_46565" : "skull",
     "http://purl.obolibrary.org/obo/FMA_24139" : "upperlimb",
     "http://purl.obolibrary.org/obo/FMA_24140" : "lowerlimb",
     "http://purl.obolibrary.org/obo/FMA_7480"  : "thoracic",
     "http://purl.obolibrary.org/obo/FMA_16580" : "pelvicGirdle",
]
```








---
[![](images/leftArrow.png)](Skeletal Inventory Pages)
