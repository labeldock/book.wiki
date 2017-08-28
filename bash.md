# bash

## profile
~/.bash_profile

## alias
예제
```
alias fi='vim $(fzf)'
```

## && 연산자
~ 가 있으면 실행 예제
```
[[ -s "$HOME/.rvm/scripts/rvm" ]] && source "$HOME/.rvm/scripts/rvm"
[ -f /usr/local/etc/bash_completion ] && . /usr/local/etc/bash_completion
```