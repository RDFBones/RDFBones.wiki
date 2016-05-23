
This article is dedicated to the explanations how a web app shows the data through the following toy ontology :  

![screen shot 2016-05-06 at 21 01 57](https://cloud.githubusercontent.com/assets/7580884/15083490/ce1357da-13cd-11e6-9838-0453c32f8835.png)

### Desing Considerations ###

First of all we have to decide how what page show what kind of data. Our ontology is enough that all kind of data could be shown on one page, but I suggest for now to show it on two pages.

The first page is the main page, which lists the existing people in the system, and the second is the - let us call it - profile page, that display detailed information about an individual person.

![screen shot 2016-05-21 at 07 34 21](https://cloud.githubusercontent.com/assets/7580884/15446607/aaa0c0b2-1f26-11e6-9d73-bbd620e9b990.png)

We have to not the first page is in a sense static, that the the query that loads the data is always the same, but on the profile page we have to always substitute the URI of the individual to the loader query, so that custom data appear.

### Program Logic ###

The task of the program is to convert data from the database into a web page. The following two article, explains the two possibility for the page load.

* [Conventional Page Load with Template Files](Conventional Page Load with Template Files)
* [AJAX Based Page Load](Ajax Based Page Load)


[Back to Web applications and VIVO](Web applications and VIVO)