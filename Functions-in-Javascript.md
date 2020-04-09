## Function in Javascript

document.write() - It is  a function.It is used to write or display the content in our HTML page.

This function is used to write arbitrary HTML and content into page.If we use this function after HTML document is fully loaded,will delete all existing HTML.It is used only for testing purpose.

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




