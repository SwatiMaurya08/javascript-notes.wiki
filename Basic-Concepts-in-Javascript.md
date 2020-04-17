## Closure in Javascript

A closure is  a function having access to the parent scope. It preserve the data from outside.

A closure is a inner function that access to the outer function's variable.

For every closure we  have  three  scopes:

1. Local Scope
2. Outer function Scope
3. Global Scope


## Function Expression

When we create a function and assign it to the variable, known as function expression.

**Example:**
```javascript
var myfun = function show(){
document.write("Hello Swati");
}
myfun();
```

**Note:**

1. You can't call function expression before  function defination.
2. Function expression in javascript are  not hoisted, unlike function  declarations.

## Anonymous Function

Anonymous function allows the creation of function which  have no specified name.

* Can be stored in a varibale.
* Can be Returned in a function.
* Can be pass in a function.

**Syntax:**

```javascript
function(){
   body of the function;
};
```

### Store anonymous function in a  variabe

```javascript
var a = function(){
   document.writre("Hello");
}
a();
```

If we want  to  pass  the  parameter  in anonymous function
```javascript
var a = function(x,y){
 document.write(x  + "" + y);
};
a(10,20); 
```

## Passing anonymous function as argument

```javascript
function disp(myfun){
return myfun();
}
document.write(disp(function(){
return "Hello";
}));
```