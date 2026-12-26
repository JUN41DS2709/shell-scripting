# Arithmetic Operations in Shell

Arithmetic operations such as **addition, subtraction, multiplication, division, and modulus** can be performed on variables in Bash.

Bash uses **double parentheses** `$(( ))` to evaluate arithmetic expressions.

## Example

```bash
#!/bin/bash

a=10
b=6

echo "Addition: $((a + b))"
echo "Subtraction: $((a - b))"
echo "Multiplication: $((a * b))"
echo "Division: $((a / b))"
echo "Modulus: $((a % b))"
```

## Output

```text
Addition: 16
Subtraction: 4
Multiplication: 60
Division: 1
Modulus: 4
```

## Important Notes

- `$(( ))` is used for arithmetic expansion in Bash.
- Bash performs integer arithmetic by default.
- Division truncates the fractional part. For example, `10 / 6` produces `1`, not `1.66`.
- The modulus operator `%` returns the remainder after division. For example, `10 % 6` produces `4`.
