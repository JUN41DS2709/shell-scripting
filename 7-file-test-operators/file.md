# File Test Operators in Bash

## Definition

File test operators are used in Bash scripting to check the properties of files and directories, such as whether they exist, are readable, writable, or executable.

## Types of File Test Operators

```bash
-e  # Checks whether a file or directory exists.
-f  # Checks whether it is a regular file.
-d  # Checks whether it is a directory.
-r  # Checks whether it is readable.
-w  # Checks whether it is writable.
-x  # Checks whether it is executable.
```

## Examples

### 1. Checking Whether a File Is a Regular File

```bash
[ -f "$file" ] && echo "regular file" || echo "not a regular file"
```

### 2. Checking Whether a Path Is a Directory

```bash
[ -d "$file" ] && echo "is a directory" || echo "not a directory"
```

### 3. Checking Whether a File Is Readable

```bash
[ -r "$file" ] && echo "readable" || echo "not readable"
```

### 4. Checking Whether a File Is Writable

```bash
[ -w "$file" ] && echo "file is writable" || echo "file is not writable"
```

### 5. Checking Whether a File Is Executable

```bash
[ -x "$file" ] && echo "file is executable" || echo "file is not executable"
```

## Practical Example

### Script: `bash.sh`

```bash
#!/bin/bash

file=$1

if [ -e "$file" ]; then
    echo "file exists"

    [ -f "$file" ] && echo "regular file" || echo "not a regular file"

    [ -d "$file" ] && echo "is a directory" || echo "not a directory"

    [ -r "$file" ] && echo "readable" || echo "not readable"

    [ -w "$file" ] && echo "file is writable" || echo "file is not writable"

    [ -x "$file" ] && echo "file is executable" || echo "file is not executable"

else
    echo "file does not exist"
fi
```

### Explanation

- `file=$1` → Stores the first command-line argument in the `file` variable.
- `if [ -e "$file" ]` → Checks whether the specified path exists.
- `-f` → Checks whether the path is a regular file.
- `-d` → Checks whether the path is a directory.
- `-r` → Checks whether the path is readable.
- `-w` → Checks whether the path is writable.
- `-x` → Checks whether the path is executable.
- `else` → Executes when the specified path does not exist.
- `fi` → Ends the conditional statement.

### Running the Script

```bash
./bash.sh test.txt
```

## Important Notes

- `-e` checks for the existence of both files and directories.
- `-f` specifically checks for regular files, not directories.
- `-d` specifically checks for directories.
- `-r`, `-w`, and `-x` check whether the current process has read, write, and execute access respectively.
- Always quote variables like `"$file"` to prevent problems with spaces or empty values.
