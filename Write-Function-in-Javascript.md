## Write Function in Javascript

* _document.write()_

It is  a function.It is used to write or display the content in our HTML page.
This function is used to write arbitrary HTML and content into page.If we use this function after HTML document is fully loaded,will delete all existing HTML.It is used only for testing purpose.

Examples: 
```javascript
document.write("Hello World");
document.write(variable);
document.write(4+7);
document.write("Hello World.<br>");
document.write("Hello World.<br>" + variable + "<br>");
```
```javascript
<html>
<head>
<title> Inline Body Tag </title>
<script type ="text/javascript">
document.write("Hello...Welcome to the Javascript");
</script>
</head>
<body onload = "document.write('body loaded!')">
<h1 style= color:red>I am Heading<h1>
<p style= color:green>I am First Paragraph</p>
</body>
</html>
```

* _window.alert()_

This  function is used to display data in dialog alert box.alert really should be used only when you truely want to stop everything and let the user know something.

Examples: 
```javascrip
window.write("Hello World");
window.write(variable);
window.write(4+7);
window.write("Hello World.<br>");
window.write("Hello World.<br>" + variable + "<br>");
```
```javascript
<html>
  <head>
    <title>Javascript</title>
    <script>
      window.alert("Hello World");
    </script>
  </head>
  <body>
    <h1 style="color: red;">Welcome to the Javascript</h1>
  </body>
</html>

```



