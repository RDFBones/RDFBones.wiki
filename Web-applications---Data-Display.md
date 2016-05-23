
Through a simple example I would like tho show the main logic of an application. The example explains through the following toy ontology :  

![screen shot 2016-05-06 at 21 01 57](https://cloud.githubusercontent.com/assets/7580884/15083490/ce1357da-13cd-11e6-9838-0453c32f8835.png)

Let assume we have two pages in our ontology. The first is which list the people in the system, and each list entry is a link to the profile of the person, that shows the additional information : 

![screen shot 2016-05-21 at 07 34 21](https://cloud.githubusercontent.com/assets/7580884/15446607/aaa0c0b2-1f26-11e6-9d73-bbd620e9b990.png)

(Let us disregard for now the possibility of adding new data)

To realize this small application first we have to create a main routine that generates the page of the list of the people. The first step is to write the query for the existing people, and write the so called template page that displays the data. The query looks like this : 

```SPARQL
SELECT ?personUri ?label 
WHERE {
   ?personUri   rdf:type  myApplication:Person .
   ?personUri   rdfs:label   ?label .
}
```

Let assume the the following dataset comes out : 

| ?personUri        | ?label    | 
| ------------- |:-------------:| 
| 12345      | Black Bob | 
| 12346        | Jane Red  |   
| 12347  | Adan White    |    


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


[Back to Web applications and VIVO](Web applications and VIVO)