
The only difference between the main page, and the profile page, is that the profile page gets an input parameter. So the task of the page generator class in Java is to substitute the incoming parameter to the query. In particular into three query, since the we store three type of information to the person : 

![screen shot 2016-05-23 at 10 14 45](https://cloud.githubusercontent.com/assets/7580884/15464371/30a17432-20cf-11e6-93cf-f3584105f0bf.png)


As it was written in the previous article, clicking on a person in the main page list, the following HTTP request is sent to the server : 

![screen shot 2016-05-23 at 10 23 00](https://cloud.githubusercontent.com/assets/7580884/15464559/5f6099a0-20d0-11e6-9831-5bbe779f2f56.png)


The the server looks the URL in the _web.xml_ file to know which class has to be called. 










 