# Operations

## `add`

Adds 2 numbers, can be variables.

```bluefun
def addTo = 3
add 2 var:addTo
write var:res
```

**Output**

```bluefun
5
```

## `sub`

Subtracts 2 numbers, can be variables.

```bluefun
def subFrom = 3
sub 2 var:subFrom
write var:res
```

**Output**

```bluefun
-1
```

## `mul`

Multiplies 2 numbers, can be variables.

```bluefun
def mulTo = 3
mul 2 var:mulTo
write var:res
```

**Output**

```bluefun
6
```

## `div`

Divides 2 numbers, can be variables.

```bluefun
def divFrom = 6
div 2 var:divFrom
write var:res
```

**Output**

```bluefun
3
```

## `mod`

Gets of reminder of number1 ÷ number2.

```bluefun
def modFrom = 3
mod 2 var:modFrom
write var:res
```

**Output**

```bluefun
1
```

## `pow`

Gets number1 to the power of number2

```bluefun
def powTo = 3
pow 2 var:powTo
write var:res
```

**Output**

```bluefun
8
```

## `root`

Gets the number2-th root of number 1

```bluefun
def rootOf = 3
root 8 var:rootOf
write var:res
```

**Output**

```bluefun
2
```

# Rounding

Rounds a float to an integer.

## `round`

Round to the nearest integer.

```bluefun
round 0.5
write var:res
```

**Output**

```bluefun
1
```

## `floor`

Rounds to the nearest integer that is less than or equal to the number.

```bluefun
floor 0.9
write var:res
```

**Output**

```bluefun
0
```

## `ceil`

Rounds to the nearest integer that is less than or equal to the number.

```bluefun
floor 0.1
write var:res
```

**Output**

```bluefun
1
```