# Git config
## alias
~/.gitconfig
```shell
[alias]
    s = status
    b = !git branch $1
    ss  = !git branch && git status
    aa  = !git add --all $1
    cm  = !git commit -m $1
    cam = !git commit -am $1
    c   = !git checkout $1
    u   = !git push $1
    r   = rebase
    d   = !git pull $1
    g   = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative
```