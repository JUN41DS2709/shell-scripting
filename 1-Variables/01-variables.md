## 01. Variables

Variables are used to store data that can be accessed and reused throughout a Bash script.

### 1. User-Defined Variables

User-defined variables are variables created and defined by the user.

**Example:**

```bash
name="junaid"
```

### 2. System-Defined Variables

System-defined variables are variables that are already available in the shell environment.

You can use the `env` command to view exported environment variables.

**Example:**

```bash
PWD=/home/JD
```

Here, `PWD` represents the current working directory.

### 3. Accessing Variables

To access the value of a variable, we use the **`$` symbol** followed by the variable name.

**Syntax:**

```bash
$variable_name
```

**Example:**

```bash
name="junaid"
echo "$name"
```

**Output:**

```text
junaid
```

Another example using environment variables:

```bash
echo "$PWD"
echo "$USER"
```

Here:
- `$PWD` – Displays the current working directory.
- `$USER` – Displays the current username.

### 4. Practical Application: Reconnaissance

How can hackers use Bash and system-defined variables for reconnaissance?

Environment variables can help identify information about the current system and the user executing a script.

**Example:**

```bash
#!/bin/bash

echo "Current user: $USER"
echo "Home directory: $HOME"
echo "Shell: $SHELL"
echo "User ID (0 = root): $UID"
echo "[*] Starting recon on $HOSTNAME as $USER"
echo "[*] Current directory: $PWD"
echo "[*] Bash version: $BASH_VERSION"
```

**Practical application:**

These variables can help security professionals identify:
- The current logged-in user.
- The user's home directory.
- The shell being used.
- Whether the current user has root privileges.
- The system hostname.
- The current working directory.
- The Bash version.

**Note:** `$UID` represents the numeric user ID. A value of `0` indicates the root user.
