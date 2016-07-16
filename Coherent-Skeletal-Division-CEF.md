In this case we have different cases as well. The first group is the partly symmetric bones.
To this category belong the neurocranium and the viscerocranium. 
At first we have define the data structure to be loaded to the page : 

**Partly Symmetric Bones**

```JS
var data = {
    uri : "...",
    label : "Neurocranium",
    systemicParts : [
       {  
           label : "Frontal Bone",
           uri : "...",
       }, {
           label : "Parietal Bone",
           existing : [{ uri : "", label : "", completeness : "" } ..]
           subClasses : [
              { 
               label : "Left Parietal Bone", 
               uri : "",
               existing : [{ uri : "", label : "", completeness : "" } ..]
              }, {
                label : "Left Parietal Bone", 
                uri : "",
                existing : [{ uri : "", label : "", completeness : "" } ..]
              }
           ]
       }
}
```

---
[![](images/leftArrow.png)](Skeletal Inventory Pages)
