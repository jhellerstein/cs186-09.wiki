<!-- Name: PageTemplates -->
<!-- Version: 1 -->
<!-- Last-Modified: 2009/01/16 23:31:14 -->
<!-- Author: trac -->
= Wiki Page Templates = 

  _(since [0.11](http://trac.edgewall.org/milestone/0.11))_

The default content for a new wiki page can be chosen from a list of page templates. 

That list is made up from all the existing wiki pages having a name starting with _PageTemplates/_.
The initial content of a new page will simply be the content of the chosen template page, or a blank page if the special _(blank page)_ entry is selected. When there's actually no wiki pages matching that prefix, the initial content will always be the blank page and the list selector will not be shown (i.e. this matches the behavior we had up to now).

To create a new template, simply create a new page having a name starting with _PageTemplates/_.

(Hint: one could even create a _PageTemplates/Template_ for facilitating the creation of new templates!)

Available templates:
[[TitleIndex(PageTemplates/)]]

----
See also: TracWiki