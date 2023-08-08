# `stop`

Ends the program running. Similar to `os.Exit(1)` in go.

# `random`

Get a random number between 2 integers

```bluefun
random 0 15
write var:res
```

**Output**

```
12
```

# `wait`

Waits for the set number of seconds

```bluefun
wait 0.5
```

# `if`

Takes a collection of checks separated with `or`.

Each check can use 1 of 4 operators:

| Operator | Usage     |
|----------|-----------|
| `=`      | Equal to  |
| `>`      | More than |
| `<`      | Less than |
| `!=`     | Not equal |

```bluefun
if 1 != 10
write This will print. 
if a = b
write But this won't.
break
if a < b
write a really is less than b
```

**Output**

```
This will print. 
a really is less than b
```

# `extend`

This is for use inside an [if statement](#if), it will extend the if statement by how many specified lines. If no lines are specified it will default to 2.

```bluefun
def PersonA = Jeffery
def PersonB = Simon
if PersonA = PersonB
extend 5
write var:PersonA
write  and 
write var:PersonB
write are the same person.
break
write And that is that.
```

**Output**

```
And that is that.
```