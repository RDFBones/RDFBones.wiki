
The only difference between the main page, and the profile page, is that the profile page gets an input parameter. So the task of the page generator class in Java is to substitute the incoming parameter to the query. In particular into three query, since the we store three type of information to the person : 

![screen shot 2016-05-23 at 10 14 45](https://cloud.githubusercontent.com/assets/7580884/15464371/30a17432-20cf-11e6-93cf-f3584105f0bf.png)


As it was written in the previous article, clicking on a person in the main page list, the following HTTP request is sent to the server : 

![screen shot 2016-05-23 at 10 23 00](https://cloud.githubusercontent.com/assets/7580884/15464559/5f6099a0-20d0-11e6-9831-5bbe779f2f56.png)

The the server looks the URL in the _web.xml_ file to know which class has to be called. This file contains the mapping between the the URL-s and the controller classes : 

![screen shot 2016-05-23 at 10 28 03](https://cloud.githubusercontent.com/assets/7580884/15465305/362f2dea-20d4-11e6-9511-ba69a9c828da.png)

And as we have seen in the previous article the URL patters are set to the template files. And the task of the profile page loading consist of two parts. The first is to program the link with the appropriate URL and parameter (as it was written in the [main page load], and the second is to write the class with the queries and template files that loads the page. Now I do not go into the details how do we show the profile page, because it does not contain a lot new information. I just show a simplified image of the routine of the profile page generator class : 

![screen shot 2016-05-23 at 10 52 11](https://cloud.githubusercontent.com/assets/7580884/15465362/6cf5aa5c-20d4-11e6-8b20-8ce62885835a.png)


[![left-arrow](https://cloud.githubusercontent.com/assets/7580884/15472888/8fb0d494-20fd-11e6-964e-21291ca0e15a.png)](Web applications   Data Display)