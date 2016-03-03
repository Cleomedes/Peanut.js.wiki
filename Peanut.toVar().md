Converts a string into a variable.

Format:
``` javascript
Peanut.toVar( VARIABLE NAME, WHAT THE VARIABLE CONTAINS)
```

Example Usage:
``` javascript
var User = function(name, job){
   this.name = name;
   this.job = job;
}
var get_name = prompt("What is your name?") // In this example my name is "Heark"
var user_name = get_name
Peanut.toVar(get_name, new User(user_name, "Newbie"))

console.log(Heark.name);
console.log(Heark.job);
```

Output:
``` javascript
"Heark"
"Newbie"
```
