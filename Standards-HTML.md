

# Doctype

    <!DOCTYPE html>

_Is mandatory to use HTML5 for all projects, unless strictly specified by the client._

# Character Encoding
Is important to specify character encoding

    <meta charset="utf-8">

# Coding Guidelines
* 4 spaces tabs
* all attributes with quote sign (")
* lowercase
* Use semantic markup wisely (p for paragraphs, headers in order h1, h2, etc, <label> for form labels, etc).


# Semantics
Semantically sound code is crucial for Accessibility, SEO, ease of development and maintenance. At the most fundamental level this translates to headers coded in H1...H6 elements (and with them being ordered in sequence), paragraphs wrapped in P, lists in OL or UL, and so on. Use of elements without semantic value, such as the DIV or SPAN, should be at an **absolute minimum**.

## Tables
Tables should only be used for presenting data. The following article discusses how to create semantic, accessible data tables: http://www.usability.com.au/resources/tables.cfm.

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

## Forms
`<label>` should be used for each form element label and `<fieldset>` should be used to group logical sets of form fields. To keep in line with Progressive Enhancement practices, a form submit button should not require JavaScript to fire.

Read more in [Accessible forms using WCAG 2.0](http://usability.com.au/2008/09/accessible-forms-using-wcag-2-0/)

#Commenting
Comments for major sections and modules within HTML should follow this format:

Example:

    <!- ===== START [MODULE NAME] ===== ->    
    <ul>
        <li>Lorem ipsum</li>
        ...
    </ul>
    <!- end [module name] ->

This makes for easier scanning for the beginning of these sections.

## Readability vs Compression
We prefer readability over file-size savings when it comes to maintaining existing files. Plenty of whitespace is encouraged, as well as comments, annotations, etc. Don't worry about file size, is **mandatory to compress assets at the final stages** of projects or when uploading to a staging environment. (Important: Compress, minify, and if possible gzip all assets, html, css, js).