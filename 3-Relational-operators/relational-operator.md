## RELATIONAL OPERATORS

Relational operators are used to **compare two values** in Bash scripting. They evaluate the comparison and return a Boolean-like result:

- `0` – True (successful condition)
- `1` – False (unsuccessful condition)

### Types of Relational Operators

| Operator | Meaning | Description |
|---|---|---|
| `-eq` | Equal to | Checks whether two values are equal. |
| `-ne` | Not equal to | Checks whether two values are not equal. |
| `-gt` | Greater than | Checks whether the first value is greater than the second. |
| `-lt` | Less than | Checks whether the first value is less than the second. |
| `-ge` | Greater than or equal to | Checks whether the first value is greater than or equal to the second. |
| `-le` | Less than or equal to | Checks whether the first value is less than or equal to the second. |

### Syntax

```bash
[ $a -eq $b ]
```

The expression is enclosed in square brackets, with spaces required around the brackets and operator.

### Example

```bash
#!/bin/bash

a=10
b=20

if [ $a -eq $b ]; then
    echo "Both values are equal"
else
    echo "Both values are not equal"
fi
```

**Output:**
```text
Both values are not equal
```

### Important Notes

1. Relational operators are primarily used for comparing integer values.
2. Spaces inside `[ ]` are mandatory.
3. These operators are commonly used with `if`, `elif`, and `while` statements.
4. For string comparisons, Bash provides different operators such as `=` and `!=`.
