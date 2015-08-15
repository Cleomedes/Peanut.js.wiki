Perform an HTTP get request easily:

``` javascript
Candy.httpGet(YOUR URL HERE)
```

Example:

``` javascript
// The link contains an example JSON string.
var glossary = Candy.httpGet("http://pastebin.com/raw.php?i=U75TzC8f")
var glossary_get = JSON.parse(glossary)
console.log(glossary_get[0].title)

```
Output:

```javascript
"example glossary" 
```