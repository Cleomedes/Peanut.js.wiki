<font color=red>**REQUIRES HTML**</font>
Creates new menu/list with the values and tags provided.

Example:
``` html
<html>
<head>
<script src="Candy.js"></script>
<script>
Candy.newList(["JAN", "FEB", "OCT"], ["ol", "li"])
</script>
</head>
<html>

```
ol(ordered list) is the list type for the list itself.

li is the list type for each value. 
Output:
``` 
JAN
FEB
OCT
``` 
HTML list types:
* ul
* ol
* dl