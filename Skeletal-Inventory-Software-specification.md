### Feedback to current the specification ###

Generally I understand what is meant, but the it took long time to understand how the software should really realise it. In the following I go step by step and explain my interpretation, and suggest method how the graph could be improved.

Let us start with the following part of the chart: 

[[images/skeletalInventory/original1.png | width=600px ]]]


The first problem is in the black box. Right now I can understand what you meant, but we should denote that there is a list, whose elements are coming from the result of the query written in the box.  It is from the software point of view important because this query has to be performed during the page load.

The next that this black box, according to the Flow Chart Legend, means that the user creates a new triple, and the other triples are created by the software. This is not way how a web application works, because the user can just interacts with the software and this interaction may trigger an HTTP request, that ask the server to store the triples. So the model that a subset of the triples is created by user, and a subset is not really appropriate.

In the following list I enumerate the most important issues we have to consider in a web application:  

1. **We have to at first what kind of elements do we have on the page**
1. **How were they generated**
1. **What kind of actions do these elements generate**
1. **How the generated requests are processes by the server**
 

Using these four steps I translated the first part of your chart to a more clear version. Moreover I replaced the textual representation of the queries and triples to the graphical ones. They are self explanatory, but what the colors stand for you can read [here](RDF Triple Operation Legend)

[[images/skeletalInventory/new1.png]]


To be able define clearly what a webpage should do, it is necessary to be aware of the main elements and processes of the page. So to accelerate the specifications in the future I try to explain how it should work.


The most important is not divide the chart so that _process initiated by the software_ and _process initiated by the user_, because it not so practical.

At first I would like to discuss to following part of the chart :  




As you explained on the Flow Chart Legend, the black boxes represent the actions initiated by the user, and the red boxes represents the process initiated by the software. I understand that in this case the intuition behind it, that the among the created triples the only one is the 

````
"SkeletalRegion"   rdf:type   ?SkeletalRegion
````
that is dependent on user actions, and the other three are not. But I think this is not the right way to model the software functionality.

In the following I try to translate your chart to the language of the web application. To this the first is define what are the most fundamental units of the application: 

1. **We have to at first what kind of elements do we have on the page**
1. **How were they generated**
1. **What kind of actions do these elements generate**
1. **How the generated requests are processes by the server**

So software the structure with these four steps look like this:




[RDF Triple Operation Legend](RDF Triple Operation Legend)

Please just assume that the page "knows" the URI of the skeletal inventory, whose page are we on, and we can program the GUI that it sends together with the selected _Skeletal Region_








The specification of a page consist of the main parts. The first to define what should we display on the page, and the second is how the page communicates with the server. These two parts are of course not really independent because both are the definition of the HTML elements of the page. 


The first task is to generate elements that lets us select what skeletal region do we want to add. The skeletal regions are stored in a form a tree structure. T