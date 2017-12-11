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
암호를 매번 입력하는 번거로움으로 인해 authenticate 정보를 캐쉬 시킬 수 있다.<br>
참조 : https://stackoverflow.com/questions/5343068/is-there-a-way-to-skip-password-typing-when-using-https-on-github

```shell
# 무제한
git config credential.helper cache

# 시간제한
git config credential.helper "cache --timeout=3600"

# 글로벌 옵션
git config --global credential.helper cache
```

## Command

### 브런치 따기 / 지우기
```sh
# 따기
git branch feature/new
# 지우기
git branch -d feature/new
# 따면서 브런치 바꾸기
git checkout -b feature/new
```

### 리모트에 올리거나 내리기
```sh
# git push <remote> <branch>
git push origin feature/new

```

## alias
~/.gitconfig
```shell
[alias]
    di = status -sb
    s = !git branch -a && git status
    ss = git status && !git branch -r
    ch = checkout
    aa = add --all
    ai = add -p
    cm = commit -mgit
    un = diff
    in = diff --cached
    undo = reset HEAD^
    i = !git config --list | grep
    g  = log --graph --pretty=format:'%C(dim)%h - %C(reset)%ad %C(bold blue)(%cr)%C(bold red)%d%C(reset)%n           %C(reset)%s%C(reset)%n           %C(dim green)%an<%ae>%n' --abbrev-commit --date=iso
    gr = !git log --graph --pretty=format:'%C(dim)%h - %C(reset)%ad %C(bold blue)(%cr)%C(bold red)%d%C(reset)%n           %C(reset)%s%C(reset)%n           %C(dim green)%an<%ae>%n' --abbrev-commit --date=iso --grep=$1 && false &&
    ga = !git log --graph --pretty=format:'%C(dim)%h - %C(reset)%ad %C(bold blue)(%cr)%C(bold red)%d%C(reset)%n           %C(reset)%s%C(reset)%n           %C(dim green)%an<%ae>%n' --abbrev-commit --date=iso --author=$1 && false &&
    gg = log --graph --pretty=format:'%C(dim)%h - %C(reset)%ad %C(bold blue)(%cr)%C(bold red)%d%C(reset)%n           %C(reset)%s%C(reset)%n           %C(dim green)%an<%ae>%n' --abbrev-commit --date=iso --remotes=*
    gga= !git log --graph --pretty=format:'%C(dim)%h - %C(reset)%ad %C(bold blue)(%cr)%C(bold red)%d%C(reset)%n           %C(reset)%s%C(reset)%n           %C(dim green)%an<%ae>%n' --abbrev-commit --date=iso --remotes=* --author=$1 && false &&
    ggr= !git log --graph --pretty=format:'%C(dim)%h - %C(reset)%ad %C(bold blue)(%cr)%C(bold red)%d%C(reset)%n           %C(reset)%s%C(reset)%n           %C(dim green)%an<%ae>%n' --abbrev-commit --date=iso --remotes=* --grep=$1 && false &&
```