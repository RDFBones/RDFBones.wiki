### RDF Basics ###

### Semantic Web based applications ###

The articles of this section introduces how can a web application on the top RDF Store build. Moreover it will be discussed how VIVO solves certain problems, and I point out the possibilities for improvements.
The following article discusses generally semantic web based applications :
 
[Semantic Web based web applications](Semantic Web based web applications)

The next topic is the software structure of VIVO. I explain how VIVO utilises the semantic web technologies to build an extensible web application.

[Semantic Web based applications by VIVO - Data Display](VIVO Structure)

This article provides information about how the data can be added by custom entry forms.

[Semantic Web based applications by VIVO - Data Input](VIVO Data Input)

### Master Thesis Proposal ###

Right now I assume that page lists stays the same. Now I concentrate on the definition of the profile pages.
Software ontology that replaces the custom view form. 
In the following I discuss the Skeletal Inventory use case and through this example I introduce how the operations
on the interface could modelled by triples.

[Software ontology for Skeletal Inventory I](Software Ontology I.)

[Software ontology for Skeletal Inventory II](Software Ontology II.)

[Software ontology for Skeletal Inventory III](Software Ontology III.)

[Software ontology for Skeletal Inventory IV](Software Ontology IV.)

The editing based on the example of skeletal inventory. And more flexible information display with floating pages.

[Editing](Software Ontology II.)


Then comes the custom entry form definition that defines the manner how we can create new triples.
After through the Token ontology I define new classes for data addition mechanism.

There are two different types of pages in VIVO are the profile pages and instance browsers. The instance browser displays individuals from the same class, or at least with common superclass. These list do not display large amount information about the instances but as many that you can identify the desired instance, and click on it to display its profile page.
The profile page is the one that displays more information about instances and allows editing of the data as well.

### Software Ontology ###

The main purpose of our web application is to operate with research data. This incorporates the displaying and the editing of the data. By the display we have to perform certain queries and display it on the interface. By the edition we have to design UI elements that the user can perform the desired operation and the client sends the appropriate commands to the server.

A web application contains a lot of pages with different queries. Currently in VIVO the queries and UI elements are hard coded into Java classes and template files. Therefore if we want to develop the software we have to have knowledge of these programming languages. The goal of the software ontology is to enable the user to define the problem on higher level logic.

The master thesis incorporates the design of a large web application library for displaying semantic web based data. During the master thesis a specification of the different problems, and the application adapts to the ontology pattern.

* [Modelling of page list](Modelling of page list)
* [Skeletal Inventory Page Specification and Modelling](Skeletal Inventory Page Specification and Modelling)

* Modelling of the token interface

[Page Configuration](Page Configuration)

[Ontology and Configuration](Diskreta - Ontology and Configuration)


[Extension for Skeletal Inventories](Extension for Skeletal Inventories)

