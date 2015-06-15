[Back](Page-Structure)
[The Whole file](lib-home-pag)

It uses the ```classGroups``` variable. And the ```displayName```.

```
<#macro allClassGroupNames classGroups>
    <#list classGroups as group>
        <#-- Only display populated class groups -->
        <#if (group.individualCount > 0)>
            <li role="listitem"><a href="" title="${group.uri}">${group.displayName?capitalize}</a></li>
        </#if>
    </#list>
</#macro>
```