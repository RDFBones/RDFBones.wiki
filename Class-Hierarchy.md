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

So it is really important that, the ```TemplateResponseValues``` class constructor gets as first parameter the name of the .ftl files