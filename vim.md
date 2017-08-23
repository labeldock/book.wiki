#rc
~/.vimrc

```
" Syntax Highlighting
if has(“syntax”)
    syntax on
endif

" 자동 들여쓰기
set autoindent
set cindent

" Tab 너비
set ts=4

" 자동 인덴트할 때 너비
set shiftwidth=4

" 넘버
set nu

" 컬러테마
colorscheme 'jellybeans'

" 상태바 표시를 항상한다
set laststatus=2
set statusline=\ %<%l:%v\ [%P]%=%a\ %h%m%r\ %F\

" 검색어 하이라이팅
set hlsearch

" 작업 중인 파일 외부에서 변경됬을 경우 자동으로 불러옴
set autoread
```

#window
```
" 윈도우 높이 조정 (resize)
:resize 10
:res +5

" 윈도우 크기조정 상,하,좌,우
Ctrl-w +
Ctrl-w -
Ctrl-w <
Ctrl-w >

Ctrl-w 10 > 

" 크기를 균등하게 조정
Ctrl-w =
```

#

```
" 함수 범위 파악
%
```