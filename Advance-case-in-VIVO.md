But it can happen that we do not just want display single instances with their label, but more complicated data structures consisting of multiple triples.

Let assume that we want to store the date of the start and end of the person studies. This requires a so called mediator class that encapsulates a set information. This the _Attendance_ class. 

![screen shot 2016-05-09 at 14 00 15](https://cloud.githubusercontent.com/assets/7580884/15112418/67d86618-15ee-11e6-9bc9-ff56d0bf1910.png)


So then it is clear that it is not possible to load the information of this extended ontology as it was written in the previous article, but we need a more complex case.


```SPARQL
SELECT ?unversity ?from ?to
WHERE {
   ?instanceUri   :studies ?attendance .
   ?attendance    :at      ?universtiy .
   ?attendance    :from    ?from .
   ?attendance    :to    ?to .
}
```

And this requires a new type of template as well. Because it were not enough to display only the label, like by the default case. For this purpose VIVO offers the custom view forms.

### VIVO Custom View Forms ###


Each custom view form consist of a query definition, and of a custom template file. It is right now defined in an XML file so not configurable through RDF-triples, this means it is not configurable totally through triples.

```N3
:Attendance       vitro:customViewForm      "attendanceCustomViewForm.xml" 
````


![screen shot 2016-05-23 at 13 16 41](https://cloud.githubusercontent.com/assets/7580884/15469150/9dbaf156-20e8-11e6-8603-54a5bb0b0064.png)



The idea behind this is that queries can be considered as graphs, so it is possible to build an interface assembles a query as a graph. Moreover by the user interface consist of list and table, which as well easy to model. 

Important to note that this configuration belongs always to predicate. In the last case this predicate is the _:studies_. To this predicate we have to define our custom configuration. Like this : 

![screen shot 2016-05-09 at 15 45 04](https://cloud.githubusercontent.com/assets/7580884/15115006/0957b12a-15fd-11e6-9cb0-ed854af1250a.png)

So the server checks by each predicate if it is a custom query and template, and if it exists then it has to be applied.
In the next document I would like to show this subset of the software ontology that could be capable of storing the required information.

Currently in VIVO there is a such page structure : 

![screen shot 2016-05-09 at 13 48 26](https://cloud.githubusercontent.com/assets/7580884/15112182/be37ebde-15ec-11e6-8b2e-aaf779f7dcdf.png)
[Back to Web applications and VIVO](Web applications and VIVO)