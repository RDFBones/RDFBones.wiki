This page contains the documentation of the software, in particular the front end.


### Tables ###

The tables has the following initial structure : 

![screen shot 2016-05-16 at 15 49 53](https://cloud.githubusercontent.com/assets/7580884/15291391/df399d0a-1b7d-11e6-9c26-be4cd822b583.png)

At the beginning before that data is loaded through AJAX, we have to place loading gif to the table that let the user know that data arrives. In the case of the tables the data container do not have a specific height, so we need to define default size for the table UI waiting gif. The idea is to create a TableUI.js that accesses the UI.js that offers only a 


### Table view task ###

It can happen that a table contains images or anything that has can have various height. The task is make the table extensible so that the text and action image cells remain always  vertically centered.


### Styling in RDF Bones ###

The most frequent elements of the page are the tables. The rows of the tables can contain different elements such as simple text divs, images and buttons. These have to be organised properly.

Let start with an example where we want to display text, image and a button.

 