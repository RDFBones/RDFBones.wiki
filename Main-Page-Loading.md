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

Now let us see the possibilities two possibilities to generate web pages from the this data.

### Templating

To turn this data into a web page we need a template file and a template engine. The template engine is in our case the FTL template engine. The idea is that the template engine receives a template file and a dataset, and generates the out HTML page. The template engine can handle any kind of datatype represented in Java. So we can pass simply the dataset explained above.

In FTL we can access generate a list of elements if a lists is passed to the engine. Since our data is called _people_ we can access this in FTL like this : 

```FTL
<#list people as person>
   // The definition of the page
</#list>
````

As the _people_ list is an object, then the _person_ variable will be an object whose fields can be accessed : 

```FTL
<#list people as person>
   ${person.personUri}    ${person.label}
</#list>
```

Till now it was only the programming logic of the FTL, but let us see how can we create an HTML page. As it was explained on the parent article, the list does not only shows the data but its entries has to be links to the profile page to the individual people. So we have to make a link that shows redirects us to next the profile page, and its value is the name of the person. To this we have to assemble the URL of the link, so that if it is clicked, then the server knows what kind of page has to be shown. For example we program our application the _/profilePage_ URL is processed by the profile page generator class, then the linke the _Black Bob_'s page looks like this in HTML : 

```HTML
<a href="http://myApplication.com/profilePage/uri=12345">
  <div> Black Bob </div>
</a>
````
(In the next article it will be explained how the _uri=12345_ is handled by the server).

Putting together everything the template file : 

```FTL
<div class="header"> People </div>
<#list people as person>
   <a href="http://myApplication.com/profilePage/uri=$(person.personUri)">
     <div class = "myStyle"> $(person.label) </div>
   </a>
</#list>
```

And the result accordingly : 

```HTML
<div class="header"> People </div>
   <a href="http://myApplication.com/profilePage/id=12345">
     <div class = "myStyle"> Black Bone </div>
   </a>
   <a href="http://myApplication.com/profilePage/id=12346">
     <div class = "myStyle"> Jane Red </div>
   </a>
   <a href="http://myApplication.com/profilePage/id=12347">
     <div class = "myStyle"> Adam  White </div>
   </a>
</#list>
```

So in one image the class that generates the main page of our application looks like this : 

![screen shot 2016-05-23 at 10 00 08](https://cloud.githubusercontent.com/assets/7580884/15464022/2bdeeada-20cd-11e6-83d5-7a777aa37b94.png)

[![left-arrow](https://cloud.githubusercontent.com/assets/7580884/15472888/8fb0d494-20fd-11e6-964e-21291ca0e15a.png)](Web applications - Data Display)
