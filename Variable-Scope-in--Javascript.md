## Scope in Javascript

Scope in JavaScript defines accessibility of variables, objects and functions.

There are two types of scope in JavaScript.

1. Global scope
2. Local scope

### Global Scope

Variables declared outside of any function become global variables. Global variables can be accessed and modified from any function.

**Example:**

```javascript
<html>
  <head>
    <title>
      Global Scope
    </title>
  </head>
  <body>
    <script>
      var i = "I am Global Scope"; //Global Variabe
      function show() {
        document.write(i + "<br/>"); // Inside Function
      }
      show();
      document.write(i + "<br/>"); // Outside function

      function display() {
        document.write(i + "<br>"); // inside function
      }
      display();
      if (true) {
        document.write(i + "<br/>"); // inside block
      }
    </script>
  </body>
</html>
```

### Local Scope

Variables declared inside any function with var keyword are called local variables. Local variables cannot be accessed or modified outside the function declaration.

**Example:**

```javascript
<html>
  <head>
    <title>
      Local Scope
    </title>
  </head>
  <body>
    <script>
      function disp() {
        var j = "I am Local Variable"; //Local Variable
        document.write(j + "<br/>");
      }
    </script>
  </body>
</html>
```

### Points to Remember :

1. JavaScript has global scope and local scope.
2. Variables declared and initialized outside any function become global variables.
3. Variables declared and initialized inside function becomes local variables to that function.
4. Variables declared without var keyword inside any function becomes global variables automatically.
5. Global variables can be accessed and modified anywhere in the program.
6. Local variables cannot be accessed outside the function declaration.
7. Global variable and local variable can have same name without affecting each other.
8. JavaScript does not allow block level scope inside { } brackets.


## Variable Hoisting

Hoisting is Javascript's default behaviour of moving declaraction to the top of the function, if  defined in a function, or top of the global context, if outside a function.

There  are two  thing when we  write  the  variable 

var a;  ---> Variable declaration

a= 10;  ---> Variable Initialisation

**Example:**

We write like this
```javascript
var a = 10;
document.write(a);
var b =  20 ;
```

Compile Phase:

```javascriot
var a;
var b;
a =10;
document.write(a);
b = 20;
```

* A variable can be used before it has been declared.
* Only Variable declaration are  hosted to  the top, not  the variable initialisation.

We write like this:
```javascrit
a=10;
document.write(a);
var a ;
```

Compile Phase:
```javascript
var a ;
a = 10;
document.write(a);
```

## var, let and const

* var --> The scope of variable declared with var is its current execution context, which  is either enclosing function or, for variable declared outside any  function, global.

Variables declared with the var keyword can not have Block Scope.

Variables declared inside a block {} can be accessed from outside the block.

**Example:**
```javascript
{
  var x = 2;
}
// x CAN be used here
```

* let --> Allows you to  declare variable that are limited in scope to the block, statement or expression on which  it is  used.

Variables declared with the let keyword can have Block Scope.

Variables declared inside a block {} can not be accessed from outside the block.

**Example:**
```javascript
{
  let x = 2;
}
// x can NOT be used here
```
```javascript
var x = 10;
// Here x is 10
{
  var x = 2;
  // Here x is 2
}
// Here x is 2
```
```javascript
var x = 10;
// Here x is 10
{
  let x = 2;
  // Here x is 2
}
// Here x is 10
```

* const --> This declaration creates a constant whose scope can be either local or global to the block in which it is declared.Global constant do not become properties of the window object, unlike var variables. 

The keyword const is a little misleading.

It does NOT define a constant value. It defines a constant reference to a value.

Because of this, we cannot change constant primitive values, but we can change the properties of constant objects.



