Merge two arrays into a single array.

Format:

``` javascript
Peanut.merge( ARRAY, ARRAY_2 )
``` 

Example Usage:
``` javascript
var Employees_2014 = ["John", "Bob", "Jake"]
var Employees_2015 = ["Hillary", "Nate", "Dan"]

// Entering the same array twice will return an error. BEWARE.

var Total_employees = Peanut.merge(Employees_2014, Employees_2015)
console.log(Total_employees)
``` 

Output:
``` javascript
["John", "Bob", "Jake", "Hillary", "Nate", "Dan"]
``` 