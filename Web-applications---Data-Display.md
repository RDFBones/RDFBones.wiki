
This article is dedicated to the explanations how a web app shows the data through the following toy ontology :  

![screen shot 2016-05-23 at 10 14 45](https://cloud.githubusercontent.com/assets/7580884/15464371/30a17432-20cf-11e6-93cf-f3584105f0bf.png)


### Desing Considerations ###

First of all we have to decide how what page show what kind of data. Our ontology is enough that all kind of data could be shown on one page, but I suggest for now to show it on two pages.

The first page is the main page, which lists the existing people in the system, and the second is the - let us call it - profile page, that display detailed information about an individual person.

![screen shot 2016-05-21 at 07 34 21](https://cloud.githubusercontent.com/assets/7580884/15446607/aaa0c0b2-1f26-11e6-9d73-bbd620e9b990.png)

We have to not the first page is in a sense static, that the the query that loads the data is always the same, but on the profile page we have to always substitute the URI of the individual to the loader query, so that custom data appear.

### Program Logic ###

In the following two article it is explained how the two types of pages are generated. The first article the basics of the web applications is discussed, including templating.

* [Main Page Loading](Main Page Loading)

The second article is extension of the first, by giving a little more details to the Java web servers.

* [Profile Page Loading](Profile Page Loading)

[![left-arrow](https://cloud.githubusercontent.com/assets/7580884/15472888/8fb0d494-20fd-11e6-964e-21291ca0e15a.png)](Web applications and VIVO)