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

# 커서
```
" 몇 줄씩 앞뒤로 이동
shift+]
shift+[

" 단어 첫글자로 이동하기, 화이트스페이스 단위
w
W

" 백워드 방향으로 단어의 첫글자로, 화이트스페이스 단위
b
B

" 문서의 맨앞, 맨끝
gg
G

" 찾기 (n이나 N으로 다음/이전 찾기)
/단어

" 들여쓰기, 내어쓰기
shift >>
shift <<

" 커서의 위치를 기준으로 행을 이동
z<CR>
z.
z-
"

" 다음 이전 페이지, 절반만큼만
Ctrl + f
Ctrl + b
Ctrl + u
Ctrl + d
```

# 찾기
```
" 줄
:10

" 문자 첫번째, 끝
/word
?word

" 다음찾기, 역방향
n
N

" 바꾸기, 찾고바꾸기, 케이스무시
:%s/foo/bar
:%s/foo/bar/c
:%s/foo/bar/i
```


# window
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

" 현재 커서가 위치한 창을 전체화면으로, 풀기
:only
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
" 이전 명령어를 다시 실행
.

" 되돌리기 ,되돌긴걸 되돌리기
u
ctrl-r

" 함수 범위 파악
%

" 명령어 수행
:!ls 

" 명령의 결과를 편집에 넣음
:r !ls

" 숫자를 증감
Ctrl + A 
Ctrl + X


```


vim-multiple-cursors
```
" 지우고 시작
Ctrl-n c
" 커서 끝에서 시작
Ctrl-n v 
" 커서 앞에서 시작
Ctrl-n b 
```

.vimrc
```
if &compatible
  set nocompatible
endif
set runtimepath+={path to dein.vim directory}

if dein#load_state({path to plugin base path directory})
  call dein#begin({path to plugin base path directory})

  call dein#add({path to dein.vim directory})
  call dein#add('Shougo/neocomplete.vim')
  ...

  call dein#end()
  call dein#save_state()
endif

filetype plugin indent on
syntax enable
```