# `stop`

Ends the program running. Similar to `os.Exit(1)` in go.

# `random`

Get a random number between 2 integers

```
random 0 15
write var:res
```

**Output**

```
12
```

# `wait`

Waits for the set number of seconds

```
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
