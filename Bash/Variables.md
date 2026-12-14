# Variables

## ENV Variables

| Variable  | Contents                          | Equivalent command |
| --------- | --------------------------------- | ------------------ |
| $PWD      | Print working directory           | pwd                |
| $USER     | current user                      | whoami             |
| $SHELL    | the shell you are currently using |                    |
| $HOSTNAME |                                   |                    |
| $MACHTYPE |                                   |                    |
|           |                                   |                    |
## Set a variable with the output of a command
Legacy
```bash
sysname=`uname -a`
```
Current syntax
```bash
sysname=$(uname -a)
```

