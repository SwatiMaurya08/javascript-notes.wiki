## Identifier in Javascript

Identifiers are names. In JavaScript, identifiers are used to name variables (and keywords, and functions, and labels). The rules for legal names are much the same in most programming languages. In JavaScript, the first character must be a letter, or an underscore (_), or a dollar sign ($).

Exmaple:
1. X2
2. P1
3. Sigma
4. matadd


## Variables in  Javascript

A variable in an identifier or a name whcih is used to refer a value.A variable is  written with combination of letters number and special characters _(underscore) and  $(dollar) with the first letter begin with alphabet.

Before you use a variable in a JavaScript program, you must declare it. Variables are declared with the var keyword as follows.

```javacript
<script type = "text/javascript">
   <!--
      var money;
      var name;
   //-->
</script>
```

You can also declare multiple variables with the same var keyword as follows −

```javascript
<script type = "text/javascript">
   <!--
      var money, name;
   //-->
</script>
```
Storing a value in a variable is called variable initialization. You can do variable initialization at the time of variable creation or at a later point in time when you need that variable.

Note − Use the var keyword only for declaration or initialization, once for the life of any variable name in a document. You should not re-declare same variable twice.

Rules of declaring Variables :
1. Variables can contain combinations  of letters, digits,underscore and dollar sign.
2. Must begin with letters A-Z or a-z or underscore or dollar sign.
3. A variable name cannot start with a number.
4. Must not contain  any  special character.
5. Javascript is case-sensitive.
6. can't use reserved keywords.



### JavaScript Variable Scope
The scope of a variable is the region of your program in which it is defined. JavaScript variables have only two scopes.

* _Global Variables_  − A global variable has global scope which means it can be defined anywhere in your JavaScript code.

* _Local Variables_  − A local variable will be visible only within a function where it is defined. Function parameters are always local to that function.

Within the body of a function, a local variable takes precedence over a global variable with the same name. If you declare a local variable or function parameter with the same name as a global variable, you effectively hide the global variable. Take a look into the following example.

```javascript
<html>
   <body onload = checkscope();>   
      <script type = "text/javascript">
         <!--
            var myVar = "global";      // Declare a global variable
            function checkscope( ) {
               var myVar = "local";    // Declare a local variable
               document.write(myVar);
            }
         //-->
      </script>     
   </body>
</html>
```

This produces the following result −: Local

## JavaScript Reserved Words

A list of all the reserved words in JavaScript are given in the following table. They cannot be used as JavaScript variables, functions, methods, loop labels, or any object names.

Examples: abstract,abstract,Boolean,break,byte,case etc.




