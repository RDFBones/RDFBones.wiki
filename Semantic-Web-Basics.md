[Back](Home)

As I already denoted our application uses an so called RDF-Store. RDF is the abbreviation for Resource Description Framework. The speciality of an RDF-Store that every piece of information is stored by means of so called triples. The triples are build from subject predicate and object. 

![screen shot 2016-05-20 at 20 15 45](https://cloud.githubusercontent.com/assets/7580884/15437491/ae8a7a88-1ec7-11e6-8e1a-9f33dbd0fb92.png)

[Ontology Basics](Ontology Basics)

### Ontology Basics ###

If an application has to be built, we should not just randomly put triples to the database. We need data scheme, in the RDF world it is called ontology. An ontology mostly contains the definition of classes and properties. The interesting by RDF that the ontology is stored in triples as well as the data. 

Let assume we want to store which student visits which university. This problems requires two classes, the University and the Student, to represent both entity, and a property visit that allows the definition of their connections. If these classes and property is defined, we can create new information by adding new instances to the classes and connect these instances with the admissible predicate. But let us see at first how do we define an ontology for this simple problem : 

![screen shot 2016-05-20 at 19 49 00](https://cloud.githubusercontent.com/assets/7580884/15436803/ec7afee8-1ec3-11e6-9331-570f26c8ef76.png)

We have to note that the _owl:Class_ and _owl:Property_ nodes are predefined and they are used to define the classes and properties of the ontology. As we can see creating a class means, the triples is formed where the subject is the new class, the predicate is the _rdf:type_ and the subject is the _owl:Class_. The situation for properties, is the same just with the instances are connected to the owl:Property class.
Moreover about the predicate we have to define what kind of instances can it connect, so what kind of subject. This can be expressed by the _rdfs:domain_ and _rdfs:range_ predicates. The rdfs:domain predicate points to the class, whose instances will be the subject, and the rdfs:range points to the classes, whose instance will the object of the triple formed by the predicate. So our definition means that we can build only triples where the subject is the instance of the _Student_ class, the predicate is the _visit_ and the object is the instance of _Universities_.


![screen shot 2016-05-20 at 20 39 30](https://cloud.githubusercontent.com/assets/7580884/15438133/f81d497a-1eca-11e6-9e16-756b3b27789d.png)

In this example John, Bob and Jane are the instances of the Student class, and Harward and Oxford are the instances of the class _University_ class. 
