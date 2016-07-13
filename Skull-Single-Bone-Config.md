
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
[![](images/leftArrow.png)](Bone Organ CEF)