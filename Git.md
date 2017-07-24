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
    ai = add -p
    cc = commit -am
    cm = commit -m
    un = diff
    in = diff --cached
    g  = log --graph --pretty=format:'%C(dim)%h - %ad%C(reset)%C(bold red)%d%C(reset)%C(dim green) - %an<%ae>%n          %C(reset)%s%C(reset)' --abbrev-commit --date=iso
    ga = !git log --graph --pretty=format:'%C(dim)%h - %ad%C(reset)%C(bold red)%d%C(reset)%C(dim green) - %an<%ae>%n          %C(reset)%s%C(reset)' --abbrev-commit --date=relative --author=$1 && false &&
    gg = log --graph --pretty=format:'%C(dim)%h - %ad%C(reset)%C(bold red)%d%C(reset)%C(dim green) - %an<%ae>%n          %C(reset)%s%C(reset)' --abbrev-commit --date=relative --remotes=*
    gga= !git log --graph --pretty=format:'%C(dim)%h - %ad%C(reset)%C(bold red)%d%C(reset)%C(dim green) - %an<%ae>%n          %C(reset)%s%C(reset)' --abbrev-commit --date=relative --remotes=* --author=$1 && false &&
```