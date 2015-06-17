[Back](FTL-files)

[[Back to the Web Aplication|Web-application]]


Let start with the ```package edu.cornell.mannlib.vitro.webapp.controller.accounts.user```. 

This package has only one class, which is in the ```web.xml``` with the ```/accounts/*``` url-pattern. This class is the ```UserAccountsUserController```, which extends the ```FreemarkerHttpServlet``` and has the ```protected ResponseValues processRequest(VitroRequest vreq) { ... }``` method. What else is to recognise that this is the only one class, whose name ends with 'Controller'. It uses other classes to build the response.

It has different to constants, which are compared with the ```vreq.getPathInfo()``` in order to perform the appropriate response.

```java
private static final String ACTION_CREATE_PASSWORD = "/createPassword";
	private static final String ACTION_RESET_PASSWORD = "/resetPassword";
	private static final String ACTION_MY_ACCOUNT = "/myAccount";
	private static final String ACTION_FIRST_TIME_EXTERNAL = "/firstTimeExternal";
```

 For example it user the ```UserAccountsMyAccountPage``` class, if the ```/vivo/accounts/myAccount``` arrives.
In the  the variable names and the corresponding .ftl file is defined. This variable called in the .ftl files as ```urls.myAccount```.

In the ```FreemarkerHttpServlet``` class it is defined in the following was:

```map.put("urls", buildRequestUrls(vreq));```

```
private Map<String, Object> buildRequestUrls(VitroRequest vreq) {
        Map<String, Object> requestUrls = new HashMap<String, Object>();
        ...
        requestUrls.put("myAccount", UrlBuilder.getUrl("/accounts/myAccount"));
        ...
        return requestUrls;
    }
```

Let's go back to the ```UserAccountUserController``` class. So if ```/vivo/accounts/myAccount``` request arrives
then based on the above mentioned constants, the ```UserAccountsMyAccountPage``` class is called, where the ftl file and its variables are defined.

```java
	private static final String PARAMETER_SUBMIT = "submitMyAccount";
	private static final String PARAMETER_EMAIL_ADDRESS = "emailAddress";
	private static final String PARAMETER_FIRST_NAME = "firstName";
	private static final String PARAMETER_LAST_NAME = "lastName";
	private static final String PARAMETER_PROXY_URI = "proxyUri";

	private static final String ERROR_NO_EMAIL = "errorEmailIsEmpty";
	private static final String ERROR_EMAIL_IN_USE = "errorEmailInUse";
	private static final String ERROR_EMAIL_INVALID_FORMAT = "errorEmailInvalidFormat";
	private static final String ERROR_NO_FIRST_NAME = "errorFirstNameIsEmpty";
	private static final String ERROR_NO_LAST_NAME = "errorLastNameIsEmpty";

	private static final String TEMPLATE_NAME = "userAccounts-myAccount.ftl";

	private static final String PROPERTY_PROFILE_TYPES = "proxy.eligibleTypeList";
```
The the object returned by this class:

```java
return new TemplateResponseValues(TEMPLATE_NAME, body);
```

Where `body` is 
`Map<String, Object> body = new HashMap<String, Object>();`

which is filled with the above mentioned parameters. And it is really important that, the ```TemplateResponseValues``` class constructor gets as first parameter the name of the .ftl files

Afterwards this ```TemplateResponseValues``` object is passed to the ```FreemarkerHttpServlet``` class, which runs the following method :

```java
protected void doTemplate(VitroRequest vreq, HttpServletResponse response, 
            ResponseValues values) throws TemplateProcessingException {
     
        Map<String, Object> templateDataModel = new HashMap<String, Object>();        
        templateDataModel.putAll(getPageTemplateValues(vreq));

        // Add the values that we got from the subcontroller processRequest() method, and merge to the template.
        // Subcontroller values (for example, for page title) will override what's already been set at the page
        // level.
        templateDataModel.putAll(values.getMap());
        
        // If a body template is specified, merge it with the template data model.
        String bodyString;
        String bodyTemplate = values.getTemplateName();        
        if (bodyTemplate != null) {
            // Tell the template and any directives it uses that we're processing a body template.
            templateDataModel.put("templateType", BODY_TEMPLATE_TYPE);
            bodyString = processTemplateToString(bodyTemplate, templateDataModel, vreq); 
        } else {
            // The subcontroller has not defined a body template. All markup for the page 
            // is specified in the main page template.
            bodyString = "";
        }
        templateDataModel.put("body", bodyString);
        
        // Tell the template and any directives it uses that we're processing a page template.
        templateDataModel.put("templateType", PAGE_TEMPLATE_TYPE);  
        
        writePage(templateDataModel, vreq, response, values.getStatusCode(), values);       
    }
```

Which content is not specially important for us, but good to see, how the Template is sent.