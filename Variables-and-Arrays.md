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

## Adding to + Subtracting from a Variable

### `+`(plus)

Adds 1 to the given var

```
def calc = 1
+ calc
write var:calc
```

**Output**

```
2
```

### `-`

Removes 1 from the given var

```
def calc = 2
- calc
write var:calc
```

**Output**

```
1
```


# Arrays

Arrays store multiple values in 1 place, and uses indexes to store values.

## `createArr`

Initializes an array. Can also be used to clear the contents of a pre-existing array 

```
createArr exampleArray
```

**Output**

--no output--

## `setArrValue`

Sets an index of an array. The given index an be `next`, this is the equivalent of append in Python.

```
createArr exampleArray
setArrValue exampleArray next red
```

**Output**

--no output--

## `getArrValue`

Gets an index of an array.

```
createArr exampleArray
setArrValue exampleArray next red
getArrValue exampleArray 0
write var:res
```

**Output**

```
red
```

## `getArrLength`

Gets how long the array is.

```
createArr exampleArray
setArrValue exampleArray next red
getArrLength exampleArray
write var:res
```

**Output**

```
1
```