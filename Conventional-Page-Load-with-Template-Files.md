To realize this small application first we have to create a main routine that generates the page of the list of the people. The first step is to write the query for the existing people, 

In both cases the really first step is to define that query that gets the data. In our case the query looks like this : 

```SPARQL
SELECT ?personUri ?label 
WHERE {
   ?personUri   rdf:type  myApplication:Person .
   ?personUri   rdfs:label   ?label .
}
```
Let assume the the following dataset comes out : 

| personUri        | label    | 
| ------------- |:-------------:| 
| 12345      | Black Bob | 
| 12346        | Jane Red  |   
| 12347  | Adan White    |    

This dataset is represented in Java as list of the map :  

```JAVA
ArrayList<Map<String, String>> people
```

The list contains as many elements as many rows are there, and the elements, in our case maps, contains as many key-value pair as many columns the dataset have. For example we get _Jane Red_

```JAVA
people[1].get("label")
````
(the indexing of the list starts with 0) and we get _12347_ from 

```JAVA
people[2].get("personUri")
```



To turn this data into a web page we need a template file and a template engine. The template engine is program part runs on the server and capable of generating webpages dynamically based on input data.

We have to exercise by writing our template :  
* Display the name of the people
* Program the name field that it works as link 

The result is passed to the template engine in form of a list of objects called _person_, and each element of the list has the two fields personUri and label. So the template file looks like this : 

```FTL
<div class="header"> People </div>
<#list people as person>
   <a href="http://myApplication.com/profilePage/$(person.personUri)">
     <div class = "myStyle"> $(person.label) </div>
   </a>
</#list>
```

Where the <a/> tag makes around the div makes a link from it. The idea is that to href parameter we substitute the uri of the person, so that the servers knows after the click which person`s data has to be displayed. So the result page comes out from the template engine : 

```HTML
<div class="header"> People </div>
   <a href="http://myApplication.com/profilePage/12345">
     <div class = "myStyle"> Black Bone </div>
   </a>
   <a href="http://myApplication.com/profilePage/12346">
     <div class = "myStyle"> Jane Red </div>
   </a>
   <a href="http://myApplication.com/profilePage/12347">
     <div class = "myStyle"> Black Bob </div>
   </a>
</#list>
```

So in one image the class that generates the main page of our application looks like this : 

![screen shot 2016-05-21 at 08 39 38](https://cloud.githubusercontent.com/assets/7580884/15446938/9282bcca-1f2f-11e6-883a-bf3a036c08d7.png)


[Back to Web applications - Data Display](Web applications - Data Display)
