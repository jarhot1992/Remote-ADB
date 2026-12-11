<a id="tutorial-android-tv"></a>

# Android TV에 연결하기

ADB 네트워크 디버깅을 지원하는 Android TV나 셋톱박스에서 디버깅을 켜고, 휴대폰에 TV의 페어링 코드 또는 주소와 포트를 입력하세요. 연결한 뒤에는 휴대폰으로 TV를 제어할 수 있습니다.

[README](../../../README.md) · [도움말](README.md) · [자주 묻는 질문](FAQ.md) · [가이드](tutorials.md) · [Languages](../README.md)

## 가이드 목차

- [시작하기 전에](#preparation-title)
- [TV에서 디버깅 켜기](#section-1)
- [코드가 표시되는 TV 페어링](#section-2)
- [TV에 IP 주소와 포트만 표시되는 경우](#section-3)
- [연결 확인](#connection-check)

이 가이드는 ADB 네트워크 디버깅을 지원하는 Android TV와 셋톱박스에 적용됩니다. TV에 페어링 코드가 표시되면 휴대폰에서 먼저 페어링하세요. 제조사가 직접 연결을 지원한다면 adb toolbox에 TV의 주소와 포트를 입력하세요. TV에 연결하고 선택한 뒤 **TV 리모컨**을 열어 TV에서 선택된 항목이 움직이는지 확인해 보세요.

<a id="preparation-title"></a>

## 시작하기 전에

- 휴대폰과 TV를 같은 Wi-Fi에 연결하고 TV 리모컨을 준비하세요.
- Android TV의 표준 6자리 페어링은 Android 13 이상이 필요합니다. **페어링 코드로 기기 페어링**이 있다면 [TV 페어링 절차](#section-2)를 따르세요. [Android 무선 디버깅 가이드](https://developer.android.com/tools/adb#wireless)
- 네트워크 디버깅이 이미 켜져 있고 IP 주소와 포트만 필요하다면 [주소와 포트로 연결](#section-3)을 따르세요.
- TV에 **USB 디버깅** 스위치만 있다면 먼저 제조사 안내에서 해당 모델이 네트워크 연결을 지원하는지 확인하세요.
- 연결한 뒤 [터미널에서 TV 연결을 확인](#connection-check)할 수 있습니다.
- TCL TV 재시작 후 주소와 포트를 사용할 수 없다고 나오면 [TCL TV 재연결](#tcl-google-tv-debug-port-unavailable)을 참고하세요.
- Fire TV에 포트 5555가 나오지만 연결되지 않으면 [Fire OS인지 Vega OS인지 확인](#fire-tv-vega-os)하세요.

Android 버전에 따라 설정 화면이 다를 수 있습니다. 연결할 기기에 표시된 IP 주소, 포트, 페어링 코드를 사용하세요.

<a id="section-1"></a>

## TV에서 디버깅 켜기

1. 리모컨으로 TV 설정을 열고 **기기 환경설정(Device Preferences) → 정보(About**)로 이동하세요.

   ![정보(About)에서 버전 정보 화면으로 이동하세요.](../assets/tutorials/t101.webp)

   정보(About)에서 버전 정보 화면으로 이동하세요.

2. **Android TV OS 빌드**를 선택하고 개발자 옵션이 켜질 때까지 리모컨 확인 버튼을 여러 번 누르세요.

   ![Android TV OS build(빌드 번호)를 선택하고 리모컨 확인 버튼을 여러 번 누르세요.](../assets/tutorials/t102.webp)

   Android TV OS build(빌드 번호)를 선택하고 리모컨 확인 버튼을 여러 번 누르세요.

3. **기기 환경설정**으로 돌아가 **개발자 옵션**을 여세요.

   ![개발자 옵션(Developer options)을 여세요.](../assets/tutorials/t103.webp)

   개발자 옵션(Developer options)을 여세요.

4. **USB 디버깅** 또는 TV의 **ADB 디버깅**을 켜세요.

   ![개발자 옵션에서 USB 디버깅이나 ADB 디버깅을 찾으세요.](../assets/tutorials/t104.webp)

   개발자 옵션에서 USB 디버깅이나 ADB 디버깅을 찾으세요.

5. **무선 디버깅**이 있으면 열어 켜세요.

   ![Enabled를 선택해 무선 디버깅을 켜세요.](../assets/tutorials/t105.webp)

   Enabled를 선택해 무선 디버깅을 켜세요.


<a id="sony-bravia-developer-options"></a>

### Sony BRAVIA에서 빌드 번호를 일곱 번 눌러도 개발자 옵션이 나타나지 않음

Sony BRAVIA BZ40P, BZ35P, BZ30P 상업용 디스플레이에 적용됩니다.

1. 리모컨의 **Options**를 누르고 **설정 → 정보**에서 **Android TV OS 빌드**를 선택하세요.
2. 확인 버튼을 10번 누른 뒤 **설정 → 시스템 → 개발자 옵션**에서 무선 디버깅을 켜세요.

- [Sony BRAVIA 상업용 디스플레이 설명서](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### USB 디버깅을 켰는데 컴퓨터가 SHIELD TV를 찾지 못함

USB-A 포트 두 개가 있고 Micro-USB 디버깅 포트가 없는 SHIELD TV는 다음 절차로 컴퓨터에 연결하세요.

1. **개발자 옵션 → USB 디버깅**이 켜져 있는지 확인한 뒤 제조사 설명서에 따라 HDMI에서 가장 먼 USB 포트로 컴퓨터를 연결하세요.
2. 디버깅이 끝난 뒤 같은 포트에 USB 메모리나 키보드 같은 주변기기를 다시 연결하려면 먼저 기본 USB 모드로 되돌리세요.

- [NVIDIA SHIELD TV MTP 및 ADB 포트 안내](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### TCL에 IP 주소와 포트는 표시되지만 페어링 코드 항목을 찾을 수 없음

V8-0015T11-LF1V487을 사용하는 TCL 85Q9M Pro와 75Q9L Pro에서 발생할 수 있습니다.

1. TV의 **설정 → 정보**에서 모델과 펌웨어 버전을 확인하세요.
2. ADB를 켜도 IP 주소와 포트만 나오고 **페어링 코드로 기기 페어링**을 찾을 수 없다면 TCL에 모델과 펌웨어 버전을 알려 연결 허용 방법을 문의하세요.


<a id="insignia-f30-developer-options-sign-in"></a>

### Insignia F30에서 일곱 번 눌러도 개발자 옵션이 나타나지 않음

Fire OS를 사용하는 Insignia F30에서 아직 Amazon 계정에 로그인하지 않았다면 먼저 로그인한 뒤 **개발자 옵션**을 찾아보세요.

1. TV에서 Amazon 계정에 로그인하세요.
2. **설정 → My Fire TV → 정보**에서 TV 이름을 선택하고 리모컨 확인 버튼을 일곱 번 누르세요. 이전 화면으로 돌아가 **개발자 옵션**(Developer Options)을 찾으세요.

- [Home Assistant의 Insignia F30 설정 참고 사항](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Amazon Fire TV ADB 설정 가이드](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### Fire TV에 개발자 옵션은 있지만 ADB가 연결되지 않음

Fire TV Stick 4K Select(2025)처럼 Vega OS를 사용하는 모델에 적용됩니다.

1. **설정 → My Fire TV → 정보**에서 운영체제를 확인하거나 모델명으로 Amazon 기기 목록을 찾아보세요.
2. Vega OS라면 Amazon의 VDA 디버깅 안내를 따르세요. 포트 5555가 표시되어도 이 가이드의 ADB 절차로는 연결할 수 없습니다.

- [Amazon Fire TV 모델 및 운영체제](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Amazon Vega OS 디버깅 가이드](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### Fire TV 스마트 TV에 USB 포트가 있지만 컴퓨터에서 ADB 기기를 찾지 못함

Fire OS가 내장된 TV에 대한 Amazon의 ADB 안내는 Wi-Fi 연결을 사용합니다.

1. TV의 **개발자 옵션**(Developer Options)에서 **ADB 디버깅**(ADB Debugging)을 켜세요.
2. TV와 adb toolbox를 실행한 기기를 같은 신뢰할 수 있는 Wi-Fi에 연결하고 [TV 주소와 포트로 연결](#section-3)하세요.

- [Amazon Fire TV 스마트 TV 디버깅 가이드](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### Fire TV에서 USB 디버깅을 켠 뒤 USB 메모리나 키보드가 작동하지 않음

Fire OS를 실행하는 Fire TV에서 별도의 **USB 디버깅**(USB Debugging) 스위치가 켜진 경우입니다.

1. USB 디버깅이 끝나면 Fire TV의 **개발자 옵션**(Developer Options)에서 **USB 디버깅**(USB Debugging)을 끄세요.
2. USB 메모리나 키보드를 다시 연결해 작동하는지 확인하세요.

- [Amazon Fire TV USB 디버깅 가이드](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## 코드가 표시되는 TV 페어링

1. TV의 **무선 디버깅** 기본 화면에서 IP 주소와 연결 포트를 적어 두세요.

   ![기본 화면의 IP 주소를 주소 칸에, 포트를 연결 포트에 입력하세요.](../assets/tutorials/t106.webp)

   기본 화면의 IP 주소를 주소 칸에, 포트를 연결 포트에 입력하세요.

2. TV에서 페어링 코드 창을 열고 페어링 포트와 코드를 적어 두세요. 창은 열어 두세요.

3. 휴대폰의 adb toolbox에서 **기기 → 새 기기 추가 → 원격 연결 → 범용 방식 → 계속**을 선택하세요.

4. **페어링 코드**를 켜고 **TCP/IP 5555 사용 (권장**)을 끄세요.

5. 휴대폰에 TV의 **무선 디버깅** 기본 화면의 IP 주소와 **연결 포트**를 입력하세요. TV 페어링 창의 **페어링 포트**와 6자리 **페어링 코드**도 입력하세요.

   ![창에 표시된 포트는 페어링 포트에, 6자리 숫자는 페어링 코드에 입력하세요.](../assets/tutorials/t107.webp)

   창에 표시된 포트는 페어링 포트에, 6자리 숫자는 페어링 코드에 입력하세요.

6. 휴대폰에서 **페어링**을 누르고 **기기가 페어링되었습니다. 이제 연결할 수 있습니다**라는 메시지가 나올 때까지 기다리세요.

7. **연결**을 누르세요. 페어링 후 연결되지 않으면 TV의 **무선 디버깅** 기본 화면에서 현재 IP 주소와 연결 포트를 확인하세요. TV가 Wi-Fi를 바꿨다면 휴대폰도 같은 네트워크에 연결하세요.


### Chromecast를 이더넷에 연결하면 무선 페어링이 멈춤

Android 14를 사용하는 Chromecast with Google TV에서 이더넷 연결 중 페어링이 멈추면 Wi-Fi로 바꿔 보세요.

1. 이더넷 케이블을 빼고 Chromecast와 휴대폰을 같은 신뢰할 수 있는 Wi-Fi에 연결하세요.
2. **무선 디버깅**을 다시 켜고 새 페어링 코드를 받으세요.


<a id="section-3"></a>

## TV에 IP 주소와 포트만 표시되는 경우

1. TV에서 네트워크 디버깅이 켜져 있는지 확인하세요. 스위치를 찾을 수 없으면 제조사에 이 모델의 지원 여부를 문의하세요.

2. TV 설정이나 제조사 안내에서 IP 주소와 포트를 확인하세요. 흔히 쓰는 포트는 5555이지만 TV가 실제로 사용하는 포트를 입력하세요.

3. 휴대폰에서 **새 기기 추가 → 원격 연결 → 범용 방식**을 선택하고 **계속**을 누르세요.

4. **페어링 코드**를 끄세요.

5. TV의 IP 주소와 연결 포트를 입력하세요.

   ![TV의 실제 IP 주소와 포트를 입력하세요.](../assets/tutorials/t20.webp)

   TV의 실제 IP 주소와 포트를 입력하세요.

6. **연결**을 누르세요.

7. TV가 디버깅 허용을 요청하면 리모컨으로 허용하세요.


<a id="philips-tpm191e-network-adb"></a>

### Philips TV에 페어링 코드 항목이 없고 처음 연결할 때 미승인으로 표시됨

Android TV 12(STT2.230526.001, 4215)를 사용하는 Philips 55OLED705/12, 43PUS7304/12, 55PUS7334/12는 이더넷으로 처음 연결할 때 미승인으로 표시될 수 있습니다.

1. TV의 **개발자 옵션**에서 **USB 디버깅**을 켜고 네트워크 설정에서 TV의 IP 주소를 확인하세요.
2. 휴대폰을 TV의 홈 네트워크에 연결하고 TV IP 주소와 포트 5555로 연결하세요. **USB 디버깅을 허용하시겠습니까**?가 나오면 리모컨으로 허용한 뒤 다시 연결하세요.


<a id="tcl-home-assistant-adb-conflict"></a>

### Home Assistant에서는 TCL TV가 제어되지만 adb toolbox는 연결되지 않음

TCL 55C61B(Google TV 12, V8-0008T01-LF1V548.002110)를 Home Assistant의 **Android Debug Bridge** 통합으로 제어 중이라면 일시 중지하고 다시 시도하세요.

1. Home Assistant에서 해당 TV의 **Android Debug Bridge** 통합을 일시 중지하세요.
2. adb toolbox로 돌아가 TV에 다시 연결하세요.

- [Home Assistant ADB 문제 해결](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### USB 디버깅을 켜면 TV 박스의 USB 네트워크 어댑터 연결이 끊김

USB 네트워크 어댑터로 연결한 Xiaomi TV Box S 3세대(MiTV-AFMU0, Google TV 14)에서 **USB 디버깅**을 켜자마자 네트워크가 끊기면 먼저 Wi-Fi로 바꿔 볼 수 있습니다.

1. 디버깅을 계속해야 한다면 먼저 TV 박스를 신뢰할 수 있는 Wi-Fi에 연결한 뒤 네트워크 설정의 현재 IP 주소로 연결하세요.
2. 끝나면 **USB 디버깅**을 끄고 USB 네트워크 어댑터가 다시 연결되는지 확인하세요.


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### Xiaomi 또는 REDMI TV가 재시작 후 다시 연결되지 않음

Xiaomi 또는 REDMI MiTV-ASTP0(mulan, Android 9)는 재시작 후 **ADB 디버깅**이 꺼졌는지 확인하세요.

1. TV 개발자 옵션에서 **ADB 디버깅**을 다시 켜세요.
2. 네트워크 설정에서 TV의 현재 IP 주소를 확인하고 adb toolbox에서 다시 연결하세요.


<a id="insignia-f30-screen-off-disconnect"></a>

### Insignia F30 화면을 끄면 ADB 연결이 끊김

Fire OS를 사용하는 Insignia F30 중 **TV 화면이 꺼져 있을 때 음성 명령 사용**(Voice Commands When TV Screen Is Off) 옵션이 있는 모델에 적용됩니다.

1. 리모컨으로 TV를 깨우고 adb toolbox에서 다시 연결하세요.
2. 화면이 꺼진 뒤에도 연결을 유지하려면 **설정 → 디스플레이 및 소리 → 전원 제어**(Display & Sounds → Power Controls)에서 **TV 화면이 꺼져 있을 때 음성 명령 사용**(Voice Commands When TV Screen Is Off)을 켜세요.
3. 화면을 끄고 다시 시도하세요. 이 설정을 켜면 대기 전력 소비가 늘어납니다.

- [Home Assistant의 Insignia F30 연결 끊김 참고 사항](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Amazon Fire TV 저전력 모드 가이드](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### 재시작 후 페어링은 되지만 IP 주소와 포트를 사용할 수 없음

Google TV(Android 14, UTT2.250416.001 AU02)의 TCL 65Q7D Pro(V8-T653T01-LF1V641), 65T8C(V8-T653T01-LF1V643)에 발생할 수 있습니다.

1. TV가 Wi-Fi에 다시 연결될 때까지 기다리고 **무선 디버깅**을 껐다 켜세요.
2. 65T8C에서 계속 주소와 포트를 사용할 수 없다면 업데이트 중이 아닌지 먼저 확인하세요. 업데이트 중이 아니라면 TV를 정상 종료한 뒤 전원을 분리했다가 다시 켜세요.
3. **IP 주소 및 포트**에 값이 표시되면 adb toolbox에서 새 주소와 연결 포트로 연결하세요.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### 프로젝터에 디버깅이 켜졌다고 나오지만 네트워크 연결이 거부됨

Aurzen BOOM air(Google TV, Android 11, RTMA.250416.043)에서 전에 명령으로 ADB를 껐는데도 설정에 **USB 디버깅**이 켜진 것으로 표시된다면 스위치를 다시 켜 볼 수 있습니다.

1. 프로젝터의 개발자 옵션에서 **USB 디버깅**을 껐다 켜고 재시작하세요.
2. 휴대폰과 프로젝터를 같은 신뢰할 수 있는 Wi-Fi에 연결하고 [주소와 포트로 연결](#section-3)하세요. 이 버전에서는 포트 5555를 시도할 수 있습니다.

- [BOOM air 공식 도움말](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## 연결 확인

1. adb toolbox의 **기기**에서 TV에 **연결됨**이 나오는지 확인하세요.
2. TV 오른쪽 톱니바퀴에서 **기기 선택**을 누르고 **기기 선택됨**이 표시될 때까지 기다리세요.
3. **터미널**을 열고 **기기 목록**에서 해당 기기 이름이 표시된 터미널 카드를 누르세요. 이미 해당 기기의 터미널을 열었다면 그 탭으로 이동하세요. `pwd`를 입력하고 전송하세요. 폴더 경로가 표시되면 해당 기기의 터미널이 응답하는 상태입니다. `/`만 표시되어도 마찬가지입니다.
4. 응답이 없으면 [ADB 명령이 실행되지 않을 때](FAQ.md#faq-command-not-working)를 참고하세요.
5. **TV 리모컨**을 열고 방향 버튼을 한 번 눌러 TV 메뉴의 선택 표시가 이동하는지 확인하세요.
