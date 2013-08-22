## Namespace Declaration

Each namespace should be "ClientName". For instance, code that is part of our library should use the "FreudCS" namespace. On the other hand, if we were to develop a new function as part of a project for Bubblicious, then the namespace would be based on the client name (though perhaps not verbatim). This is defined during Architecture, at which time the client should be asked if they have a preferred namespace before we determine one on our own.

The namespace should be defined using:

    var FreudCS = window.FreudCS || {};

[Learn more about Namespace Declaration](https://github.com/freudgroup/freudcs/wiki/Javascript-Namespace-Declaration)


## Line Length
Avoid lines longer than 80 characters. When a statement will not fit on a single line, it may be necessary to break it. Place the break after an operator, ideally after a comma.

## Variables

### Name Conventions:

* Use variable names like: variableNamesLikeThis.
* Create meaningful names and do not create variables like i , j , k.
 
###  Rules:

* Always declare variables with _var_
* All variables should be declared at the beginning of a function, module...
* It is preferred that each variable be given its own line and comment. Use only 1 var declaration when possible, separated with commas.

***
    var currentEntry,    // currently selected table entry
        level,           // indentation level
        size,            // size of table
        _privateVar      //Private Variable



### Array & Objects declaration

* Use the literal syntax to declare each Array and Object.

***

    var someArray = [];
    var someObject = {};

* Array should only be used for a numerically indexed array. 
* Use an Object for associative arrays (key/value pairs).


## Constants
* Define each constant using all caps, separating each word with an underscore.

***

    var THIS_IS_A_CONSTANT = "some value";


## Always place a semi-colon at the end of a line. 

The interpreter might show unexpected results if the comma is ommited in certain cases. In the following example the function would return undefined instead of the object that is expected. This is due that javascript inserts an implicit comma just after the return statement For example:

***

    function getPerson() {
        return 
            { name: 'John',
            age: '16'
            };
    }

## Function Declarations

### Name Convetions:

* functionNamesLikeThis
* Private properties and methods should be named with a trailing underscore.
* Protected properties and methods should be named without a trailing underscore (like public ones).

### Accessor functions

Getters and setters methods for properties are not required. However, if they are used, then getters must be named getFoo() and setters must be named setFoo(value). (For boolean getters, isFoo() is also acceptable, and often sounds more natural.)

### Function Arguments

When possible, all function arguments should be listed on the same line. If doing so would exceed the 80-column limit, the arguments must be line-wrapped in a readable way. 

    goog.foo.bar.doThingThatIsVeryDifficultToExplain = function(
        veryDescriptiveArgumentNumberOne,
        veryDescriptiveArgumentTwo,
        tableModelEventHandlerProxy,
        artichokeDescriptorAdapterIterator) {
      // ...
    };

### Rules:

* All functions should be declared before they are used. Inner functions should follow the var statement.
* There should be no space between the name of a function and the ( (left parenthesis) of its parameter list.
* There should be one space between the ) (right parenthesis) and the \{ (left curly brace) that begins the statement body.
* The body itself is indented four spaces. The \} (right curly brace) is aligned with the line containing the beginning of the declaration of the function.

***

    function getElementsByClassName(className) {
        var results = [];
        walkTheDOM(document.body, function (node) {
            var a;                  // array of class names
            var c = node.className; // the node's classname
            var i;                  // loop counter

            // If the node has a class name, then split it into a list of simple names.
            // If any of them match the requested name, then append the node to the set of results.

            if (c) {
                a = c.split(' ');
                for (i = 0; i < a.length; i += 1) {
                    if (a[i] === className) { 
                        results.push(node); 
                    }
                }
            }
        });
        return results;
    }

### Literal functions

If a function literal is anonymous, there should be one space between the word function and the ( (left parenthesis). If the space is omited, then it can appear that the function's name is function, which is an incorrect reading.

    div.onclick = function (e) { 
        return false; 
    };

    that = {
        method: function () { 
            return this.datum;
        },
        datum: 0
    };

### Anonymous invoked immediately functions

When a function is to be invoked immediately, the entire invocation expression should be wrapped in parens so that it is clear that the value being produced is the result of the function and not the function itself.

    var collection = (function () {
        var keys = [],
            values = [];

        return {
            get: function (key) {
                var at = keys.indexOf(key);
                if (at >= 0) { 
                    return values[at];  
                }
            },
            set: function (key, value) {
                var at = keys.indexOf(key);
                if (at < 0) {  
                    at = keys.length;  
                }
                keys[at] = key;
                values[at] = value;
            },
            remove: function (key) {
                var at = keys.indexOf(key);
                if (at >== 0) {  
                    keys.splice(at, 1);
                    values.splice(at, 1);  
                }
            }
        };
    }());

## if Statement
The if class of statements should have the following form:

    if (condition) {
        statements
    }

    if (condition) {
        statements
    } else { 
        statements
    }

    if (condition) {
        statements
    } else if (condition) {
        statements
    } else {
        statements
    }

## for Statement
A for class of statements should have the following form:

    for(initialization; condition; update) {
        statements
    }

    for(variable in object) {
        if (filter) {
            statements
        }
    }

## while Statement
A while statement should have the following form:

    while (condition) {
        statements
    }

## do Statement
A do statement should have the following form:

    do {
        statements
    } while (condition);

Unlike the other compound statements, the do statement always ends with a ; (semicolon).

## switch Statement
A switch statement should have the following form:

    switch (expression) {
        case expression:
            statements
        default:
            statements
    }

Each case is aligned with the switch. This avoids over-indentation.
Each group of statements (except the default) should end with break, return, or throw. Do not fall through.

## try Statement
The try class of statements should have the following form:

    try {
        statements
    } catch (variable) {
        statements
    }

    try {
        statements
    } catch (variable) {
        statements
    } finally {
        statements
    }

## Avoid use of _continue Statement_
Avoid use of the continue statement. It tends to obscure the control flow of the function.

## with Statement
Don't. Decreases the performance when JS does variable lookup and pollutes the local scope with variables that where not declared at the beginning of the function. 

## Commenting
One should be liberal with commenting ones code without fear of impacting file size, as comments will be stripped from JS files that are deployed minified. Quality comments will help all developers _including the code's originator_ understand, improve and debug code.

JavaScript should be commented in accordance with the JSDoc (http://jsdoc.sourceforge.net/) conventions. Inspired by Javadoc, JSDoc generates documentation of JavaScript code based on its comments. The basic syntax is:

    /**
     * Shape is an abstract base class. It is defined simply
     * to have something to inherit from for geometric
     * subclasses
     * @constructor
     */
    function Shape(color) {
        this.color = color;
    }

    // Bind the Shape_getColor method to the Shape class
    Shape.prototype.getColor = Shape_getColor;

    /**
     * Get the name of the color for this shape
     * @returns A color string for this shape
     */
    function Shape_getColor() {
        return this.color;
    }

Consider reading the following link to comment in your script modules if you are using any modular JavaScript loader such as [requirejs](http://www.requirejs.org/).
* http://usejsdoc.org/howto-commonjs-modules.html

More info:
* http://es.wikipedia.org/wiki/JSDoc
* http://usejsdoc.org/
* https://developers.google.com/closure/compiler/docs/js-for-compiler?hl=es&csw=1#tags

## === and !== Operators.

It is almost always better to use the === and !== operators. The == and != operators do type coercion. In particular, do not use == to compare against falsy values.


## Blank lines

Use newlines to group logically related pieces of code. For example:

    doSomethingTo(x);
    doSomethingElseTo(x);
    andThen(x);

    nowDoSomethingWith(y);

    andNowWith(z);


## File Name Conventions 
* filenameslikethis.js.

## Unobtrusive JavaScript
JavaScript should always be applied unobtrusively rather than inline.

For instance, do not do the following:

    <a href="#" onclick="someFunction('filename.html'); return false;">Exciting news</a>

## Minification/Compression
Whenever possible, use JSMin or YUI Compressor and GZIP in combination with file concatenation or other minification/compression techniques, to speed up delivery of JavaScript file requests.

### Bibliography
* Maintainable Javascript, by Nicholas Zakas
* http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml#JavaScript_Language_Rules
* http://javascript.crockford.com/code.html