## Functions in  Javascript

Functions are subprograms which are used to compute a value or perform a task.

A function is a group of reusable code which can be called anywhere in your program. This eliminates the need of writing the same code again and again. It helps programmers in writing modular codes. Functions allow a programmer to divide a big program into a number of small and manageable functions.

Example

```javascript
<script type = "text/javascript">
   <!--
      function functionname(parameter-list) {
         statements
      }
   //-->
</script>
```

## Creating and Calling a Function

* Creating a Function

**Syntax:**

function function_name()
{
    Block of Statement
}

**Example:**
```javascript
Function display()
{
    Document.write("Javascript");
}
```
* Calling a Function

**Syntax:**

Function_name()

**Example:** 

display()

** Rules for Function Name

1. Function name only start with letter, an underscore.
2. Function name cannot start with number.
3. Do not use reserved keywords.
4. Function name are  case-sensitive  in javascript.

## Function Parameters

Till now, we have seen functions without parameters. But there is a facility to pass different parameters while calling a function. These passed parameters can be captured inside the function and any manipulation can be done over those parameters. A function can take multiple parameters separated by comma.

**Syntax:**

function function_name(parameter1,parameter2...)
{
     Block of Statement
}

**Example:**

function display(name)
{
  document.write(name);
}

1. Javascript function definations do  not specify data type for the parameters.
2. JavaScript function do  not perform type checking on the  passed atgument.
3. Javascript function do  not  check  the number of  argument received.

## Function Argument Missing

If a  function is called with missing argument, the missing value are  set  to  undefined.



