A Peanut session is just functions within a function

Create a session... (make the function list smaller)
``` javascript

var e = new Peanut.session()
```

Connect to the session, must be activated for all session functions to work...
``` javascript
// Once Session is defined you can call for a connection
// .call() is simply for testing, but it must be called before any other session
e.call()
```

Once called you can access all the functions:

The ```.ENV()``` function, which returns the ```OS``` of the USER's computer
```javascript
var e = new Peanut.session()
e.call()
e.ENV() // Returns the environment or 'OS' 
```

Output:
``` javascript
'Windows'
```
The ```.Browser()``` function returns the name of the browser
```javascript
var e = new Peanut.session()
e.call()
e.Browser();
```

Output:
``` javascript
'Microsoft Edge'
```

Also ```.get``` returns a list of all the functions the Library has...
``` javascript
var e = new Peanut.session()
e.call()
e.get()
```
Output
``` javascript
/*
Returns a list of all of the functions...
*/
```

Then there's the ```.getIP()``` returns the IP of the USER
``` javascript
var e = new Peanut.session()
e.call()
e.getIP()
```

Output:
``` javascript
"127.0.0.1"
```