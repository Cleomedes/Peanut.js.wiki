A Candy session is a connection to the Library itself and allows for access to new functions.

Create a session...
``` javascript

var Session = new Candy.session()
```

Connect to the session, must be activated for all session functions to work...
``` javascript
// Once Session is defined you can call for a connection
Session.call()
```

Once called you can access all the functions:

The ```.ENV()``` function, which returns the ```OS``` of the USER's computer
```javascript
var Session = new Candy.session()
Session.call()
Session.ENV() // Returns the environment or 'OS' 
```

Output:
``` javascript
'Windows'
```

Also ```.get``` returns a list of all the functions the Library has...
``` javascript
var Session = new Candy.session()
Session.call()
Session.get()
```
Output
``` javascript
/*
Returns a list of all of the functions...
*/
```

Then there's the ```.getIP()``` returns the IP of the USER
``` javascript
var Session = new Candy.session()
Session.call()
Session.getIP()
```

Output:
``` javascript
"999.999.999.999"
```