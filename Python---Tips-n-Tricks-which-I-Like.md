# Dan Bader [PyTricks]: Python's built-in HTTP server
Received on 13-Oct-2019
``` Code - Python
# Python has a HTTP server built into the standard library. This is super handy for previewing websites.

$ python3 -m http.server # Python 3.x
$ python -m SimpleHTTPServer 8000 # Python 2.x

# (This will serve the current directory at  http://localhost:8000)
```
# Dan Bader [PyTricks]: Python's list comprehensions are awesome
Received on Thu, Oct 17, 2019 
``` Code - Python
# Python's list comprehensions are awesome.
vals = [expression 
        for value in collection 
        if condition]

# This is equivalent to:
vals = []
for value in collection:
    if condition:
        vals.append(expression)

# Example:
>>> even_squares = [x * x for x in range(10) if not x % 2]
>>> even_squares
[0, 4, 16, 36, 64]
```
# Dan Bader [PyTricks]: Python 3.5+ type annotations
Received : Mon, Oct 21, 2019 at 9:00 AM

``` Python 
# Python 3.5+ supports 'type annotations' that can be
# used with tools like Mypy to write statically typed Python:

def my_add(a: int, b: int) -> int:
    return a + b
```
Learn more here in my video tutorial: https://www.youtube.com/watch?v=2xWhaALHTvU

