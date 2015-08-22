Perform an HTTP get request easily:

``` javascript
Candy.httpGet(YOUR URL HERE)
```

Example:

``` javascript
// The link contains an example JSON string.
var x = Candy.httpGet("https://api.myjson.com/bins/2eoy0")
var y = JSON.parse(x)
console.log(y.name)

```
Output:
``` javascript
"A green door"
```
