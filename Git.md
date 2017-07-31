# Git config

## user setting
```shell
# global 
git config --global user.email "you@example.com"
git config --global user.name "내 이름"

# repo
git config user.email "you@example.com"
git config user.name "내 이름"
```

## athenticate cache
참조 : https://stackoverflow.com/questions/5343068/is-there-a-way-to-skip-password-typing-when-using-https-on-github

```shell
# 무제한
git config credential.helper cache

# 시간제한
git config credential.helper "cache --timeout=3600"

# 글로벌 옵션
git config --global credential.helper cache
```

## alias
~/.gitconfig
```shell
[alias]
    sb = status -sb
    s = !git branch && git status
    n = !git branch $1 || git checkout -b
    b = branch
    ch = checkout
    db = branch -d
    aa = add --all
    ai = add -p
    acm = !git add --all && commit -am
    cm = commit -m
    un = diff
    in = diff --cached
    undo = reset HEAD^
    i = !git config --list | grep
    g  = log --graph --pretty=format:'%C(dim)%h - %ad%C(reset)%C(bold red)%d%C(reset)%C(dim green) - %an<%ae>%n          %C(reset)%s%C(reset)' --abbrev-commit --date=iso
    gr = !git log --graph --pretty=format:'%C(dim)%h - %ad%C(reset)%C(bold red)%d%C(reset)%C(dim green) - %an<%ae>%n          %C(reset)%s%C(reset)' --abbrev-commit --date=iso --grep=$1 && false &&
    ga = !git log --graph --pretty=format:'%C(dim)%h - %ad%C(reset)%C(bold red)%d%C(reset)%C(dim green) - %an<%ae>%n          %C(reset)%s%C(reset)' --abbrev-commit --date=iso --author=$1 && false &&
    gg = log --graph --pretty=format:'%C(dim)%h - %ad%C(reset)%C(bold red)%d%C(reset)%C(dim green) - %an<%ae>%n          %C(reset)%s%C(reset)' --abbrev-commit --date=iso --remotes=*
    gga= !git log --graph --pretty=format:'%C(dim)%h - %ad%C(reset)%C(bold red)%d%C(reset)%C(dim green) - %an<%ae>%n          %C(reset)%s%C(reset)' --abbrev-commit --date=iso --remotes=* --author=$1 && false &&
    ggr= !git log --graph --pretty=format:'%C(dim)%h - %ad%C(reset)%C(bold red)%d%C(reset)%C(dim green) - %an<%ae>%n          %C(reset)%s%C(reset)' --abbrev-commit --date=iso --remotes=* --grep=$1 && false &&
```