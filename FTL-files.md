[Back](Program-Startup)

The page-home.ftl calls includes : ```<#include "page.ftl">```

It is important to see what is in the page.ftl :
```
<#import "lib-list.ftl" as l>

<!DOCTYPE html>
<html lang="en">
    <head>
        <#include "head.ftl">
    </head>
    
    <body class="${bodyClasses!}" onload="${bodyOnload!}">
        <#include "identity.ftl">
        <#include "search.ftl" >
        <#include "menu.ftl">

		<#-- VIVO OpenSocial Extension by UCSF -->
		<#if openSocial??>
			<#if openSocial.visible>
            	<div id="gadgets-tools" class="gadgets-gadget-parent"></div>
            </#if>	
		</#if>	
        
        ${body}
        
        <#include "footer.ftl">
    </body>
</html>
```
The whole file  : [identify.ftl](identify-ftl-variable)

* urls.home
* urls.index
* urls.siteAdmin
* urls.logout
* urls.base
* urls.login
* siteTagline - 
* user.loggedIn
* user.hasSiteAdminAccess
* urls.myAccount

Apart of the defined .ftl files, there is one important variable, the ```${body}``` in the middle of the file.
This body String is defined in the [FreemarkerHttpServlet class](FreemarkerHttpServlet-class).

The FreemarkerHttpServlet class extends the VitroHttpServlet and thus the HttpServlet. Let see the ```dogGet``` method:
```java
@Override
	public void doGet( HttpServletRequest request, HttpServletResponse response )
        throws IOException, ServletException {
        
        super.doGet(request,response);   
        VitroRequest vreq = new VitroRequest(request);
        ResponseValues responseValues = null;
    	try {
            // This method does a redirect if the required authorizations are not met, so just return. 
            if (!isAuthorizedToDisplayPage(request, response, requiredActions(vreq))) {
                return;
            }
	        responseValues = processRequest(vreq);			
	        doResponse(vreq, response, responseValues);	 
	        
    	} catch (Throwable e) {

        ....
        }
}
```

This method is responsible for the answer to the pages. The ```processRequest``` is the important method, which is written in the by subclasses. They provide the maps, where the variables in the .ftl files become values. 
However the FreemarkerHttServlet class does not appear in the ```web.xml``` file, but its subclasses do. 

For example the ListPropertyGroupsController extends the FreemarkerHttServlet has only the ```processRequest(VitroRequest vreq)``` defined. 