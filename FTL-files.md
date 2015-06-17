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