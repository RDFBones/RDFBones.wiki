
The simplest way to add data to the database is the to create forms, whose submission creates an HTTP request. 
The main elements of a form in HTML : 


```HTML
<form id="myForm"  action="http://myApplication.com/dataHandler/" method="post">
   Here comes the different inputs
</form>
````

Here I would like to emphasise the action parameter of the form. The URL in the action parameter is the address where the form data will be sent if the submit button is clicked. The submit button is an input type as well : 

```HTML
<form id="myForm"  action="http://myApplication.com/dataHandler/">

     <div> Text on the T-Shirt</div>
     <input type = "text" name="tshirtText" class="inline">
     <br/>
     <select name="size">
		<option value = "S"> S </option>
		<option value = "M"> M </option>
		<option value = "L"> L </option>
		<option value = "XL"> XL </option>
		<option value = "XXL"> XXL </option>
     </select>
     <br/>
     <input type = "submit"   value = "Done">
</form>
````
Then we get following form. 

![screen shot 2016-05-24 at 16 11 55](https://cloud.githubusercontent.com/assets/7580884/15507061/4f54c14e-21ca-11e6-9b8e-21bd26fe5250.png)


After the submission the following HTTP request is sent to the server : 

![screen shot 2016-05-24 at 16 23 05](https://cloud.githubusercontent.com/assets/7580884/15507418/d00d78d4-21cb-11e6-91c6-595a8020cbcd.png)

Then the task of the server is get the values from the request, and perform the necessary operations. In Java a possible interpretation of the request : 

```JAVA
@Override
protected void doGet(HttpServletRequest request,
	HttpServletResponse response) throws ServletException, IOException {
	
        String thshirtText = request.getParameter("thshirtText");
        String size = request.getParemeter("size");
        TShirtOrder order = new TShirtOrder(tshirtText, size)
}
```
---

[![](images/leftArrow.png)](Web applications and VIVO)