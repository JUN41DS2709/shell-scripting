## 02. Special Variables in Bash

Special variables are predefined variables in Bash that provide information about the script, its arguments, processes, and command execution status.

### Special Variables and Their Uses

| Variable | Description |
|---|---|
| `$0` | Prints the script name or path. |
| `$1` | Prints the first argument passed to the script. |
| `$2` | Prints the second argument passed to the script. |
| `$@` | Prints all arguments passed to the script. |
| `$#` | Prints the total number of arguments. |
| `$$` | Prints the process ID (PID) of the current Bash process. |
| `$*` | Expands all arguments as a single word when quoted. |
| `$?` | Returns the exit status of the last executed command (`0` means success). |
| `$!` | Prints the PID of the most recently executed background job. |
| `$_` | In this context, represents the last argument of the previous command. |

### Example

```bash
#!/bin/bash

echo "Script name: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "All arguments: $@"
echo "Number of arguments: $#"
echo "Script process ID: $$"
echo "All arguments as a single word: $*"
echo "Exit status of last command: $?"
echo "PID of background job: $!"
echo "Last argument of previous command: $_"
```

### Practical Example

Let's say we execute the script using:

```bash
bash script.sh junaid 25
```

The arguments are:
- `$0` → `script.sh`
- `$1` → `junaid`
- `$2` → `25`
- `$#` → `2`
- `$@` → `junaid 25`

### Important Notes

- `$@` and `$*` behave differently when enclosed in double quotes. `"$@"` preserves each argument as a separate word, whereas `"$*"` combines them into one word.
- `$?` should be checked immediately after the command whose exit status you want to examine, because another command will overwrite it.
- `$!` is useful when working with background processes.
- `$$` identifies the current Bash process.
