## Way of Adding Javascript

* Inline
  * Inside head Tag
  * Inside body Tag

* External file
  * Inside head Tag
  * Inside body Tag

Note : <Script></Script> : Which ever way we are using to write Javascript we need to use the Script Tag.

## Inline ( Inside head Tag)
```javascript
<html>
<head type="text/javascript"><title> Hello Javascript </Javascript>
<script>
document.write(Hello..Welcome to the Javascript);
</script>
</head>
<body>
<h1 style= padding:20px; border:10px;>I am Heading<h1>
<p>I am First Paragraph</p>
</body>
</html>
```

## Inline ( Inside body Tag)
```javascript
<html>
<head>
<title> Hello Javascript </title>
</head>
<body>
<h1 style = color:red;>I am Heading</h1>
<p>I am First Paragraph</p>
<script>
document.write(Hello...Welcome to the Javascript);
</script>
</body>
</html>
```
## External ( Inline head Tag)
```javascript
<html>
<head><title> Hello Javascript </title>
<script type= "text/javascript  scr="greek.js">
</script>
</head>
<body>
<h1 style= padding:20px; border:10px;>I am Heading<h1>
<p>I am First Paragraph</p>
</body>
</html>
```
## External ( Inline body Tag)
```javascript
<html>
<head>
<title> 
Hello Javascript 
</title>
</head>
<body>
<h1 style= padding:20px; border:10px;>I am Heading<h1>
<p>I am First Paragraph</p>
<script type= "text/javascript  scr="greek.js">
</script>
</body>
</html>
```
Note: In this we will create external file of .js and than we will link this file to HTML.
