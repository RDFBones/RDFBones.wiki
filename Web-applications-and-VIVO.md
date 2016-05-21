The web applications have two main parts. The first is the **front-end**, which incorporates the webpages that allows the user to browse, add and edit data. The second part is the back-end, which is basically the server code that processes requests, perform the necessary data operations, queries and assembles the response page.

Through a simple example I would like tho show the main logic of an application : 





But it can happen that we do not just want display single instances with their label, but more complicated data structures consisting of multiple triples.

Let assume that the extension of our toy ontology : 

![screen shot 2016-05-09 at 14 00 15](https://cloud.githubusercontent.com/assets/7580884/15112418/67d86618-15ee-11e6-9bc9-ff56d0bf1910.png)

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

So in the case of this extended ontology we have to rewrite our class like this : 

![screen shot 2016-05-09 at 15 34 12](https://cloud.githubusercontent.com/assets/7580884/15114714/81d1c17e-15fb-11e6-9316-f18a5ecd9309.png)

This is as well possible in VIVO but it is not convenient as it could be. The idea is to define an application ontology, with which that be able to define queries and interface layouts from an interface conveniently.

The idea behind this is that queries can be considered as graphs, so it is possible to build an interface assembles a query as a graph. Moreover by the user interface consist of list and table, which as well easy to model. 

Important to note that this configuration belongs always to predicate. In the last case this predicate is the _:studies_. To this predicate we have to define our custom configuration. Like this : 

![screen shot 2016-05-09 at 15 45 04](https://cloud.githubusercontent.com/assets/7580884/15115006/0957b12a-15fd-11e6-9cb0-ed854af1250a.png)

So the server checks by each predicate if it is a custom query and template, and if it exists then it has to be applied.
In the next document I would like to show this subset of the software ontology that could be capable of storing the required information.

Currently in VIVO there is a such page structure : 

![screen shot 2016-05-09 at 13 48 26](https://cloud.githubusercontent.com/assets/7580884/15112182/be37ebde-15ec-11e6-8b2e-aaf779f7dcdf.png)
[Back to Home](Home)