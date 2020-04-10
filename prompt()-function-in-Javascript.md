## prompt() in Javascript

The prompt() method is used to display a dialog with an optional message prompting the user to input some text. It is often used if the user wants to input a value before entering a page.
It returns a string containing the text entered by the user, or null

Syntax:
prompt(message, default)

* _Message_ is a string of text to display to the user.It can be omitted if there is nothing to show in the prompt window i.e. it is optional.
* _Default_ is a string containing the default value displayed in the text input field. It is also optional.

Example:

```javascript
<html>
  <body>
    <script type="text/javascript">
      var a = prompt("Enter your Name: ", "enter your name");
      var b = prompt("Enter youe Age: ", "enter your age");
      document.write("Name:" + a);
      document.write("<br/>");
      document.write("Age:" + b);
    </script>
  </body>
</html>
```