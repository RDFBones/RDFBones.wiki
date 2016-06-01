### Example Problem and Ontology ###

Let assume our application has to manage an online bike store. The store sells only two types of bikes, _KTM_ and _Kona_.

![screen shot 2016-06-01 at 12 15 44](https://cloud.githubusercontent.com/assets/7580884/15706189/9938fb44-27f2-11e6-8888-4ac185d27cb4.png)


Each two type a basic set of components that are in the prize, but there is a possibility to buy extra components. However to a _Kona_ bike we must not add _KTM_ component, and to _KTM_ bike _Kona_ component, because the two types are not compatible. Of this requirement our application has to be aware of.

To model the problem, we need additionally a class for the components with subclasses for different types of it.


![screen shot 2016-06-01 at 12 35 33](https://cloud.githubusercontent.com/assets/7580884/15706778/8ad877ac-27f5-11e6-8c96-0a4ee75f5542.png)



### Solution ###

By the solution we exploit in the RDF the restrictions are possible to be stored in RDF triples. What we have to do is define with RDF triples the following rules : 

* To _Kona_ bikes we can add only _Kona_ extra component
* To _KTM_ bikes we can add only _KTM_ extra component


In the definitions looks as follows : 

```Turtle
Kona rdfs:subClassOf [
   rdf:type   owl:restriction .
   owl:onProperty  extra   .
   owl:allValuesFrom _KoneComponents_ .]


KTM rdfs:subClassOf [
   rdf:type   owl:restriction .
   owl:onProperty  extra   .
   owl:allValuesFrom _KTMComponents_ .]

````

In illustrate the restrictions in a simplified way by red arrows : 

![screen shot 2016-06-01 at 12 46 10](https://cloud.githubusercontent.com/assets/7580884/15707030/d88e0a24-27f6-11e6-8afb-7abdc67c3c27.png)


So our ontology we extended and now it contains the restriction. The nice in RDF that we query the this 


### Application ###

In the explanation I stay by the VIVO page organisation. So we have a profile page, that offer links for adding new information by custom entry form. In our example the only one link points to custom entry form for extra components.
So the goal is that if we are on the profile page of a bike, and we click on the add new component then the entry shows
the admissible components : 


![screen shot 2016-06-01 at 12 46 10](https://cloud.githubusercontent.com/assets/7580884/15707274/22149ea0-27f8-11e6-822e-d16a3cc563d2.png)
 
 



[![](images/leftArrow.png)](VIVO Extensions)