## Loops in Javascript

### For Loop

The 'for' loop is the most compact form of looping. It includes the following three important parts −

* The loop initialization where we initialize our counter to a starting value. The initialization statement is executed before the loop begins.

* The test statement which will test if a given condition is true or not. If the condition is true, then the code given inside the loop will be executed, otherwise the control will come out of the loop.

* The iteration statement where you can increase or decrease your counter.

Syntax

for (initialization; test condition; iteration statement) {
   Statement(s) to be executed if test condition is true
}


Example

```javascript
<html>
   <body>      
      <script type = "text/javascript">
         <!--
            var count;
            document.write("Starting Loop" + "<br />");
         
            for(count = 0; count < 10; count++) {
               document.write("Current Count : " + count );
               document.write("<br />");
            }         
            document.write("Loop stopped!");
         //-->
      </script>      
      <p>Set the variable to different value and then try...</p>
   </body>
</html>
```

### Nested for Loop

For Loop inside For Loop

Syntax

  for(initialization; test condition; increment or decrement)
  {
        Block of Statement;
        for(initialization; test condition; increment or decrement)
        {
            Block of Statement;
        }
 }

### While Loop

The purpose of a while loop is to execute a statement or code block repeatedly as long as an expression is true. Once the expression becomes false, the loop terminates.

Syntax

while (expression) {
   Statement(s) to be executed if expression is true
}

### The do...while Loop


The do...while loop is similar to the while loop except that the condition check happens at the end of the loop. This means that the loop will always be executed at least once, even if the condition is false


Syntax

do {
   Statement(s) to be executed;
} while (expression);


### Nested While Loop

While Loop inside While Loop

### Break and Continue in  Javascript

Example

```java
public class Javascript{
public static void main(String  args[]){
for(int index=0; index < 20; index++ ){
System.out.println("Index: "+index);
	if(index==10){
		break;}
System.out.println("===============CANNOT BREAK==============="+index);		
}



System.out.println("=================================================================");		

for(int index=0; index < 20; index++ ){
System.out.println("Index: "+index);
	if(index==10){
		continue;}
System.out.println("===============CANNOT CONTINUE==============="+index);		
}

}
}
```
