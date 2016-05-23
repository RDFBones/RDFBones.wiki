[Back](Design Issues)

Mostly the goal of the databases that they provide access to data. However they has to be driven by a web application that provide an interface. The interface normally allows to discover the existing and create new data.

At first the designers has to figure what purposes the application wants to serve to be able to data scheme. Then we the application the consist of pages. The pages have different templates and they show different kind of data. 

![screen shot 2016-05-06 at 21 39 12](https://cloud.githubusercontent.com/assets/7580884/15084320/fea4f3ae-13d2-11e6-83cf-dbfb13c91f6f.png)

Let me illustrate the process on an example ontology:

![screen shot 2016-05-06 at 21 01 57](https://cloud.githubusercontent.com/assets/7580884/15083490/ce1357da-13cd-11e6-9838-0453c32f8835.png)

### Static Case ###

Let us discuss principally how can we display information about people. The following image shows a list, from where the user can select which person's information has to be displayed. It is enough to know that if we click on the list, the uri of person is sent with the command the person profile page. 

![screen shot 2016-05-06 at 22 20 10](https://cloud.githubusercontent.com/assets/7580884/15085141/bd71508e-13d8-11e6-996e-d1ab149e4df5.png)

Then the server searches for the appropriate selector class, which defines the queries where the individualUri come from the request has to be substituted. 

![screen shot 2016-05-06 at 22 24 18](https://cloud.githubusercontent.com/assets/7580884/15085235/4fc1c8e2-13d9-11e6-8b6b-01f677e2a9b8.png)


