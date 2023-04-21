# VIM

### Macro basics
Here are the steps to convert your lines of text into the desired format using a Vim macro:

-    Open the text file in Vim by typing vim filename in the terminal, replacing "filename" with the name of your file.
-    Navigate to the first line of your text.
-    Press q to start recording a macro. Choose a register to store the macro by pressing any letter key, for example, a. This will start recording the macro in register a.
-    Press I to enter insert mode at the beginning of the line.
-    Type a double quotation mark " and press Esc to return to normal mode.
-    Press $ to navigate to the end of the line.
-    Press a to enter insert mode after the last character of the line.
-    Type a double quotation mark " followed by a comma ,.
-    Press Esc to return to normal mode.
-    Press j to move to the next line.
-    Press q again to stop recording the macro.
-    Now you can apply the macro to the remaining lines. If you have N-1 more lines to process, type N-1@a (replacing N with the total number of lines). This command will execute the macro stored in register a for the next N-1 lines.

Converted to .vimrc file
```vim
let @a='I"<Esc>A",<Esc>j'
```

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