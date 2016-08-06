[![](images/leftArrow.png)](VIVO Documentation Main Page)


In the case of RDF Store based web applications the data scheme (ontology) is defined in triples as well as the data. This means in contrast with the relational databases the extension of the data scheme can be done just like adding new data. Moreover it is possible to query the data scheme we can browse the ontology as well.


In our application the most complicated part is the ontology. Right now 786 classes were taken from the FMA ontology. 
These classes model that human skeleton.

**How VIVO works**

VIVO has the peculiarity that it uses for the data display one type of page. There is a possibility to assign custom pages
to the different classes, but the main logic is by each is the same.

In the following the page loader routine is addressed.




 This page, let us call it profile page, display all the information belongs to the individual. The question how do we know which data has to be displayed. 
The answer is from the ontology. Each data instance must be a type of class of the ontology. We know



!!!
Based on the ontology we can build a webpage. 
And based on the ontology we can build entry forms.





 The page generation gets exclusively the
URI of individual, whose page has to 















In VIVO the data is displayed on profile pages. A profile page displays the data of an individual. This is represented in Java with the class _Individual_. 


[interface Individual](https://github.com/vivo-project/Vitro/blob/daae56614674a82a08bb1313fb6baed84d19fb76/webapp/src/edu/cornell/mannlib/vitro/webapp/beans/Individual.java)

This interface is implemented by a the class [IndivididualImpl](https://github.com/vivo-project/Vitro/blob/daae56614674a82a08bb1313fb6baed84d19fb76/webapp/src/edu/cornell/mannlib/vitro/webapp/beans/IndividualImpl.java)

This class's constructor initialises the fields





**Information collected to the individual profile page**



--
[![](images/leftArrow.png)](Web applications and VIVO)
