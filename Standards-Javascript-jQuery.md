

# JS Docs

Below are samples of usage as taken from http://jsdoc.sourceforge.net/#usage (please ignore the JS itself). Please see the JSDoc site and particularly http://jsdoc.sourceforge.net/#tagref site for more details.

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

3. Always place a semi-colon at the end of a line.
4. Remember to declare each local variable with var so as not to make it global.
5. All variables should be declared at the beginning of a function.
6. Use the literal syntax to declare each Array and Object.

Examples:

    var someArray = [];
    var someObject = {};

Array should only be used for a numerically indexed array. Use an Object for associative arrays (key/value pairs).
Define each constant using all caps, separating each word with an underscore. For instance, var THIS_IS_A_CONSTANT = "some value";
Commenting
One should be liberal with commenting ones code without fear of impacting file size, as comments will be stripped from JS files that are deployed minified. Quality comments will help all developers -- including the code's originator -- understand, improve and debug code.

JavaScript should be commented in accordance with the JSDoc (http://jsdoc.sourceforge.net/) conventions. Inspired by Javadoc, JSDoc generates documentation of JavaScript code based on its comments. The basic syntax is:

     /**
     * A slash and two stars start a comment, while
     * a single star and slash end it. JSDoc has
     * several '@'-prefixed attributes, such as,
     * @constructor
     */

Below are samples of usage as taken from http://jsdoc.sourceforge.net/#usage (please ignore the JS itself). Please see the JSDoc site and particularly http://jsdoc.sourceforge.net/#tagref site for more details.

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

#NameSpacing
Each namespace should be "ClientName". For instance, code that is part of our library should use the "Schematic" namespace. On the other hand, if we were to develop a new function as part of a project for Bubblicious, then the namespace would be based on the client name (though perhaps not verbatim). This is defined during Architecture, at which time the client should be asked if they have a preferred namespace before we determine one on our own.

The namespace should be defined using:

    var project = window.project || {};

## Problems with global variables or functions.

By creating global variables or function, a lot of non-trivial problems can occur:

**Naming Collisions or overrides:** there is a higher possibility that two or more names are the same as the number of global variables increases, when can even override the value of a completely different variable that will for sure give us a headache when debugging, for example:
Suppose that you have a function that uses a variable called 'color' defined in the global scope, such as:

    function printColor () {
        console.log(color);
    }

This can be easily be overwritten by other person if he/she accidentally uses the same variable in a completely different function, which will cause a bug that in a project with several files can be a nightmare to track down.

**Code Fragility:** when a lot of code lies on the usage of global variables or functions, that code is highly coupled to the environment, so if by any reason the state of the environment changes, a lot of lines of codes would break. In javascript the likelihood that the state of the globals changes is even higher because any function can change the values of any global element.
Using the same function as above, the result could potentially be different in many cases depending on the moment that the function is called or if the global variable was changed by some code someone create a hundred lines after ours. In contrast the following function is not coupled to the environment therefore its result is more predictable and testable:

    function printColor(color){
        console.log(color);
    }

**Increasing Testing difficulty:** if you have a function that depends on several global variables, in order to test the outcome of that function you would have to recreate the state of the entire environment to be able to test that the function is actually working. A more predictable scenario happens when the function only uses its parameters or variables defined in a smaller scope. 
How?

**Use namespacing:** See namespacing section below
Avoid creating accidental globals: When you declare a variable without the var, the javascript engine will automatically create a global variable with that name, for example:

    function switchWheels(car) {
        temp = car.frontWheels;

        car.backWheels = car.frontWheels;
        car.frontWheels = temp;

        return car;
    }

In the function above we are creating a variable called 'temp' in the global scope, as we created it without using 'var'. The correct way to perform this would be to declare it as 'var temp = car.frontWheels'

# Unobtrusive JavaScript
JavaScript should always be applied unobtrusively rather than inline.

For instance, do not do the following:

    <a href="#" onclick="someFunction('filename.html'); return false;">Exciting news</a>

# Minification/Compression
Whenever possible, use JSMin or YUI Compressor and GZIP in combination with file concatenation or other minification/compression techniques, to speed up delivery of JavaScript file requests.

# Line Length
Avoid lines longer than 80 characters. When a statement will not fit on a single line, it may be necessary to break it. Place the break after an operator, ideally after a comma.

# Variables
## Declarations
The var statements should be the first statements in the function body.
It is preferred that each variable be given its own line and comment. Use only 1 var declaration when possible, separated with commas.

    var currentEntry,    // currently selected table entry
        level,           // indentation level
        size,            // size of table
        _privateVar      //Private Variable

JavaScript does not have block scope, so defining variables in blocks can confuse programmers who are experienced with other C family languages. Define all variables at the top of the function.

## Function Declarations
All functions should be declared before they are used. Inner functions should follow the var statement.
There should be no space between the name of a function and the ( (left parenthesis) of its parameter list. There should be one space between the ) (right parenthesis) and the \{ (left curly brace) that begins the statement body.
The body itself is indented four spaces. The \} (right curly brace) is aligned with the line containing the beginning of the declaration of the function.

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

When a function is to be invoked immediately, the entire invocation expression should be wrapped in parens so that it is clear that the value being produced is the result of the function and not the function itself.

    var collection = (function () {
        var keys = [],
            values = [];

        return {
            get: function (key) {
                var at = keys.indexOf(key);
                if (at >= 0) { 
                    return values\\[at\\];  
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

# if Statement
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

# for Statement
A for class of statements should have the following form:

    for(initialization; condition; update) {
        statements
    }

    for(variable in object) {
        if (filter) {
            statements
        }
    }

# while Statement
A while statement should have the following form:

    while (condition) {
        statements
    }

# do Statement
A do statement should have the following form:

    do {
        statements
    } while (condition);

Unlike the other compound statements, the do statement always ends with a ; (semicolon).

# switch Statement
A switch statement should have the following form:

    switch (expression) {
        case expression:
            statements
        default:
            statements
    }

Each case is aligned with the switch. This avoids over-indentation.
Each group of statements (except the default) should end with break, return, or throw. Do not fall through.

# try Statement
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

# continue Statement
Avoid use of the continue statement. It tends to obscure the control flow of the function.

# Bibliography
Maintainable Javascript, by Nicholas Zakas