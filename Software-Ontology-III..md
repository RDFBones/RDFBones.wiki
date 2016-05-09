[Back](Design Issues)

This article discusses the configuration of the data display. In the previous [first part](Software Ontology I.) I already addressed how should we display the particular data. This is actually just actually an advanced table view.

After the queries defined with the faux properties are performed, they are immediately sent to the page in a form of list of objects, which were generated from the sparql result table : 

We have the possibility to show this data in a simple table : 

![screen shot 2016-05-09 at 20 37 58](https://cloud.githubusercontent.com/assets/7580884/15123863/f2a75862-1625-11e6-9c8e-0990347ef70b.png)

But we would like to build a more sophisticated interface that groups the results based on field of the table and shows it.

![screen shot 2016-05-09 at 19 37 12](https://cloud.githubusercontent.com/assets/7580884/15122027/73866e5e-161d-11e6-800b-a1389485b8fa.png)

![screen shot 2016-05-09 at 19 14 44](https://cloud.githubusercontent.com/assets/7580884/15121314/4f20bf68-161a-11e6-8674-df6b670f6433.png)


To be able to tackle the problem we have to define what happens. Actually nothing special happens just the rows of the table is placed into the leaf of the tree.
Simple example : 

![screen shot 2016-05-09 at 20 58 29](https://cloud.githubusercontent.com/assets/7580884/15124533/d11b8990-1628-11e6-9575-728bcbe705c3.png)

So let us see how can we model then the application with a more elaborate software ontology : 

![screen shot 2016-05-09 at 21 00 03](https://cloud.githubusercontent.com/assets/7580884/15124583/0af44800-1629-11e6-9c39-326ec192f4ae.png)





