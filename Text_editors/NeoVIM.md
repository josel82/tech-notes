# NeoVIM

Run NeoVIM
```
nvim myTextFile
```


## NVChad Plugin

### Cheat Sheet
`[Space + c + h]`

### Loading Plugings
```
:Lazy
```
### Change colour theme
`[Space] + t + h`

### Syntax Highlighting via Treesitter

Install a language
```
:TSInstall <language>
```
You can use `[TAB]` if you are unsure and get a list of options

### Find file menu
`[Space] + f + f`

### Open the file tree
`[Ctrl] + n`
#### Create a new file
`a`
#### Rename a file
`r`
#### Copy a file
`c`
#### Paste a file
`p`
#### Delete a file
`d`
### Navigate to files within your buffers
`[Space] + f + b`
#### Move forward
`[TAB]`
#### Move backward
`[SHIFT] + [TAB]`

Close a buffer
Within the buffer press:
`[Space] + x`

### Creating a tab
```
:tabnew
```

Tabs and buffers are different

### Split windows
Horizontally `sp`
Vertically `vsp`

#### Navigate through windows
`[Ctrl] + h
`[Ctrl] + j
`[Ctrl] + k`
`[Ctrl] + l`

#### Exit a window
`[Ctrl] + w +q`

### Working with text
### Delete from the cursor to the begging of the file
`d + d + g`
### Delete from the cursor to the end
`d + [Shift] + g`

### Pasting into files preserving the right formatting 
```
:set paste
```
Then get into "Insert Mode", finally paste with `[Cmd] + v`

### Basic Cut and Paste
- **Cut a line**: Press `dd`. This deletes the line but stores it in the unnamed register. 
- **Paste after**: Press `p` to insert the cut text below the cursor. 
- **Paste before**: Press `P` to insert the cut text above the cursor. 
- **Cut multiple lines**: Press `3dd` to cut three lines, or use visual mode (`V`) to select lines, then `d`. 
### Copying and Pasting
- **Copy a line**: Press `yy`. 
- **Copy multiple lines**: Press `3yy` or select with `V` then `y`. 
- **Paste**: Use `p` or `P` as described above.