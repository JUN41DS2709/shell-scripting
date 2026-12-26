## BOOLEAN OPERATORS

Boolean operators (also called logical operators) are used to **combine or modify multiple conditions** in Bash scripting.

They evaluate conditions and return either `True` or `False`.

### Types of Boolean Operators

 `&&`  AND :   Returns True only if both conditions are True.
 
`||`  OR :   Returns True if at least one condition is True. 
 
`!`  NOT  : Reverses the result of a condition. 

### 1. AND (`&&`)

The AND operator returns True only when **both conditions are True**.

```bash
[ condition1 ] && [ condition2 ]
```

### 2. OR (`||`)

The OR operator returns True when **at least one condition is True**.

```bash
[ condition1 ] || [ condition2 ]
```

### 3. NOT (`!`)

The NOT operator reverses the result of a condition:

- True becomes False.
- False becomes True.

```bash
[ ! condition ]
```

### Example

```bash
#!/bin/bash

age=100
marks=75

echo "Logical AND (both conditions must be true)"

[ $age -ge 18 ] && [ $marks -ge 50 ] && echo "Result: True" || echo "Result: False"
```

**Output:**
```text
Logical AND (both conditions must be true)
Result: True
```

### Understanding Boolean Logic

| Condition A | Condition B | AND (`&&`) | OR (`||`) |
|---|---|---|---|
| True | True | True | True |
| True | False | False | True |
| False | True | False | True |
| False | False | False | False |

### Important Notes

1. `&&` executes the next command only if the previous command succeeds.
2. `||` executes the next command only if the previous command fails.
3. `!` negates the exit status of a command or condition.
4. Boolean operators are commonly used with `if`, `elif`, and `while` statements.
5. Bash uses exit status `0` for success (True) and non-zero for failure (False).

**Remember:** `&&` means AND, `||` means OR, and `!` means NOT.
