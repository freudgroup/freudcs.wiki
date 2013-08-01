h2. Semantics

Semantically sound code is crucial for Accessibility, SEO, ease of development and maintenance. At the most fundamental level this translates to headers coded in H1...H6 elements (and with them being ordered in sequence), paragraphs wrapped in P, lists in OL or UL, and so on. Use of elements without semantic value, such as the DIV or SPAN, should be at an absolute minimum.

h3. Tables

Tables should only be used for presenting data. The following article discusses how to create semantic, accessible data tables:[http://www.usability.com.au/resources/tables.cfm].

h3. Forms

(The quick and dirty description.) As with all other HTML elements, forms should be structured with semantics in mind. As such, at a minimum <label> should be used for each form element label and <fieldset> should be used to group logical sets of form fields. To keep in line with Progressive Enhancement practices, a form submit button should not require JavaScript to fire.

h2. Commenting

Comments for major sections and modules within HTML should follow this format:

Example:


{code:html}
    <!- ===== START [MODULE NAME] ===== ->    
    <ul>
        <li>Lorem ipsum</li>
        ...
    </ul>
    <!- end [module name] -> 
{code}


This makes for easier scanning for the beginning of these sections.


h3. Readability vs Compression

We prefer readability over file-size savings when it comes to maintaining existing files. Plenty of whitespace is encouraged, as well as comments, annotations, etc. Don't worry about file size, is mandatory to compress assets at the final stages of projects or when uploading to a staging environment. (Important: Compress, minify, and if possible gzip all assets, html, css, js).

h3. Doctype

The doctype for html5 is as simple as

{code:html}
<!DOCTYPE html>
{code}

_Is mandatory to use HTML5 for all projects, unless strictly specified by the client._

h3. Character Encoding

Is important to specify character encoding

{code:html}
<meta charset="utf-8">
{code}

h3. Coding Guidelines

This is how to write html markup. 4 spaces tabs. all attributes with quote sign ("). Lowercase. Use semantic markup wisely (p for paragraphs, headers in order h1, h2, etc, <label> for form labels, etc).

{code:html}
<table summary="This is a chart of year-end returns for 2005.">
    <thead>
        <tr>
            <th scope="col">Table header 1</th>
            <th scope="col">Table header 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Table data 1</td>
            <td>Table data 2</td>
        </tr>
    </tbody>
</table>
{code}