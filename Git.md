##push an existing repository from the command line
```
git remote add origin https://github.com/user/repo.git
git push -u origin master
```

Ref: [Adding a remote](https://help.github.com/articles/adding-a-remote/)

##[A collection of .gitignore templates](https://github.com/github/gitignore)

##只想要最新的資料，不需要版控舊版資本資料時，可以利用 depth 參數，像是

git clone --depth 1 https://github.com/github/gitignore.git
