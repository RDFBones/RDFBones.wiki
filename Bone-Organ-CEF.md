In the first case we have get a parent class. For example the _Vertebra_. Then we as for each subClasses and create a list from it. A bone organ editor list.

This is simple and always same. We do not care about existing bone organs. We can add as many as we want.
This is the assembly of multiple custom entry forms, so we send JSON Object to the server. 
Let see the different cases : 


### The discussion of the configuration of the different skeletal regions ###

* [Vertebral Column](Vertebral Column Single Bone Config)
* [Skull](Skull Limb Single Bone Config)
* [Upper Limb](Upper Limb Single Bone Config)
* [Lower Limb](Lower Limb Single Bone Config)
* [Thoracic Bones](Thoracic Bones Single Bone Config)
* [Pelvic Girdle](Pelvic Girdle Single Bone Config)
* [Shoulder Girdle](Shoulder Girdle Single Bone Config)




### Skull ###

**InputClass**  : FMA:46565

And we have as hard coded dataset the symmetric bones of Neurocranium and Viscerocranium.

Here we have a differentDataSet

```JS
dataInit = [{
		
	object : "pageData.skeletalDivision.boneDivisions",
	operation : {
		type : "query",
		queryType : "systemicPartsWithout",
		parameters : [
			{
				value : "skeletalDivision.uri",
				name : "classUri",
			}, 
		]
	}
}, {
		object : "pageData.skeletalDivision.boneDivisions.systemicParts",
		operation : {
			type : "query",
			queryType : "systemicPartsWithout",
			parameters : [
				{
					value : "boneDivisions.uri",
					name : "classUri",
				}, 
			]
		}
},{
		object : "pageData.skeletalDivision.boneDivisions.symmetricBones",
		operation : {
			type : "query",
			queryType : "subClasses",
			parameters : [
				{
					value : {
						type : sw.field,
						of : {
							type : sw.field,
							of : {
								type : sw.global,
								key : "partlySymmetricBones",
							},
							key : "boneDivisions.uri",
						},
						key : {
							type : sw.constant,
							value : "parentRegions",
						},
					},
					name : "classUri",
				},
			],
		}
}
}]
```


```JS
pageData.pageElements = [ {
	type : sw.customPage,
	pageLoader : PartlySymmetricSingleBones,
} ]
````










---
[![](images/leftArrow.png)](Skeletal Inventory Pages)
