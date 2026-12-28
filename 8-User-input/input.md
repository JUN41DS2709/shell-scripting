# Taking User Input in Bash

## Definition

The `read` command is used in Bash scripting to take input from the user and store it in a variable.

## 1. Taking User Input Using `read`

```bash
read name
echo "$name"
```

### Explanation

- `read` → Takes input from the user.
- `name` → Variable that stores the input.
- `echo "$name"` → Displays the stored input.

## 2. Taking User Input Using `-p`

```bash
read -p "Enter a name: " name
echo "Name is $name"
```

### Explanation

- `read` → Takes input from the user.
- `-p` → Displays a prompt message before taking input.
- `"Enter a name: "` → Message displayed to the user.
- `name` → Variable that stores the input.
- `echo` → Displays the entered name.
