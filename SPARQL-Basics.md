In the article for the ontology basics the following dataset were illustrated 

![screen shot 2016-05-20 at 20 39 30](https://cloud.githubusercontent.com/assets/7580884/15438133/f81d497a-1eca-11e6-9e16-756b3b27789d.png)
Since everything is stored through subject, predicate and object, the query can be formulated as well through this pattern.
Let assume that we want to ask the database, which students visit the university, Harward. 

```SPARQL
SELECT ?student
WHERE {
?student  visits   Harward .
}
````

This query is really simple, because it contains only one triple. The triples has two constant, the predicate and the object, and one variable. Formulated with words, the query means, return all subjects (?student) that appear in a triple 
whose predicate is visits and the object is Harward. 


[![left-arrow](https://cloud.githubusercontent.com/assets/7580884/15472888/8fb0d494-20fd-11e6-964e-21291ca0e15a.png)](Semantic Web Basics)