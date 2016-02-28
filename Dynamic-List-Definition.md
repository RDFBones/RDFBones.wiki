
To understand the idea behind the dynamic list definition it is necessary it understand how can we display a list of a specific dataset statically. The following document describes the main steps of generating a page with a specific list.

[Page generation](Page Generation)

I mean under static definition, that the programmer is needed to change the Java cone and the FTL template file in case new requirements. But the approach I propose, allows to configure the web application based on RDF triples. This practise has several advantage

* The code does not change, so it does not have to be recompiled
* Thus web server does not have to be stopped and restarted
* The application is programmable through the interface
* It is not necessary to have any kind of programming knowledge in (Javascript, Java or in FTL)
* The page configuration triples can be exchanged between institutes

