[Back](Design Issues)


So as I mentioned beforehand, we have two sections on the skeletal inventory page. The _Coherent Bone Region_ and the _Single Bones_. Both requires a slightly different interface and type of queries. My approach is to follow the VIVO philosophy and create two faux properties to for the predicate _has_part_, and define the both sections with an extended software ontology. 

The really first thing we need to define in case of a faux property is the corresponding queries. I do not go into the details how can we store a query in triples, because for now its not important.

For _Coherent Bone Regions_ : 

![screen shot 2016-05-09 at 20 13 15](https://cloud.githubusercontent.com/assets/7580884/15123135/81e0328c-1622-11e6-8688-a86f9a66784d.png)

And for _Single Bones_

![screen shot 2016-05-09 at 20 13 06](https://cloud.githubusercontent.com/assets/7580884/15123130/7ff503e4-1622-11e6-8156-49ce8d9cee78.png)


Now the question how does the application works with this data. If I click on the the instance of the skeletal in the skeletal inventory list, then the server loads the page dynamically based on the ontology and based on the software ontology. The query to be performed : 

![screen shot 2016-05-09 at 20 20 56](https://cloud.githubusercontent.com/assets/7580884/15123323/8efdc62c-1623-11e6-8489-4a2e5ad38ec4.png)
