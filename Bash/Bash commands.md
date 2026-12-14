# Bash commands
#Bash 

#### Get the exit status of the last executed command
```bash
$?
```

#### Test command
This command checks if a expression is true or false. It returns 0 if the exprecion is true or 1 if the expresion is false
e.g.

```bash
test 5 = 4 && echo "True" || echo "False"
```
Output: False

```bash
test 5 = 5 && echo "True" || echo "False"
```
Output: True

```bash
[ "John" -ne "Phil" ] && echo $? || echo $?  
```
Output: 0

`[ expression ]` is another way to write `test expression`

##### Comparison operators
| Operator | Description | Operator|
|---|---|---|
| -lt | Less than | < |
| -gt | Greater than | > |
| -le | less or equal than | <= |
| -ge | greater or equal than | >= |
| -eq | equal | == |
| -ne | not equal | != |
| Work with [ ] and \[[ ]] | | Work only with \[[ ]] |   

##### String operators
| Operator | Description |
|---|---|
| -n | returns 0 if string is not empty or 1 if empty |
| -z | returns 0 if string is empty or 1 if not empty |

##### File directory operators
| Operator | Function |
|---|---|
| -e | File/directory exists |
| -f | is a file |
| -G | file exists and is owned by effective group ID |
| -d | is a directory |
| -s | file size greater than 0 |
| -L | is a symbolic link |
| -O | file exists and is owned by effective user ID |
| -S | is a socket |
| -r | file is readable |
| -w | file is writable |
| -x | file is executable |

##### Boolean operators
| Operator | Function |
|---|---|
| && | AND |
| \|\| | OR |
| ! | NOT |

## Useful commands
### Print the name of your system
```bash
uname
```

```bash
uname -a
```

### Command history
```bash
history
```

### Go to the previous directory
```bash
cd -
```

### Command type
```bash
type ls
```
Will tell you whether a particular command is built-in to bash or not
```bash
type -a echo
```
Some times commands can have more than on type, with -a flash you'll get to see all types

### List all of bash builtin commands
```bash
compgen -b
```

### File command
This command will tell you what type a particular file is
```bash
file helloWorld.txt
```

```bash
file *.txt
```

```bash
file /bin/rm
```

### Translate command
```bash
echo $PATH | tr : '\n'
```
In this particular example the `tr` command will translate `:` into a new line (very useful)


### Getting help
Use `man` for external programs
```bash
man vim
```

Use `help` for builtin commands
```
help ls
```
Not sure what type a particular command is? use the `type -a` command


### grep
example
```bash
grep dave /usr/share/dict/words
```

Match the beginning of the line
```bash
grep '^dave' /usr/share/dict/words
```

Match the end of the line
```bash
grep 'ly$' /usr/share/dict/words
```

Find "hello" and also show one line after 
```bash
grep -A1 'hello' file.txt
```

Find "hello" and also show one line before 
```bash
grep -B1 'hello' file.txt
```

Case insensitive
```bash
grep -i 'hello' file.txt
```

### Syntax Checker
Thins command will check a bash script without running it (super useful)
```bash
bash -n 
```

### Exit code
Print the exit code of the last command you have run
```bash
echo $?
```

## Shortcuts

| Command | Shortcut |
| ------- | -------- |
| clear   | Ctrl + l |



