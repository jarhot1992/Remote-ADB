<a id="tutorial-open-wireless-debugging"></a>

# 컴퓨터로 무선 디버깅 켜기(Android 5.0 이상)

Open Wireless Debugging과 USB 데이터 케이블로 ADB를 지원하는 Android 5.0 이상 휴대폰의 고정 포트 5555를 열고 adb toolbox에서 연결하세요.

[README](../../../README.md) · [도움말](README.md) · [자주 묻는 질문](FAQ.md) · [가이드](tutorials.md) · [Languages](../README.md)

## 가이드 목차

- [시작하기 전에](#preparation-title)
- [앱 다운로드 및 압축 풀기](#download)
- [휴대폰에서 USB 디버깅 켜기](#prepare-phone)
- [컴퓨터에서 무선 디버깅 켜기](#run-tool)
- [adb toolbox에서 휴대폰 연결](#connect-in-adb-toolbox)
  - [내 휴대폰 연결](#connect-own-phone)
  - [다른 휴대폰 연결](#connect-another-phone)
- [연결 확인](#connection-check)
- [자주 발생하는 문제](#common-problems)
  - [컴퓨터에서 앱이 열리지 않거나 휴대폰을 인식하지 못함](#computer-usb-problems)
  - [무선 디버깅이 켜지지 않음](#enable-problems)
  - [디버깅은 켜졌지만 연결이 실패하거나 끊김](#connection-problems)
  - [특수 기기](#device-debugging-restrictions)

먼저 USB 데이터 케이블로 휴대폰을 컴퓨터에 연결하고 Open Wireless Debugging으로 ADB 포트 `5555`를 여세요. 케이블을 뺀 뒤 adb toolbox에서 휴대폰에 연결할 수 있습니다. Android 5.0 이상이며 ADB를 지원하고 USB 디버깅을 켤 수 있는 휴대폰이 필요합니다.

1. [컴퓨터에 맞는 버전을 선택](#download)하고 Open Wireless Debugging을 내려받아 압축을 푸세요.

   [GitHub에서 v1.0.6 다운로드](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [GitHub 프로젝트 보기](https://github.com/jarhot1992/adb-usb-to-wifi)

2. USB 데이터 케이블로 휴대폰을 연결하고 [USB 디버깅을 켠 뒤 컴퓨터의 연결을 허용](#prepare-phone)하세요.

3. **USB devices**에서 **Ready**를 확인하고 휴대폰을 선택한 뒤 **Enable wireless debugging**을 누르세요. 켜졌다는 메시지가 나오면 케이블을 빼세요.

4. adb toolbox에서 [내 휴대폰](#connect-own-phone) 또는 [다른 휴대폰](#connect-another-phone)에 포트 `5555`로 연결하세요.


adb toolbox는 Android 7.0 이상이 필요합니다. Android 5 또는 6 휴대폰에 연결하려면 다른 휴대폰에 adb toolbox를 설치하고 [원격 연결 절차](#connect-another-phone)를 따르세요.

<a id="preparation-title"></a>

## 시작하기 전에

- 컴퓨터와 데이터 전송이 가능한 USB 케이블을 준비하세요.
- 휴대폰 잠금을 해제한 채 USB 디버깅 허용 메시지를 확인하세요.

<a id="download"></a>

## 앱 다운로드 및 압축 풀기

1. Windows는 x64, Mac은 칩에 맞춰 Apple Silicon 또는 Intel을, Linux는 프로세서에 맞춰 x64 또는 ARM64를 선택하세요. ZIP 또는 .tar.xz 파일의 내용을 같은 폴더에 모두 푸세요.


[GitHub에서 v1.0.6 다운로드](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [GitHub 프로젝트 보기](https://github.com/jarhot1992/adb-usb-to-wifi)

공식 사이트에서 v1.0.6 다운로드

- [Windows x64 다운로드](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Windows 10·11 x64 PC용입니다. Windows 11 ARM64에서는 x64 호환 모드로 실행해 보세요. · 17.0 MiB

  압축을 푼 뒤 실행: `Open Wireless Debugging.exe`

- [macOS (Apple Silicon) 다운로드](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — macOS 12 이상의 Apple Silicon Mac용입니다. · 13.6 MiB

  압축을 푼 뒤 실행: `Open Wireless Debugging.app`

- [macOS (Intel) 다운로드](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — macOS 12 이상의 Intel Mac용입니다. · 14.8 MiB

  압축을 푼 뒤 실행: `Open Wireless Debugging.app`

- [Linux x64 다운로드](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Linux 데스크톱, GTK 3, USB 기기 접근 권한이 필요합니다. · 10.5 MiB

  압축을 푼 뒤 실행: `open-wireless-debugging`

- [Linux ARM64 다운로드](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Linux 데스크톱, GTK 3, USB 기기 접근 권한이 필요합니다. · 9.2 MiB

  압축을 푼 뒤 실행: `open-wireless-debugging`

<a id="prepare-phone"></a>

## 휴대폰에서 USB 디버깅 켜기

1. **설정 → 휴대전화 정보**에서 **빌드 번호(Build number**)를 찾으세요. Samsung Galaxy는 보통 **휴대전화 정보 → 소프트웨어 정보 → 빌드 번호**에 있습니다. 찾기 어렵다면 설정에서 **빌드 번호**를 검색하세요.

   ![빌드 번호(Build number)는 휴대전화 정보 화면 아래쪽에 있습니다.](../assets/tutorials/t2.webp)

   빌드 번호(Build number)는 휴대전화 정보 화면 아래쪽에 있습니다.

2. **빌드 번호**를 일곱 번 누르세요. 요청하면 화면 잠금 PIN이나 비밀번호를 입력하세요. 개발자가 되었다는 안내가 나오면 설정으로 돌아가세요.

3. 설정으로 돌아가 **개발자 옵션(Developer options**)을 여세요. 보통 **시스템**에 있으며, 설정에서 바로 **개발자 옵션**을 검색해도 됩니다.

   ![시스템에서 개발자 옵션(Developer options)을 여세요.](../assets/tutorials/t3.webp)

   시스템에서 개발자 옵션(Developer options)을 여세요.

4. 아래로 스크롤해 **디버깅**에서 **USB 디버깅(USB debugging**)을 켜세요. 확인 창이 뜨면 **확인**을 누르세요.

   ![개발자 옵션의 USB 디버깅(USB debugging)이 켜진 상태입니다.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   개발자 옵션의 USB 디버깅(USB debugging)이 켜진 상태입니다.

5. 휴대폰 잠금을 해제하고 USB 데이터 케이블로 컴퓨터에 연결하세요. 압축을 푼 폴더에서 **Open Wireless Debugging**을 실행하세요.

6. 휴대폰에서 **USB 디버깅을 허용하시겠습니까**?와 컴퓨터의 RSA 지문을 확인하세요. 방금 연결한 컴퓨터라면 **허용**을 누르세요.

   이전에 허용한 컴퓨터라면 휴대폰이 다시 묻지 않을 수 있습니다. 목록에 휴대폰이 없거나 여전히 연결 허용이 필요하다고 표시되면 [컴퓨터가 휴대폰을 인식하지 못할 때](#computer-usb-problems)를 확인하세요.


- 아직 연결되지 않으면 [USB 디버깅 허용 여부와 연결 상태 확인](usb-debugging.md#connection-check)을 참고하세요.
- USB 디버깅 스위치를 찾을 수 없거나 회색으로 표시되면 [브랜드나 운영체제별 안내](device-debugging-restrictions.md#device-brands)를 확인하세요.

<a id="run-tool"></a>

## 컴퓨터에서 무선 디버깅 켜기

1. 압축을 푼 폴더에서 앱을 실행하세요. Windows는 `Open Wireless Debugging.exe`, macOS는 `Open Wireless Debugging.app`, Linux는 `open-wireless-debugging`을 실행하세요. 휴대폰의 디버깅 허용 절차는 [USB 디버깅 켜고 컴퓨터 연결 허용하기](#prepare-phone)를 확인하세요.

   ![앱이 USB 연결을 감지하기 전에는 Plug in your Android device가 표시됩니다.](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   앱이 USB 연결을 감지하기 전에는 Plug in your Android device가 표시됩니다.

2. **USB devices(USB 기기**)에서 휴대폰을 찾으세요. **Ready(준비됨)** 상태가 표시되면 해당 휴대폰의 체크박스를 선택하고 **Enable wireless debugging(무선 디버깅 켜기)** 버튼을 누르세요. 여러 휴대폰이 연결되어 있다면 무선 디버깅을 켤 휴대폰만 선택하세요.

   휴대폰 이름 옆에 **Ready**가 표시되지 않으면 [컴퓨터가 휴대폰을 인식하지 못할 때](#computer-usb-problems)를 확인하세요.

   ![휴대폰 옆 체크박스를 선택하고 오른쪽 아래 Enable wireless debugging을 누르세요.](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   휴대폰 옆 체크박스를 선택하고 오른쪽 아래 Enable wireless debugging을 누르세요.

3. **Enabling**…이 표시되면 케이블을 빼지 말고 컴퓨터에 성공 메시지가 나올 때까지 기다리세요.

   ![Enabling…은 무선 디버깅을 켜는 중이라는 뜻입니다.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   Enabling…은 무선 디버깅을 켜는 중이라는 뜻입니다.

4. 휴대폰 옆에 초록색 **Wireless debugging is on**이 나오면 케이블을 빼세요. 버전에 따라 **Wireless debugging enabled**로 표시됩니다.

   이제 adb toolbox에서 [내 휴대폰](#connect-own-phone) 또는 [다른 휴대폰](#connect-another-phone)에 연결하세요.

   ![초록색 메시지 아래에 휴대폰 IP 주소와 포트가 표시됩니다.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   초록색 메시지 아래에 휴대폰 IP 주소와 포트가 표시됩니다.


<a id="connect-in-adb-toolbox"></a>

## adb toolbox에서 휴대폰 연결


<a id="connect-own-phone"></a>

### 내 휴대폰 연결

1. 설정한 휴대폰에서 adb toolbox를 열고 **기기 → 새 기기 추가 → 로컬 연결**을 선택하세요.

2. **범용 방식 → 계속**을 누르세요. **초보자 가이드**가 나오면 **확인**을 누르고 화면 맨 위로 스크롤하세요. **페어링 코드(Pairing code**)를 끄세요.

3. 주소에 `127.0.0.1`, 연결 포트에 `5555`를 입력하고 **연결**을 누르세요. 내 휴대폰 연결에는 Wi-Fi가 필요하지 않습니다.


<a id="connect-another-phone"></a>

### 다른 휴대폰 연결

1. 두 휴대폰을 같은 Wi-Fi에 연결하세요.

2. 컴퓨터 앱에서 다른 휴대폰의 IP 주소를 적어 두세요. 표시되지 않으면 해당 휴대폰의 Wi-Fi 설정에서 확인하세요.

3. 내 휴대폰의 adb toolbox에서 **기기 → 새 기기 추가 → 원격 연결**을 선택하세요.

4. **범용 방식 → 계속**을 누르세요. **초보자 가이드**가 나오면 **확인**을 누르고 화면 맨 위로 스크롤하세요. **페어링 코드(Pairing code**)를 끄세요.

5. **IP 주소/도메인 이름(IP address or domain**)에 방금 적어 둔 IP 주소를, **연결 포트(Connection port**)에 `5555`를 입력하고 **연결(Connect**)을 누르세요. 화면의 `192.0.2.10:5555`는 예시입니다. 연결할 휴대폰의 실제 IP 주소를 입력하세요.

   ![다른 휴대폰의 IP 주소를 입력하고 연결 포트는 5555를 쓰세요.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   다른 휴대폰의 IP 주소를 입력하고 연결 포트는 5555를 쓰세요.


<a id="connection-check"></a>

## 연결 확인

1. **기기**로 돌아가 휴대폰에 **연결됨**이 표시되는지 확인하세요.

2. 휴대폰 이름 오른쪽 톱니바퀴에서 **기기 선택**을 누르고 **기기 선택됨**이 표시되면 터미널을 여세요.

3. **터미널**을 열고 **기기 목록**에서 해당 기기 이름이 표시된 터미널 카드를 누르세요. 이미 해당 기기의 터미널을 열었다면 그 탭으로 이동하세요. `pwd`를 입력하고 전송하세요. 폴더 경로가 표시되면 해당 기기의 터미널이 응답하는 상태입니다. `/`만 표시되어도 마찬가지입니다.

   응답이 없으면 [ADB 명령이 실행되지 않을 때](FAQ.md#faq-command-not-working)를 참고하세요.


<a id="common-problems"></a>

## 자주 발생하는 문제


<a id="computer-usb-problems"></a>

### 컴퓨터에서 앱이 열리지 않거나 휴대폰을 인식하지 못함

#### Mac에서 앱 개발자를 확인할 수 없다고 나옴

1. 앱 실행을 한 번 시도한 뒤 **시스템 설정 → 개인정보 보호 및 보안**에서 **확인 없이 열기**를 누르고 승인하세요. 회사나 학교에서 관리하는 Mac은 관리자에게 문의하세요.

- [Apple의 Mac 앱 실행 안내](https://support.apple.com/102445)

#### 목록에 휴대폰이 없거나 USB 디버깅 허용을 요청함

1. 휴대폰 잠금을 해제하고 **USB 디버깅**을 켰는지 확인하세요. **USB 디버깅을 허용하시겠습니까**?가 나오면 **허용**을 누르세요.
2. 계속 안 보이면 케이블을 다시 연결하세요. 다른 데이터 케이블이나 USB 포트도 시도하세요.


#### Windows가 휴대폰을 인식하지 못하거나 Linux에 USB 권한 오류가 나옴

1. Windows에는 [휴대폰 제조사의 USB 드라이버](https://developer.android.com/studio/run/oem-usb)를 설치하세요. ARM Windows에는 ARM64 지원 드라이버가 필요합니다.
2. Linux에서 USB 권한 오류가 나오면 [Android USB 디버깅 설정](https://developer.android.com/studio/run/device#setting-up)에 따라 현재 컴퓨터 계정에 USB 접근 권한을 부여하세요.
3. 드라이버나 권한 설정을 마친 뒤 USB 케이블을 다시 연결하고 앱을 여세요.


#### 목록이 계속 새로고침되거나 휴대폰이 사라짐

1. 컴퓨터에서 다른 휴대폰 디버깅 도구를 실행 중이라면 먼저 닫고 Open Wireless Debugging을 다시 여세요. 휴대폰이 계속 연결되었다 끊어지면 컴퓨터의 디버깅 도구에 업데이트가 있는지 확인하세요.


<a id="samsung-older-adb-detection"></a>

#### 컴퓨터에 설치된 이전 버전의 ADB가 Samsung 휴대폰을 인식하지 못함

1. 컴퓨터의 디버깅 도구에 ADB가 포함되어 있다면 먼저 도구를 업데이트한 뒤 다시 시도하세요. Google Platform-Tools를 따로 설치했다면 36.0.2 이상으로 업데이트하세요.

- [Google Platform-Tools 출시 기록](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### 무선 디버깅이 켜지지 않음

#### 켜기 버튼을 누를 수 없음

1. **Enabling**…이 표시되어 있다면 완료될 때까지 기다리세요. 여전히 버튼을 누를 수 없다면 **Ready**가 표시된 휴대폰을 선택했는지 확인하세요.


#### Enable wireless debugging을 누른 뒤 실패함

1. 기기 옆 오류를 확인하세요. **Unauthorized**라면 휴대폰의 디버깅 메시지에서 **허용**을 누르세요. 연결이 끊겼다면 USB 케이블을 다시 연결하세요.
2. 기기 옆 **Retry(다시 시도**)를 누르세요. 여러 휴대폰이 실패했다면 **Retry failed devices(실패한 기기 다시 시도**)를 눌러 함께 다시 시도하세요.
3. Android 11 이상이고 설정에 **무선 디버깅**이 있다면 [휴대폰에서 직접 페어링](local-connection.md)할 수도 있습니다.


<a id="connection-problems"></a>

### 디버깅은 켜졌지만 연결이 실패하거나 끊김

#### 컴퓨터에는 성공으로 나오지만 adb toolbox가 연결되지 않음

1. 내 휴대폰에 연결할 때는 [로컬 연결 절차](#connect-own-phone)에 따라 주소와 포트를 확인하고 **페어링 코드**가 꺼져 있는지 확인하세요.
2. 다른 휴대폰에 연결할 때는 [원격 연결 절차](#connect-another-phone)에 따라 해당 휴대폰의 IP 주소와 포트를 확인하세요. 두 휴대폰을 같은 Wi-Fi에 연결하세요. 게스트 네트워크는 기기 간 통신을 막을 수 있습니다.


<a id="after-restart"></a>

#### 휴대폰을 재시작하거나 Wi-Fi를 바꿈

1. 휴대폰을 재시작한 뒤에는 대개 USB 데이터 케이블로 컴퓨터에 다시 연결하고 원래 사용한 앱에서 [무선 디버깅을 다시 켜야 합니다](#run-tool).
2. Wi-Fi만 바꿨다면 두 휴대폰을 같은 네트워크에 연결하고 다른 휴대폰의 새 IP 주소와 기존 포트로 다시 연결하세요. 고정 포트가 열려 있으면 컴퓨터 없이 재연결할 수 있습니다.


<a id="device-debugging-restrictions"></a>

### 특수 기기

<a id="chromebook-144-develop-android-apps-missing"></a>

#### Chromebook 업데이트 후 Android 앱 개발이 보이지 않음

1. **설정 → ChromeOS 정보**에서 업데이트를 확인하고 Linux 개발 환경 설정에서 **Android 앱 개발**을 찾으세요.


<a id="managed-chromebook-adb"></a>

#### 학교나 회사에서 관리하는 Chromebook에서 ADB를 사용할 수 없음

1. 학교나 회사에서 관리하는 Chromebook은 관리자에게 ADB 디버깅 허용 여부를 문의하세요.

- [ChromeOS ADB 디버깅 제한](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### 다른 컴퓨터에서 USB로 Chromebook을 찾지 못함

1. 먼저 지원 목록에서 Chromebook 모델이 USB 디버깅을 지원하는지, 데이터 케이블을 어느 포트에 연결해야 하는지 확인하세요. 네트워크 연결로 바꿔야 한다면 ChromeOS 네트워크 디버깅 절차를 따르세요.

- [Chromium USB 디버깅 모델 및 포트 목록](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [ChromeOS 네트워크 디버깅 가이드](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### 컴퓨터는 Waydroid에 연결되지만 휴대폰은 연결되지 않음

1. Waydroid 기본 네트워크에서는 휴대폰이 Waydroid의 IP 주소에 직접 접근할 수 없습니다. Waydroid가 실행 중인 Linux 컴퓨터에서 [공식 연결 절차](https://docs.waydro.id/faq/using-adb-with-waydroid)를 따르세요.

- [Waydroid 공식 ADB 연결 가이드](https://docs.waydro.id/faq/using-adb-with-waydroid)

- 디버깅 스위치를 찾을 수 없거나 페어링 코드로 연결되지 않으면 [기기별 디버깅 제한](device-debugging-restrictions.md)에서 기종을 찾아보세요.
- 연결에 성공했지만 명령을 실행할 때 권한이 부족하다고 나오면 [Permission denied 해결](FAQ.md#faq-permission-denied)을 참고하세요.
