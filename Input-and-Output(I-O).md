# Output

## `write`

Write to the Standard Output

```bluefun
write Hello, World!
```

**Output**

```bluefun
Hello, World!
```

## `break`

Adds a newline to the Standard Out

```bluefun
write Thing 1, and...
break
write Thing 2.
```

**Output**

```bluefun
Thing 1, and...
Thing 2.
```

## `clear`

Clears the Standard Output.

```bluefun
write This text won`t appear!
clear
write Spooky.
```

**Output**

```bluefun
Spooky.
```

# Input

## `ask`

Asks the user a question and takes input via the Standard Input

```bluefun
ask What's your name? 
write Hi 
write var:res
write !
```

**Output**

```bluefun
What's your name? (User-Input)
Hi (User-Input)!
```