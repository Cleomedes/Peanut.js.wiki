_<font color=red>**REQUIRES HTML**</font>_

Format:
``` javascript
Peanut.newList( ARRAY OF LIST ITEMS , [ LIST TYPE , "li"])
// List Type is usually ol or ul
``` 


Creates new menu/list with the values and tags provided.

Example:
``` html
<html>
<head>
<script src="peanut.js"></script>
<script>
Peanut.newList(["JAN", "FEB", "OCT"], ["ol", "li"])
</script>
</head>
<html>

```
ol(ordered list) is the list type for the list itself.

li is the list type for each value. 
Output:
``` 
1. JAN
2. FEB
3. OCT
``` 
Also works with predefined Arrays

``` html
<html>
<head>
<script src="peanut.js"></script>
<script>
var candy_arr = ["BUTTERSCOTCH", "PEPPERMINT", "LOLLIPOPS"]
Peanut.newList(candy_arr, ["ol", "li"])
</script>
</head>
<html>

```
HTML list types:
* ul
* ol
* dl