# Output

## `write`

Write to the Standard Output

```
write Hello, World!
```

**Output**

```
Hello, World!
```

## `break`

Adds a newline to the Standard Out

```
write Thing 1, and...
break
write Thing 2.
```

**Output**

```
Thing 1, and...
Thing 2.
```

## `clear`

Clears the Standard Output.

```
write This text won`t appear!
clear
write Spooky.
```

**Output**

```
Spooky.
```

# Input

## `ask`

Asks the user a question and takes input via the Standard Input

```
ask What's your name? 
write Hi 
write var:res
write !
```

**Output**

```
What's your name? (User-Input)
Hi (User-Input)!
```