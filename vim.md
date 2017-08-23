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
" 현재 파일을 두개의 수평창으로 나눔
ctrl+w s 
" 현재 파일을 두개의 수직창으로 나눔
ctrl+w v

" 다른 파일을 윈도우로 나눔
:vsp foo.md
:sp foo.md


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

# 비주얼 모드
```
" 비주얼 모드 시작
ctrl+v

" 블럭복사
y
" 블럭삭제
d
" 범위 자동정렬
=
```

#유틸

```
" 되돌리기 ,되돌긴걸 되돌리기
u
ctrl-r

" 함수 범위 파악
%

" 명령어 수행
:!ls 

" 명령의 결과를 편집에 넣음
:r !ls


```

