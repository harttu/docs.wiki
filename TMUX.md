## Command line starters

Open new session with name
```bash
tmux new -s session-name
```
Join to session
```bash 
tmux a -t session-name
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