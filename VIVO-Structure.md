[Back](Design Issues)

Currently in VIVO there is a such page structure : 

![screen shot 2016-05-09 at 13 48 26](https://cloud.githubusercontent.com/assets/7580884/15112182/be37ebde-15ec-11e6-8b2e-aaf779f7dcdf.png)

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
The next issue 
This is as well possible in VIVO but it is not convenient as it could be.

The goal is that the
