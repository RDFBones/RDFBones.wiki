The source of the customisation of the profile page : 

https://wiki.duraspace.org/display/VIVO/Class-specific+templates+for+profile+pages

The first step is to assign an ftl file to the class : 
 
```
bibo:Document	vitro:customDisplayViewAnnot "documentProfilePage.ftl"^^xsd:string .
```

This custom ftl file aims to display information related to the instance of _bibo:Document_ classes. Let assume we have the following triples in our database.

[[/images/biboDataGetter.png]]

And we want show on the the profile page of _docmumentInstance_ the values of _propertyABC_ and _propertyXYZ_. Then we need to define a so called _DataGetter_ to the _bibo:Document_ class, that queries the data for us.


[[/images/biboDG.png]]


Then these data will be stored for the Freemarker templates, and can be used with the _documentInfo_ variable in the  _documentProfilePage.ftl_ (defined at the beginning) : 

```
#documentProfilePage.ftl
<div> ${documentInfo.xyzVar} </div>
<div> ${documentInfo.abcVar} </div>
```












