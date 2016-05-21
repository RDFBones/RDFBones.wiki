The web applications have two main parts. The first is the **front-end**, which incorporates the webpages that allows the user to browse, add and edit data. The second part is the back-end, which is basically the server code that processes requests, perform the necessary data operations, queries and assembles the response page.

Through a simple example I would like tho show the main logic of an application. The example explains through the following toy ontology :  

![screen shot 2016-05-06 at 21 01 57](https://cloud.githubusercontent.com/assets/7580884/15083490/ce1357da-13cd-11e6-9838-0453c32f8835.png)

Let assume we have two pages in our ontology. The first is which list the people in the system, and each list entry is a link to the profile of the person, that shows the additional information : 

![screen shot 2016-05-21 at 07 34 21](https://cloud.githubusercontent.com/assets/7580884/15446607/aaa0c0b2-1f26-11e6-9d73-bbd620e9b990.png)

(Let us disregard for now the possibility of adding new data)

To realize this small application first we have to create a main routine that generates the page of the list of the people. The first step is to write the query for the existing people, and write the so called template page that displays the data. The query looks like this : 

```SPARQL
SELECT ?personURI ?label 
WHERE {
   ?person   rdf:type  myApplication:Person .
   ?person   rdfs:label   ?label .
}
```





So then it is clear that it is not possible to load the information of this extended ontology as it was written [here](Semantic Web based web applications). but we have to define a more complex query.

```SPARQL
SELECT ?unversity ?from ?to
WHERE {
   ?instanceUri   :studies ?attendance .
   ?attendance    :at      ?universtiy .
   ?attendance    :from    ?from .
   ?attendance    :to    ?to .
}
```

Let assume the the following dataset comes out : 

| ?person        | ?label    | 
| ------------- |:-------------:| 
| http://myApplication.com/12345      | Black Bob | 
| http://myApplication.com/12346        | Jane Red  |   
| http://myApplication.com/12347  | Adan White    |    


[Advanced case in VIVO](Advance case in VIVO)

