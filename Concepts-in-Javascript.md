## Typeof Operator in Javascript

The typeof operator is used to get datatype(return a string) of its operand.The operand can be either a literal or a data structure such as variable, a function or an object.

**Syntax:**

*typeof operand

*typeof(operand)

```javascript
<html>
  <head>
    <title>
      Typeof operator
    </title>
  </head>
  <body>
    <script>
      var a = 13;
      document.write(typeof a, "<br/>");
      document.write(typeof "Hello", "<br/>");
    </script>
  </body>
</html>
```

## Undefined in Javascript

The undefined type is used for variable or object properties that either do not exist or have not  been  assigned a  value.The only value an undefined type can have  is undefined.

```javascript
var a;
document.write(a);    //not assigned a value undefined
document.write(b);   //not exist - undefined error
```

```javascript
<html>
  <head>
    <title>
      Undefined
    </title>
  </head>
  <body>
    <script>
      var a;

      // Value not assigned undefined
      document.write(a + "<br/>");

      // b dosen't exist undefined
      document.write(typeof b + "<br/>");

      //Undefined Error
      document.write(b + "<br/>");
    </script>
  </body>
</html>
```


## Null in Javascript

The null  value indicates an empty value; it is essentially a placeholder that represents "nothing".The null value is  defined as an empty object so  using typeof operator on a variable holding null shows its type to be object.

```javascript
<html>
  <head>
    <title>
      Null
    </title>
  </head>
  <body>
    <script>
      var a = null;    // "null" typeof is Object 
      document.write(a + "<br/>");
      document.write(typeof a + "<br/>");
    </script>
  </body>
</html>
```
