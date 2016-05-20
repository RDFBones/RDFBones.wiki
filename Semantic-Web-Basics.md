[Back](Home)

As I already denoted our application uses an so called RDF-Store. RDF is the abbreviation for Resource Description Framework. The speciality of an RDF-Store that every piece of information is stored by means of so called triples. 
A couple of example for storing information in triples : 
````
Bob   likes   Pizza 
John  hasCar  Audi
````
In a triples we call the first element subject, the second is the predicate, and third is the object. In the following part I will explain how it be used to build web applications about it.

### Ontology Basics ###

If an application has to be built, we should not just randomly put triples to the database. We need data scheme, in the RDF world it is called ontology. The interesting by RDF that the ontology is stored in triples as well as the data. Later I will discuss the advantage of this. But now let us see how can we develop a simple ontology.

Let assume we want to store which student visits which university. So we have two type of entities, that have to be represented, the students and the universities. And we have one single relationship between this two, the visit property.
This means we would like to create the following dataset : 

![screen shot 2016-05-20 at 16 45 33](https://cloud.githubusercontent.com/assets/7580884/15431457/500f3f06-1eaa-11e6-95f5-a8b198ce7c2f.png)

In this example John, Bob and Jane are the instances of the Student class, and Harward and Oxford are the instances of the class _University_ class. 


The classes represent the objects to store in the database, and the properties represent the correlation between them. So the instances of the classes will be the subject and the object, and the predicate is the instance of the property. 



To be able to build an RDF based web application the very first step is to design an ontology, that defines how the RDF triples are stored in our system. The definition of such data scheme is inevitable for the formulation of the queries that show us the existing data.

Let us start with how can we design an ontology. 





 The ontology defines how are we allowed to build a triples. Each triple consists of a subject, predicate and object. In the following image you can see an example for a really simple ontology.

![screen shot 2016-05-06 at 17 55 14](https://cloud.githubusercontent.com/assets/7580884/15078475/b8be2078-13b3-11e6-8c1f-99f631d2b8a6.png)



In the ontology definition, we actually create instances of owl:Class and and owl:Property classes. The next step is to define for each instance of the owl:Property class, that what are classes' instances can be the the subject and object in 
the triples where this predicates appear. With the predicate _rdfs:domain_ we denote the class of the subject, and with the _rdfs:range_ the object.
So in our example the property _hasCar_ can appear only in such triples where the subject is an instance of _Person_ class, the object is an instance of _Car_ class. Like this : 

![screen shot 2016-05-06 at 17 57 02](https://cloud.githubusercontent.com/assets/7580884/15078537/f639b78c-13b3-11e6-9636-fcdd062ae085.png)