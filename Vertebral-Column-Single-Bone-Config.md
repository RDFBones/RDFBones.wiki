### Vertebral Column ###

**InputClass** : FMA:9914

```JS
dataInit = [{
  object : "pageData.inputClasses",
  operation : {
     type : "query",
     queryType : "subClass2",
     parameters : [{
         type : sw.gloabal,
         key : "classUri",
         value : "inputClass",
     }]
 }
}, {
  object : "pageData.inputClasses.subClasses"
  operation : {
     type : "query",
     queryType : "subClass",
     parameters : [{
         value : "inputClasses.uri",
         name : "inputClass",
     }]
 }, 
}]
```

Then we have in the variable _pageData.inputClasses_ everything we need. Then we call the _SingleBoneCustomEntryForm_ 
object, that is programmed so that it uses _pageData.inputClasses_ variable. 

```JS
pageData.pageElements = [ {
        
    
        pageLoader : default,
} ]
````


```JS
def = [
   { //Vertebra  
     uri : "http://purl.obolibrary.org/obo/FMA_9914
     dataOperation : "default",
     type : "subClass2", 
  }]
```

---
[![](images/leftArrow.png)](Bone Organ CEF)