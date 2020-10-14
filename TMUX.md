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
