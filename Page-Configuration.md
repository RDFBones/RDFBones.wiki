[Back](Design Issues)


VIVO`s profile pages show the information of an instance grouped by predicates. In the default case VIVO checks the type of the instance to show, and lists all the properties whose domain class is the superclass of this instance. To each found property we create container. The container serves two purpose. First is to provide a button, which redirects us to an entry form that allows us to upload new individuals. The second is to display the data connected to the instance with the predicate.

But mostly we do not need all the information about a certain instances, and we want to have pages that show specific information about one of the chosen instance. 

### Example ###

On the skeletal inventory page the bones are listed. On a table we do not show each information about them.
Let assume we want to show only the label and the description of it in the table. 

![screen shot 2016-05-08 at 23 41 43](https://cloud.githubusercontent.com/assets/7580884/15100601/738340c8-1576-11e6-9166-21ba35c2d34b.png)

But we would like to offer another page that displays above the label and description the images, systemic parts and the tokens.

![screen shot 2016-05-08 at 23 58 01](https://cloud.githubusercontent.com/assets/7580884/15100665/b781cda6-1578-11e6-9904-d222d6f93444.png)

Now the question is how can I configure that an editor page shows and allows the editing of further information of the list.
