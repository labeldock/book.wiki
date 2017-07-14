# Git config
## alias
~/.gitconfig
```shell
[alias]
    s = status
    b = !git branch $1
    ss  = !git branch && git status
    aa  = git add --all
    c   = !git commit -m $1
    ca  = !git commit -am $1
    am  = commit --amend
    u   = !git push $1
    r   = rebase
    d   = !git pull $1
    g   = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative
