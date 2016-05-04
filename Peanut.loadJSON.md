# Peanut.loadJSON();

## Description:
Dynamically loads a remote or local JSON file into your code with callback functionality.

### See [Translator Example](https://github.com/Cleomedes/Peanut.js/tree/master/examples/translator)

## Usage:

``` javascript
Peanut.loadJSON(file, callback);
```
Where `file` is the location of the JSON file.
Whereas callback is used to specify a callback function to execute when the JSON file is loaded.

### Example:
``` javascript
// We will be loading content from https://api.myjson.com/bins/2nm90
// local JSON file
Peanut.loadJSON("my_json.json", function(response){
    var x = JSON.parse(response)
    console.log(x.glossary.title); // data from example json
});

// remote JSON file
Peanut.loadJSON("https://api.myjson.com/bins/2nm90", function(response){
    var x = JSON.parse(response)
    console.log(x.glossary.GlossDiv.GlossList.GlossEntry.GlossTerm); // data from example json 
})
```
Console output: 
``` javascript
"example glossary"
"Standard Generalized Markup Language"
```
