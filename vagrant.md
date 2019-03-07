## 설치
### OSX 기본 설치
- brew cask install virtualbox
- brew cask install vagrant

### 컴플리션
- brew install vagrant-completion

### OSX 메뉴바 설치
확인되지 않은 개발자로 뜨니 /Applications/Vagrant Manager.app 을 우측 클릭으로 실행해야함.
- brew cask install vagrant-manager

## 플러그인

### vagrant-hostsupdater
etc/hosts 파일을 업데이트 하나봄
- vagrant plugin install vagrant-hostsupdater


## 명령
```
# vm 상태
vagrant status

# vm 접속
vagrant ssh [name]

# vm 삭제
vagrant delete [name]
```