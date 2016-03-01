
To understand the idea behind the dynamic list definition it is necessary it understand how can we display a list of a specific dataset in a conventional way. The following document describes the main steps of generating a page with a specific list.

[Page generation](Page Generation)


As we have seen on the previous article, the page generation consists of the two main parts. The query that gets the data, and template file that displays the data. In the following article I propose an ontology for the dynamic definition of the a query.

[Ontolgy for SPARQL Query](Ontology for SPARQL query)


The next step is to figure out how can we store different interface configurations in triples, so that FTL template could by adjusted by triples either. The challenge is that it should be compliant with the previously explained data structure, so that the by query extracted data could be transmitted to the template engine without any further operation.

[Ontology for Interface Definition](Ontology for Interface Definition)

### Summary ###

So the core idea of a configurable application was explained. These are the advantages.

* The code does not change, so it does not have to be recompiled
* Thus web server does not have to be stopped and restarted
* The application is programmable through the interface
* It is not necessary to have any kind of programming knowledge in (Javascript, Java or in FTL)
* Not just the data but information application parts can be exchanged between different VIVO installations

