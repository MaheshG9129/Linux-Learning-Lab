# File Management

## Common Commands

| Command | Purpose |
|---|---|
| `mkdir folder` | Create a directory |
| `mkdir -p a/b` | Create parent directories as needed |
| `touch file.txt` | Create an empty file or update its timestamp |
| `cat file.txt` | Display file contents |
| `echo "text"` | Print text |
| `cp source destination` | Copy a file |
| `cp -r source destination` | Copy a directory recursively |
| `mv source destination` | Move or rename a file/directory |

## Redirection

- `>` writes output to a file, replacing existing contents.
- `>>` appends output to the end of a file.

Example:

```bash
echo "First line" > notes.txt
echo "Second line" >> notes.txt
cat notes.txt
```

## Safe Practice

Create a dedicated practice directory and work only inside it. Before using `cp` or `mv`, check the source and destination with `pwd` and `ls`.