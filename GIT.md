# GIT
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
