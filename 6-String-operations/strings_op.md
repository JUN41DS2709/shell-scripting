# String Testing Operators in Bash

## Definition

In Bash scripting, `-n` and `-z` are **string testing operators**. They check whether a string is empty or not.

## 1. `-n` (String is NOT Empty)

Checks whether a variable contains at least one character.

### Example

```bash
age="25"

[ -n "$age" ]
echo "$?"
```

**Output:**

```text
0
```

### Why?

- `age` contains `25`.
- `-n` checks whether the string has a non-zero length.
- The condition is true, so the exit status is `0`.

## 2. `-z` (String is Empty)

Checks whether a variable has zero characters.

### Example

```bash
age1=""

[ -z "$age1" ]
echo "$?"
```

**Output:**

```text
0
```

### Why?

- `age1` is empty.
- `-z` checks whether the string length is zero.
- The condition is true, so the exit status is `0`.

## Comparison Table

| Operator | Meaning | True When |
|---|---|---|
| `-n` | Not empty | String has characters |
| `-z` | Zero length | String is empty |

## Important Note: Exit Status

In Bash:

- `0` → Success (condition is true).
- `1` → Failure (condition is false).

`echo "$?"` displays the exit status of the previously executed command.
