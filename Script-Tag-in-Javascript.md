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

Yes,it is possible  to link more than 1 external javascript file.

<html>
<head>
<title> External Body Tag </title>
</head>
<body>
<h1 style= color:red>I am Heading<h1>
<p style= color:green>I am First Paragraph</p>
<script type ="text/javascript" src="./javascript/javascripts.js">
<script type ="text/javascript" src="./javascript/javascripts.js">
</script>
</body>
</html>





