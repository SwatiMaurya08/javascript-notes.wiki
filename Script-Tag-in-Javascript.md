## Script Tag in Javascript

We have written the  script tag in our previous two examples.We have use inline and External tag using script tag. Now let us see  what is script tag.
```javascript
<script type ="text/javascript">
document.write("Hello...Welcome to the Javascript");
</script>
```
```javascript
<script type ="text/javascript" src="./javascript/javascripts.js">
```

* <script> - opening script tag.
* src - It's an attribute of script tag.It defines location/source of script file.
* javascripts.js - This is our script file.Where javascripts is our file name and .js is the extension of javascript file.
* type - It's an attribute of script tag which tells the  browser it is a javascript.
* "text/javascript" - It's type of document.
* document.write("Welcome to the Javascript") - This is a function to display data.
* </script> - Closing script tag.

## How to link more than one External Javascript

Yes,it is possible to link more than 1 external javascript file.let's see one example,
```javascript
<html>
<head>
<title> External Body Tag </title>
</head>
<body>
<h1 style= color:red>I am Heading<h1>
<p style= color:green>I am First Paragraph</p>
<script type ="text/javascript" src="./javascript/javascripts1.js"></script>
<script type ="text/javascript" src="./javascript/javascripts2.js"></script>
<script type ="text/javascript" src="./javascript/javascripts3.js"></script>
</body>
</html>
```

## External and Inline Together

We cannot write the External and inline together in  one script tag.for example you can see below example
```javascript
<html>
<head>
<title> External Body Tag </title>
</head>
<body>
<h1 style= color:red>I am Heading<h1>
<p style= color:green>I am First Paragraph</p>
<script type ="text/javascript" src="./javascript/javascripts1.js">
document.write("Hello World")
</script>
</body>
</html>
```
As we can see in the above example the external and inline are used together in one script,which is wrong.So if we want to use both together we can write another way as you can see below.
```javascript
<html>
<head>
<title> External Body Tag </title>
</head>
<body>
<h1 style= color:red>I am Heading<h1>
<p style= color:green>I am First Paragraph</p>
<script type ="text/javascript" src="./javascript/javascripts1.js">
</script>
<script>
document.write("Hello World")
</script>
</body>
</html>
```






