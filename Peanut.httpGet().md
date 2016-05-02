Perform an HTTP get request easily:

``` javascript
Peanut.httpGet(YOUR URL HERE)
```

Example:

``` javascript
// The link contains an example text file.
var x = Peanut.httpGet("http://textfiles.com/computers/401bugs.txt")

document.write(x);

```
Here we're calling a sample text file about 401 bugs

Output:
>                  2 Suspected Bugs in MsDos v4.01
>                             6/5/91
>                              by
>                     William S. Ataras III
                            > ......

