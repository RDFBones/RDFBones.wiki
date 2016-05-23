It can easily happen that we do not just want display single instances with their label, but more complicated data structures consisting of multiple triples.

Let assume that we want to store the date of the start and end of a person's studies. To model it in the ontology we need a so called mediator class that encapsulates a set information. In our case this is the _Attendance_ class. So the extended ontology look like this : 

![screen shot 2016-05-09 at 14 00 15](https://cloud.githubusercontent.com/assets/7580884/15112418/67d86618-15ee-11e6-9bc9-ff56d0bf1910.png)

Considering this extended ontology, the default SPARQL query from the previous article is not enough, as well as the default template that displays the label. Thus we need to define a custom query, and custom template that display the new dataset.

### VIVO Custom View Forms ###

Each custom view form consist of a query definition, and of a custom template file. Right now this definition is stored in an xml file, whose name is connected to the triple with the predicate _vitro:customViewForm_.

```N3
:property_       vitro:customViewForm      "attendanceCustomViewForm.xml" 
```

Graphically the definition of the custom view : 

![screen shot 2016-05-23 at 13 16 41](https://cloud.githubusercontent.com/assets/7580884/15469150/9dbaf156-20e8-11e6-8603-54a5bb0b0064.png)

The disadvantage of the approach, is that it is not possible to modify the XML file through the interface. Therefore a possible advancement could be the definition of the custom query and template by means of two different triples.

![screen shot 2016-05-09 at 15 45 04](https://cloud.githubusercontent.com/assets/7580884/15115006/0957b12a-15fd-11e6-9cb0-ed854af1250a.png)


The steps of the page generation : 

* Get the type of the individual whose data has to be stored
* Get the properties whose domain class is the found class
* Check if there is a default query and template definition
* Perform the default or custom queries to get the data
* Pass the data into the template engine incorporating the data custom template names


**[Back to Web applications and VIVO](Web applications and VIVO)**




