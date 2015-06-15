[Back](Page-Structure)

[The Whole file](lib-home-pag)

It uses the ```classGroups``` variable. And the .

The macros in the file

```<#macro allClassGroupNames classGroups>```
It creates a list from the classGroups based on the ```classGroups.displayName``` 


```<#macro facultyMbrHtml>```
Related to homePageUtils.js. Used by AJAX call.

```<#macro facultyMemberCount classGroups>```
Js related. Counts.

```<#macro allClassGroups classGroups>```
Magic

```<#macro researchClasses classGroups=vClassGroups>```
The output is based on the classGroupUri. Checks if contains "AcademicArticle", "Book", "Chapter" ...
Returns an html list.