# GIT

Gitin SSH debug
```bash
GIT_SSH_COMMAND="ssh -v" git clone example
```

## Size of the repo 
(https://stackoverflow.com/questions/8185276/find-size-of-git-repository)

For different ideas of "complete size" you could use:
```bash
git bundle create tmp.bundle --all
du -sh tmp.bundle
Close (but not exact:)

git gc # garbage collector
du -sh .git/
```
## Some workflows
```bash
git status
git reset 
git add . -A
git commit -m "COMMIT TEXT"
git push origin master
git log
```
## Misc.
Deletes untracked objects
```bash
git prune
```
## Editing the .gitignore file
```bash
nano .gitignore
Run git rm -r --cached . 
Run git add . 
git commit -m "Commit message" or just git commit or continue working.
```

## .gitignore
Some examples

```bash
data/*
!data/labels.txt
!data/train.txt
!data/test.txt
!data/dev.txt
germeval-model/
venv/
logs/*
s800/*
s800Data
models/*
venv_transformers_/*
runs/*
jupyter.*
```
