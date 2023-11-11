# Editor Tricks

- ctrl + c = clears line
- ctrl + t = opens new tab in terminal

# Commands

- ls = list out items
- cd = change directory
- touch = means to create

# .zshrc

- Run `touch ~/.zshrc` to create the file if it does not already exist. Nothing happens if it already exists.
- Run `cat ~/.zshrc` to print out contents of file in terminal window.
- Run in terminal `open ~/.zshrc -e` to open file in default text editor to see above changes saved.
- Run `source ~/.zshrc` to reload file contents in current current terminal instance.

# Text Editors

- Nano is a built in text editor that can be used via `nano [filename]`.

# Executable Shell Script

Create a new file with the following contents and call it `hello_world`:

```
#!/bin/bash

# This is a script.

echo 'Hello World!'
```

- In a terminal, run `ls -l hello_world` and note it does not have permission to execute.
- Grant permission via `chmod 755 hello_world`.
    - 755 for scripts that everyone can execute
    - 700 for scripts that only the owner can execute
- Now run the script: `./hello_world`