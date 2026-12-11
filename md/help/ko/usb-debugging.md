<a id="tutorial-usb-debugging"></a>

# Android 휴대폰에서 USB 디버깅 켜기

Android 휴대폰에서 빌드 번호와 개발자 옵션을 찾아 USB 디버깅을 켜고 컴퓨터 연결을 허용하세요. 전체 화면 스크린샷과 함께, 미승인 상태이거나 컴퓨터가 휴대폰을 인식하지 못할 때의 해결 방법을 안내합니다.

[README](../../../README.md) · [도움말](README.md) · [자주 묻는 질문](FAQ.md) · [가이드](tutorials.md) · [Languages](../README.md)

## 가이드 목차

- [시작하기 전에](#preparation-title)
- [개발자 옵션 켜기](#enable-developer-options)
- [USB 디버깅 켜기](#turn-on-usb-debugging)
- [컴퓨터에 연결하고 USB 디버깅 허용하기](#authorize-computer)
- [USB 연결 확인](#connection-check)
- [USB 디버깅 문제 해결](#troubleshoot-usb-debugging)

컴퓨터에서 ADB로 Android 휴대폰을 제어하려면 먼저 휴대폰의 USB 디버깅을 켜고 해당 컴퓨터의 연결을 허용해야 합니다.

<a id="preparation-title"></a>

## 시작하기 전에

- 데이터 전송이 가능한 USB 케이블.
- Android 휴대폰과 신뢰할 수 있는 컴퓨터.

<a id="enable-developer-options"></a>

## 개발자 옵션 켜기

1. **설정 → 휴대전화 정보**에서 **빌드 번호(Build number**)를 찾으세요. Samsung Galaxy는 보통 **휴대전화 정보 → 소프트웨어 정보 → 빌드 번호**에 있습니다. 찾기 어렵다면 설정에서 **빌드 번호**를 검색하세요.

   ![빌드 번호(Build number)는 휴대전화 정보 화면 아래쪽에 있습니다.](../assets/tutorials/t2.webp)

   빌드 번호(Build number)는 휴대전화 정보 화면 아래쪽에 있습니다.

2. **빌드 번호**를 일곱 번 누르세요. 요청하면 화면 잠금 PIN이나 비밀번호를 입력하세요. 개발자가 되었다는 안내가 나오면 설정으로 돌아가세요.


- 다른 기종의 빌드 번호 위치는 [Android 개발자 옵션 가이드](https://developer.android.com/studio/debug/dev-options)에서 확인할 수 있습니다.

<a id="turn-on-usb-debugging"></a>

## USB 디버깅 켜기

1. 설정으로 돌아가 **개발자 옵션(Developer options**)을 여세요. 보통 **시스템**에 있으며, 설정에서 바로 **개발자 옵션**을 검색해도 됩니다.

   ![시스템에서 개발자 옵션(Developer options)을 여세요.](../assets/tutorials/t3.webp)

   시스템에서 개발자 옵션(Developer options)을 여세요.

2. 아래로 스크롤해 **디버깅**에서 **USB 디버깅(USB debugging**)을 켜세요. 확인 창이 뜨면 **확인**을 누르세요.

   ![개발자 옵션의 USB 디버깅(USB debugging)이 켜진 상태입니다.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   개발자 옵션의 USB 디버깅(USB debugging)이 켜진 상태입니다.


<a id="authorize-computer"></a>

## 컴퓨터에 연결하고 USB 디버깅 허용하기

1. 휴대폰 잠금을 해제하고 USB 데이터 케이블로 컴퓨터에 연결하세요. 컴퓨터에서 **Open Wireless Debugging**을 여세요. ADB가 이미 설치되어 있다면 터미널에서 `adb devices`를 실행해도 됩니다.

2. 휴대폰에 **USB 디버깅을 허용하시겠습니까**?가 나오면 방금 연결한 컴퓨터인지 확인하고 **허용**을 누르세요. 메시지에는 컴퓨터의 RSA 지문이 표시됩니다.


<a id="connection-check"></a>

## USB 연결 확인

1. Open Wireless Debugging의 **USB devices(USB 기기)** 목록에서 휴대폰을 찾으세요. **Ready(준비됨)** 상태가 표시되면 USB 연결은 정상입니다. 이어서 [컴퓨터로 고정 포트 5555를 열 수 있습니다](open-wireless-debugging.md#run-tool).

2. Android Platform Tools가 설치된 컴퓨터에서는 `adb devices`를 실행할 수 있습니다. 명령을 찾을 수 없다고 나오면 Platform Tools 폴더에서 터미널을 여세요. Windows PowerShell에서는 `.\adb.exe devices`, macOS나 Linux에서는 `./adb devices`를 사용하세요. 휴대폰 일련번호 옆에 `device`가 표시되면 연결된 상태입니다. 기기 목록의 상태는 [Android 공식 ADB 문서](https://developer.android.com/tools/adb)에서 설명합니다.


<a id="troubleshoot-usb-debugging"></a>

## USB 디버깅 문제 해결


- **스위치를 찾을 수 없거나 회색으로 표시됨.** 개발자 옵션을 켰는지 확인하고 [기기 브랜드나 시스템의 설정](device-debugging-restrictions.md#device-brands)을 확인하세요.
- **허용 메시지가 안 나옴.** 휴대폰 잠금을 해제하고 컴퓨터 앱을 연 뒤 케이블을 다시 연결하세요. **Ready**나 `device`가 나오면 바로 계속 진행할 수 있습니다.
- **ADB에 `unauthorized`가 표시됨.** 휴대폰의 디버깅 허용 메시지에서 **허용**을 누르세요. 계속 미승인이라면 개발자 옵션에서 **USB 디버깅 권한 취소**를 누르세요. 모든 컴퓨터의 허용 기록이 지워집니다. 다시 연결한 뒤 **허용**을 누르세요.
- **컴퓨터가 휴대폰을 찾지 못함.** 다른 USB 데이터 케이블이나 컴퓨터의 다른 USB 포트에 직접 연결해 보세요. 그래도 안 보이면 [USB 드라이버와 권한](open-wireless-debugging.md#computer-usb-problems)을 확인하세요.
