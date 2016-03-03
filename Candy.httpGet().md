Perform an HTTP get request easily:

``` javascript
Peanut.httpGet(YOUR URL HERE)
```

Example:

``` javascript
// The link contains an example JSON string.
var x = Peanut.httpGet("https://api.myjson.com/bins/2eoy0")
var y = JSON.parse(x)
console.log(y.name)

```
Here we're calling a get request a api (courtesy of myjson.com)

This is the ```JSON``` we're calling for located on myjson.com
``` JSON
{"id":1,"name":"A green door","price":12.5,"tags":["home","green"]}
```
Output:
``` javascript
"A green door"
```
