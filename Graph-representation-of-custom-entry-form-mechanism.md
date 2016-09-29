In this article the following definition is discussed: 

![screen shot 2016-09-29 at 17 13 15](https://cloud.githubusercontent.com/assets/7580884/18959911/11dd189a-8668-11e6-98ed-40c9e0c67376.png)
**Figure_** Data input process definition for planning


Adding new data to an individual in VIVO consists of the following steps:

1. Calling the custom entry form (client)
2. Processing the request and sending out the entry form (server)
3. Filling out the form and submitting (client)
4. Processing the submission, creating the data and redirect to a profile page (server)

In the figure at the beginning the nodes of the graph has different colours and form, which have the following meaning:

Form
* Ellipse - Class
* Square - Instance

Colour

* Light red - Input instance (the instance to the new data has to be added)
* Light yellow - New instance (the server has to generate a new URI)
* Red - Element that appear on the interface as selection

Moreover the graph itself defines a set of constraints. If there is a path between an input variable (light red) and a variable on the interface (red), then by the entry form loading (2.step) the server has to evaluate it as a SPARQL query so that the entry form can display the appropriate values.

![screen shot 2016-09-29 at 17 26 20](https://cloud.githubusercontent.com/assets/7580884/18960394/dd6c4732-8669-11e6-9769-4546f96a2c1f.png)

The following images shows the whole process of data input : 

![screen shot 2016-09-29 at 17 26 20](https://cloud.githubusercontent.com/assets/7580884/18960394/dd6c4732-8669-11e6-9769-4546f96a2c1f.png)






