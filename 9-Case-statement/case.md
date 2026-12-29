# Case Statement in Bash

The `case` statement is used for decision-making. It checks a variable against different patterns and executes the matching commands.

### Syntax

```bash
case $variable in
    pattern1)
        commands
        ;;
    pattern2)
        commands
        ;;
    *)
        default_commands
        ;;
esac
```

### Explanation

- `case` → Starts the selection.
- `in` → Introduces patterns.
- `)` → Starts a matching block.
- `;;` → Ends a matching block.
- `*` → Matches anything else (default).
- `esac` → Closes the `case` statement (`case` spelled backwards).

### Example 1: Simple Case Statement

```bash
read -p "Enter a number (1-3): " num

case $num in
    1)
        echo "You selected One"
        ;;
    2)
        echo "You selected Two"
        ;;
    3)
        echo "You selected Three"
        ;;
    *)
        echo "Invalid selection"
        ;;
esac
```

### Example 2: Calculator Using Case

```bash
read -p "Enter an operation: " operation

case $operation in
    addition)
        read -p "Enter first number: " a
        read -p "Enter second number: " b
        echo "Addition: $((a + b))"
        ;;
    subtraction)
        read -p "Enter first number: " a
        read -p "Enter second number: " b
        echo "Subtraction: $((a - b))"
        ;;
    multiplication)
        read -p "Enter first number: " a
        read -p "Enter second number: " b
        echo "Multiplication: $((a * b))"
        ;;
    division)
        read -p "Enter first number: " a
        read -p "Enter second number: " b
        echo "Division: $((a / b))"
        ;;
    modulus)
        read -p "Enter first number: " a
        read -p "Enter second number: " b
        echo "Modulus: $((a % b))"
        ;;
    *)
        echo "Invalid operation"
        ;;
esac
```

**Note:** Always use `;;` to end each matching block. The `*)` pattern is used as the default case when none of the other patterns match.
