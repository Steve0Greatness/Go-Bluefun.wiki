# Variables
A variable is a reference that holds a value. You can name them anything you want\*, however they can't haves spaces(` `) in their name. They can be referenced within with `var:<variable>`.

\* `res` is reserved for outputs.

## Defining a Variable

### `def`

Initializes or sets a variable.

```
def someVar = Value 1
def someVar = Value 2
write var:someVar
```

**Output**

```
Value 2
```

### `defInCase`

Initializes a variable, cannot set a pre-existing one.

```
defInCase someVar = Value 1
defInCase someVar = Value 2
write var:someVar
```

**Output**

```
Value 1
```

# Arrays

Arrays store multiple values in 1 place, and uses indexes to store values.