# Git
## Useful Commands
Git find file history (for example a deleted file): `git log --all --full-history -- "**/<FILENAME>*"`


## Git Partial Merge
You could also just grab config.xml from the development branch: 
```
git checkout testing 
git checkout development -- config.xml 
```
> That'll get you the same version of config.xml that exists in the development branch, but note that it won't pull in the history of changes to the file. *Source: [https://stackoverflow.com/questions/4315948/git-partial-merge-not-whole-branch](https://stackoverflow.com/questions/4315948/git-partial-merge-not-whole-branch)*



## Git Stage (add) only deleted Files
```
git ls-files --deleted | xargs git add
```