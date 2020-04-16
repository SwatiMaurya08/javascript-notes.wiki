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

