# A network application for managing research data in biological anthropology

This documentation covers a web application for standardised data collection in biological anthropology. It implements an [RDF ontology](https://github.com/RDFBones/RDFBones-O/wiki), specifying a digital standard for such data. Both ontology and application are being developed until the end of 2016 and documentation will gradually grow over this period.

You can find a more detailed description on the [project website](http://www.uniklinik-freiburg.de/anthropology/research/osteologic-database-project.html).

## Wiki structure ###

The first part introduces the basics of Semantic Web and Resource Description Framework(RDF). I will discuss how can we define data structures, how do we create new data and how can these data be queried. 

[Semantic Web Basics](Semantic Web Basics)

The second section is dedicated to the topic web application. This incorporates how can build web pages that allow the users to browse, add and edit data, and how the server can has to be programmed accordingly. 

[Web application basics](Web application basics) 

The second part introduces the structure of the chosen framework, the VIVO. VIVO is an open source Java based application developed initially by the Cornell University in the United States. The application is build on Jena Triple store and uses extensively the semantic web structure. It offer a lot of useful features for convenient extension. The following document explains the most important parts of VIVO : 

[VIVO Structure](VIVO Structure)


VIVO offers a so called display ontology, that allows the users, developer to customise the page by means of RDF triples. The idea is that a lot of page in VIVO is not loaded solely based on Java classes and template files, but as well based on RDF data. This is done by querying the display dataset at each page, in order to get to know how exactly the page has to be loaded. However the current display ontology of VIVO is quite limited and thus it is not possible to model the majority of our problems. So one of our main challenges is to extend this software ontology so that more complex pages can be developed without coding. In the following document the approach is explained through examples.

[Software Ontology](Software Ontology)



