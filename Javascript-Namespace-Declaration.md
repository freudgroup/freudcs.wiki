Each namespace should be "ClientName". For instance, code that is part of our library should use the "FreudCS" namespace. On the other hand, if we were to develop a new function as part of a project for Bubblicious, then the namespace would be based on the client name (though perhaps not verbatim). This is defined during Architecture, at which time the client should be asked if they have a preferred namespace before we determine one on our own.

The namespace should be defined using:

    var FreudCS = window.FreudCS || {};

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

    function printColor(color) {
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