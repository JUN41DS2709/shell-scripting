# Conditional Statements in Bash

## Definition

Conditional statements allow a Bash script to make decisions based on whether a given condition is true or false.

## Keywords Used in Conditional Statements

- `if` → Starts the condition.
- `then` → Starts the commands to execute if the condition is true.
- `else` → Executes when the condition is false.
- `elif` → Checks another condition if the previous condition is false.
- `fi` → Ends the `if` statement.

## Example

```bash
#!/bin/bash

age=$1

echo "You must be above 18 to enter"

if [ "$age" -ge 18 ]; then
    echo "You can enter"
else
    echo "Minors are not allowed"
fi
```

### Explanation

- `age=$1` → Stores the first command-line argument in the `age` variable.
- `if` → Checks whether the condition is true.
- `[ "$age" -ge 18 ]` → Checks whether the age is greater than or equal to 18.
- `then` → Executes the following command if the condition is true.
- `else` → Executes the alternative command if the condition is false.
- `fi` → Marks the end of the conditional statement.

### Running the Script

```bash
./script.sh 20
```

**Output:**
```text
You must be above 18 to enter
You can enter
```

```bash
./script.sh 16
```

**Output:**
```text
You must be above 18 to enter
Minors are not allowed
```
