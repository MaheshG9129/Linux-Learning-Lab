# Users and Permissions

Linux permissions control what different users can do with files and directories.

## Permission Classes

- `u` — owner (user)
- `g` — group
- `o` — others
- `a` — all classes

## Permission Types

- `r` — read
- `w` — write
- `x` — execute

## chmod

Symbolic examples:

```bash
chmod u+x script.sh
chmod g-w file.txt
chmod o+r file.txt
```

Numeric permissions use:
- read = 4
- write = 2
- execute = 1

For example, `chmod 644 file.txt` means owner can read/write and group/others can read.

## chown

`chown` changes file ownership. Ownership changes may require administrator privileges. Practise only in your own test directory and understand a command before using `sudo`.