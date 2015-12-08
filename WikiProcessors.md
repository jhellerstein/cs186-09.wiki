<!-- Name: WikiProcessors -->
<!-- Version: 1 -->
<!-- Last-Modified: 2009/01/16 23:31:14 -->
<!-- Author: trac -->
# Wiki Processors

Processors are WikiMacros designed to provide alternative markup formats for the [TracWiki Wiki engine]. Processors can be thought of as _macro functions to process user-edited text_. 

The Wiki engine uses processors to allow using [Restructured Text](/wiki:WikiRestructuredText/), [raw HTML](/wiki:WikiHtml/) and [textile](http://www.textism.com/tools/textile/) in any Wiki text throughout Trac.


## Using Processors

To use a processor on a block of text, use a Wiki code block, selecting a processor by name using _shebang notation_ (#!), familiar to most UNIX users from scripts.

*Example 1* (_inserting raw HTML in a wiki text_):


    #!html
    <pre class="wiki">{{{
    #!html
    &lt;h1 style="color: orange"&gt;This is raw HTML&lt;/h1&gt;</pre>
}}}

*Results in:*

    #!html
    <h1 style="color: orange">This is raw HTML</h1>

Note that since 0.11, such blocks of HTML have to be self-contained, i.e. you can't start an HTML element in one block and close it later in a second block. Use div or span processors for achieving similar effect (see WikiHtml).

----

*Example 2* (_inserting Restructured Text in wiki text_):


    #!html
    <pre class="wiki">{{{
    #!rst
    A header
    --------
    This is some **text** with a footnote [*]_.
    
    .. [*] This is the footnote.</pre>
}}}

*Results in:*

    #!rst
    A header
    --------
    This is some **text** with a footnote [*]_.
    
    .. [*] This is the footnote.
----
*Example 3* (_inserting a block of C source code in wiki text_):


    #!html
    <pre class="wiki">{{{
    #!c
    int main(int argc, char *argv[])
    {
      printf("Hello World\n");
      return 0;
    }</pre>
}}}

*Results in:*

    #!c
    int main(int argc, char *argv[])
    {
      printf("Hello World\n");
      return 0;
    }

----

## Available Processors
The following processors are included in the Trac distribution:
 * *html* -- Insert custom HTML in a wiki page. See WikiHtml.
 * *div* -- Wrap an arbitrary Wiki content in a <div> element (_since 0.11_). See WikiHtml.
 * *span* -- Wrap an arbitrary Wiki content in a <span> element (_since 0.11_). See also WikiHtml.
 * *rst* -- Trac support for Restructured Text. See WikiRestructuredText.
 * *textile* -- Supported if [Textile](http://cheeseshop.python.org/pypi/textile) is installed. See [a Textile reference](http://www.textism.com/tools/textile/).
 * *comment* -- Do not process the text in this section (i.e. contents exist only in the plain text - not in the rendered page).

### Code Highlighting Support
Trac includes processors to provide inline [syntax highlighting](/wiki:TracSyntaxColoring/) for the following languages:
 * *c* -- C
 * *cpp* -- C++
 * *python* -- Python
 * *perl* -- Perl
 * *ruby* -- Ruby
 * *php* -- PHP
 * *asp* -- ASP
 * *java* -- Java
 * *js* -- Javascript
 * *sql* -- SQL
 * *xml* -- XML
 * *sh* -- Bourne/Bash shell

*Note:* _Trac relies on external software packages for syntax coloring. See TracSyntaxColoring for more info._

By using the MIME type as processor, it is possible to syntax-highlight the same languages that are supported when browsing source code. For example, you can write:

    {{{
    #!text/html
    <h1>text</h1>
}}}

The result will be syntax highlighted HTML code:

    #!text/html
    <h1>text</h1>

The same is valid for all other mime types supported.


For more processor macros developed and/or contributed by users, visit: 
 * [trac:ProcessorBazaar]
 * [trac:MacroBazaar]
 * [th:WikiStart Trac Hacks] community site


## Advanced Topics: Developing Processor Macros
Developing processors is no different from Wiki macros. In fact they work the same way, only the usage syntax differs. See WikiMacros for more information.


----
See also: WikiMacros, WikiHtml, WikiRestructuredText, TracSyntaxColoring, WikiFormatting, TracGuide