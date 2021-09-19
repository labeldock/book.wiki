# React Native Quick start

## Node Version Manager

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
```
- Install the latest lts node via nvm


## expo
### install cli
```
npm install --global expo-cli
```

### initial project
```
expo init my-project
```

## Xcode
- Download Xcode via [AppStore](https://apps.apple.com/us/app/xcode/id497799835?mt=12)
- Run Xcode and `agree`
- go to preferences
- go to locations tab
- select an Xcode version in the select labeled "Command Line Tools"


## Android

### Emulator
- [Download](https://developer.android.com/studio) and install Android Studio 3.0+
- Unzip it and move it to the Application directory
- Select "Standard" for the "Install Type" inside the wizard
- Add to .zshenv
```
export ANDROID_SDK=/Users/labeldock/Library/Android/sdk
export PATH=/Users/labeldock/Library/Android/sdk/platform-tools:$PATH
```

### USB
#### 개발자 모드 활성화
- 환경설정 진입
- 휴대전화 정보
- 소프트웨어 정보
- 빌드번호 연타

### Enable usb debugging
- 환경설정 진입
- 개발자 옵션
- USB 디버깅 활성