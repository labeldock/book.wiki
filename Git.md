# Git config
## alias
~/.gitconfig
```shell
[alias]
    di = status -sb
    s = !git branch && git status
    n = !git branch $1 || git checkout -b
    b = branch
    ch = checkout
    db = branch -d
    aa = add --all
    ai = add -i
    cc = !git commit -am
    cm = !git commit -m
    g  = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative
    ga = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative --author=
    gg = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative --remotes=*
    gga= log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative --remotes=* --author=
```
## default user
~/.gitconfig
```shell
    name = AHN HOJUNG
    email = labeldock@me.com
```