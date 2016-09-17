### Modules in VIVO framework ###

[File Store](File Store)


### Extensions ###

The main goal of our application is the extensibility. Under extensibility we mean the possibility to extend the data structure and interface without writing code. As RDF triple store stores the ontology and the data both in triples it is possible. The following document contains a small example for enabling extensible web applications.

[Restriction Based Interface](Restriction Based Interface)



### Software Ontology ###

VIVO offers a so called display ontology, that allows the users, developer to customise the page by means of RDF triples. It is really useful unfortunately it can be used only to task with a restricted complexity.


VIVO offers a so called display ontology, that allows the users, developer to customise the page by means of RDF triples. The idea is that a lot of page in VIVO is not loaded solely based on Java classes and template files, but as well based on RDF data. This is done by querying the display dataset at each page, in order to get to know how exactly the page has to be loaded. However the current display ontology of VIVO is quite limited and thus it is not possible to model the majority of our problems. So one of our main challenges is to extend this software ontology so that more complex pages can be developed without coding. In the following document the approach is explained through examples.


### General Libraries for Semantic Web Based Application ###

Building a web application is a complex tedious task. Therefore the developers are always aiming to build libraries that make the development more clearer and faster. By the programming of the web application there are two main tasks. Firstly is to display the existing data, by converting the queried raw data into web pages, secondly is convert the user interactions with the interface into the appropriate data operations, such as adding, modifying and deleting triples.

So the two main group of the documentation : 

* [Data Display](Data Display)
* [Data Input](Data Input)


### Skeletal Inventory ###

The documentation is divided into two parts. The first part is the technical documentation that discusses the underlying ontology and briefly the main elements of the code. In turn the second part acts as user guide, thus provides a detailed description how to use interface.

* [Technical Documentation](Technical Documentation Skeletal Inventories)
* [User Guide](User Guide Skeletal Inventories)

[![](images/rightArrow.png)](Skeletal Inventory Specification)
 

### Investigations ###

[![](images/rightArrow.png)](Investigation Specification)

---

[![](images/leftArrow.png)](Home)
