# VIM

### Tab-hell
```vim
:set tabstop=4
:set shiftwidth=4
:set expandtab
```

### VIM: vasemmalle uusi split ikkuna
Ctrl + w ja v

### VIM vasempaan ikkunaan siirtyminen
Ctrl + w
will match and print all he lines that matches the criteria

### Vim: Replace mode, similar to Insert mode
Shift R

### Vim: Visual Block mode, Visual Mode, Visual Line Mode
Ctrl V, V, Shift V, Exit ESC

### Vim: Visual Block Mode, Change text, Replace text, Append, Insert
I - insert to the left, 
A appends to the right, 
c change text, 
d delete text, 
r replace text

# See difference of two files in Vim
```bash
vimdiff firstFile.txt secondsFile.txt
```
:s/foo/bar/g
Find each occurrence of 'foo' (in the current line only), and replace it with 'bar'.
:%s/foo/bar/g
Find each occurrence of 'foo' (in all lines), and replace it with 'bar'.
:%s/foo/bar/gc
Change each 'foo' to 'bar', but ask for confirmation first.
:%s/\<foo\>/bar/gc
Change only whole words exactly matching 'foo' to 'bar'; ask for confirmation.

Search and replace but ask first
```vim
:%s/foo/bar/gc
```

### vimdiff
You can use the following basic commands to merge:
```vim
do %- Get changes from other window into the current window.
dp %- Put the changes from current window into th
```

### Toggle autoindent when you paste code
```vim
:set paste
```
Then paste your code. Note that the text in the tooltip now says -- INSERT (paste) --.

After you pasted your code, turn off the paste-mode, so that auto-indenting when you type works correctly again.
```vim
:set nopaste
```
However, I always found that cumbersome. That's why I map <F3> such that it can switch between paste and nopaste modes while editing the text! I add this to .vimrc
```vim
set pastetoggle=<F3>
```