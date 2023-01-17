## Command line starters

Open new session with name
```bash
tmux new -s session-name
```
Join to session
```bash 
tmux a -t session-name
```
Kill server - fixes usually 
```bash
tmux kill-server
```

Kill session
```bash
tmux kill-session -t session-name
```
## Inside tmux
Horizontal split
```
Ctrl + b + "
```
Vertical split
```
Ctrl + b + %
```
Rename session
```
Ctrl + b + $
```
Show time
```
Ctrl + b + t
```
#### Windows
Kill window
```
Ctrl + b + &
```
New window
```
Ctrl + b + c
```
Next window
```
Ctrl + b + n
```
#### Copy-Paste 
```
Ctrl + b + [ # to into copy-paste mode
Ctrl Space   # start selecting
Alt + W      # copy text
Ctrl + b + ] # paste text
```
Mouse
And make sure that you have set -g mouse on in your .tmux.conf file, and that you have sourced the file. You really don't need the other conf line in the question.

### Resizing
```
:resize-pane -D (Resizes the current pane down)
:resize-pane -U (Resizes the current pane upward)
:resize-pane -L (Resizes the current pane left)
:resize-pane -R (Resizes the current pane right)
:resize-pane -D 10 (Resizes the current pane down by 10 cells)
:resize-pane -U 10 (Resizes the current pane upward by 10 cells)
:resize-pane -L 10 (Resizes the current pane left by 10 cells)
:resize-pane -R 10 (Resizes the current pane right by 10 cells)
```

#### Scrolling
To scroll within history of the output You would use ^b + [ You can then use M+V to page up and ^V to page down. I don't know if You can use the real PgUp and PgDown though. My terminal does not send these keys to the tmux. Instead it scrolls itself and not the tmux history.