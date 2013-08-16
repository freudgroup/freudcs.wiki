# Commenting
Each CSS file should begin with a brief description of its purpose in the format shown below.

The description should be followed by a Table of Contents that lists the major sections of the file.

    /* ------------------------ */
    /* ---- GLOBAL STYLING ---- */
    /* ------------------------ *
     
    ** <Client Name>
    *   <Project Name>
     
    ** TOC 
        1. CSS Reset
        2. General
        3. Header
        4. Footer
        5. Content */

Major sections within a file should be commented in the following format. Two lines should separate the end of one section and the comment header for the next.

    /* 1. MASTHEAD
    ------------------------------------------------ */
    #masthead {
        width: 960px;
    }
     
    #nav {
        width: 700px;
        margin-top: 20px;
    }
    
    
    /* 2. FOOTER
    ------------------------------------------------ */
    #footer {
        background: #ccc;
    }

A major section should be commented in the following format:

    /* ::::: Section Name ::::: */

# Semantics
* Always use meaningful class names, semantically related and not associated with the properties.
* Try to avoid using #IDs, you can always put a class equal to the ID.
* Use either camelCase or dash-separated, **but choose one and only one throughout the entire project**, we PREFER the use of dash-separated.

***

    .news-feed {
        font: italic bold 12px/30px Georgia, serif;
    }

# Rule Format
* Each rule should be formatted as shown below with a space before the opening curly brace
* Each property and value pair on its own line
* 4 spaces to indent each property and value pair
* A space after the colon
* A semi-colon after all declarations
* The closing curly brace flush-left
* Rules should be separated by an empty line (rather than butting up against each other).

***

    #content {
        width: 600px;
        border: 2px solid #9c0000;
        background-color: #eee;
    }

    #footer {
        color: #fff;
        padding: 15px 20px;
        background: #666;
    }

# Miscellaneous
HTML element names should be in all lowercase. For example:

    ul {
        border: 1px solid #ccc;
    }

Instead of:

    UL {
        border: 1px solid #ccc;
    }

* Use hex color values instead of color names, i.e. #fff instead of white.
* Hex values should be expressed in all lowercase as shown in the example above.
* Use shorthand notation whenever possible.

***

    ul {
        margin: 0 10px;
    }

Instead of:

    ul {
        margin: 0 10px 0 10px;
    }

# Reset
Eric Meyer's CSS Reset should be placed at the beginning of a project's global style sheet. Be sure to use the latest version posted at http://meyerweb.com/eric/tools/css/reset/. A developer can use his/her discretion to truncate the reset if the project doesn't require all of the rules. For instance, if you are certain the project won't ever have applet or table elements, those rules could be removed.

# IE
Due to browser differences, it is sometimes necessary to provide different CSS to IE. The most future-proof way to do this is to have an IE-only CSS file or files, as is appropriate.

Developers should use the /* @see ie.css */ notation in the non-IE CSS file to note each instance where a companion declaration exists in ie.css.

Example:

    #content {
        float: right;
        width: 450px; /\* @see ie.css \*/ 
        padding-top: 5px;
    }

## CSS Hacks
Always use conditional comments to include ie.css stylesheets

    <!-[if IE]> According to the conditional comment this is IE<br /> <![endif]-> 
     
    <!-[if IE 6]> According to the conditional comment this is IE 6<br /> <![endif]-> 
     
    <!-[if IE 7]> According to the conditional comment this is IE 7<br /> <![endif]-> 
     
    <!-[if IE 8]> According to the conditional comment this is IE 8<br /> <![endif]-> 
     
    <!-[if IE 9]> According to the conditional comment this is IE 9<br /> <![endif]-> 
     
    <!-[if gte IE 8]> According to the conditional comment this is IE 8 or higher<br /> <![endif]-> 
     
    <!-[if lt IE 9]> According to the conditional comment this is IE lower than 9<br /> <![endif]-> 
     
    <!-[if lte IE 7]> According to the conditional comment this is IE lower or equal to 7<br /> <![endif]-> 
     
    <!-[if gt IE 6]> According to the conditional comment this is IE greater than 6<br /> <![endif]-> 
     
    <!-[if !IE]> --> According to the conditional comment this is not IE<br /> <!- <![endif]-->

Reference:

* http://net.tutsplus.com/tutorials/html-css-techniques/quick-tip-how-to-target-ie6-ie7-and-ie8-uniquely-with-4-characters/
* http://www.quirksmode.org/css/condcom.html

# Image Replacement

## Case when the image doesn't has transparency:

HTML:

    <h1 class="technique-eight">
        <span></span>CSS-Tricks
    </h1>

CSS:

    h1.technique-eight {
        width: 350px;
        height: 75px;
        position: relative;
        overflow: hidden;
    }
     
     
    h1.technique-eight span {
        display: block;
        width: 100%;
        height: 100%;
        position: absolute;
        top: 0;
        left: 0;
        background: url("images/header-image.jpg");
    }

## Case when the image has transparency:

HTML:

    <h1 class="technique-three">CSS-Tricks</h1>

CSS:

    h1.technique-three {
        width: 350px;
        height: 75px;
        background: url("images/header-image.jpg");
        text-indent: -9999px;
    }

Source: [CSS - Tricks](http://css-tricks.com/css-image-replacement/)

# Media Queries

[CSS Tricks - Media Queries for Standard Devices](http://css-tricks.com/snippets/css/media-queries-for-standard-devices/)