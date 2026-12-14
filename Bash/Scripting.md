# Scripting

## Shebang
standard shebang
```bash
#/bin/bash
```
Best practice (Will work in most systems)
```bash
#!/usr/bin/env bash
```

## Loops
### For Loop
```bash
for thing in foo bar bas bat bau bav baw bax bay baz; do
	echo "thing is $thing"
done
```

## Get user input 
The `read` command will prompt you for an input
```bash
read -p 'Enter your name: ' name
echo "Hello $name"
```
You can pipe into this script.
```bash
echo jose | greeting
```
In this case base won't prompt you because it get the input directly from standard input

### Conditional expressions
Read the help pages for help
```bash
help test
```
or 
```bash
help '['
```
or (better command)
```bash
help '[['
```

### Arguments
Arguments passed to a script are accessible with the `$1`, `$2`, `$3`, etc, variables.
e.g. 
`./greeting`
```bash
for name in $1 $2 $3; do
	echo "Hello $name"
done
```
In cases where we cannot predict the number of arguments we can loop through all the arguments as follows:
```bash
for name in $@; do
	echo "Hello $name"
done
```

`$#` : Number of arguments passed
`$@` : array containing the arguments

## Handling user input with getopts
`getopts` is a command that comes built-in with Bash. It is **designed to help manage the command line options and arguments that are provided to a script or function**. [KodeKloud](https://kodekloud.com/blog/bash-getopts/)

### Basic structure of `getopts`

The `getopts` command has a relatively simple syntax:

```shell
getopts optstring name [args]
```

Here's a breakdown of the syntax components:

- **optstring**: This is a string of characters that are recognized as valid options. Each character in the string represents an option that the script expects to receive. If a character is followed by a colon, it indicates that this specific option requires an argument. For example, an optstring of `abc` would mean the script is looking for options `-a`, `-b`, and `-c` without any arguments. However, if the optstring is `a:bc`, it means the script is looking for options `-a`, `-b`, and `-c`, but only `-a` requires an argument.
- **name**: This is a variable that `getopts` uses to store the current option that it is processing. While this variable can technically be any name you want, it's conventionally named `opt` or `option`.
- **[args]**: These are optional. If provided, `getopts` will parse these arguments instead of the positional parameters. [KodeKloud](https://kodekloud.com/blog/bash-getopts/)

## Arrays
### Indexed array
```bash
# Declare an array
array=(foo bar baz)

#Loop through the array
for name in "${array[@]}"; do
	echo $name
done

echo "${array[0]}" # foo
echo "${array[1]}" # bar
echo "${array[2]}" # baz
echo "${array[@]}" # foo bar baz (Iterable)
echo "${array[*]}" # foo bar baz (Non iterable - stringifies)
echo "${array[-1]}" # baz
```

```bash
idx=2

echo "${array[idx]}" # baz
```

Indexed arrays can be declared explicitly
```bash
declare -a array=(bar, foo, baz)

#This is valid too
declare -a array
array=(bar, foo, baz)
```

### Associative arrays
```bash
declare -A fullname
fullname["firstname"]=Jose
fullname["lastname"]=Padilla

# Looping through the values
for name in "${fullname[@]}"; do
	echo $name
done

# Looping through the keys
for key in "${!fullname[@]}"; do
	echo $key
done

# Looping through both
for key in "${!fullname[@]}"; do
	value = ${fullname[$key]}
	echo "Got $key=$value"
done

```

