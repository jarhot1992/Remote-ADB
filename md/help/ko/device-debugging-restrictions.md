<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# 기기별 디버깅 제한

Android 모델이나 표시된 메시지로 디버깅 문제의 해결 단계를 찾으세요. USB 또는 무선 디버깅이 보이지 않거나, 페어링 후 연결되지 않거나, 연결이 끊기거나 권한이 부족할 때의 대처 방법을 안내합니다.

[README](../../../README.md) · [도움말](README.md) · [자주 묻는 질문](FAQ.md) · [가이드](tutorials.md) · [Languages](../README.md)

## 가이드 목차

- [기종별로 찾기](#device-brands)
  - [브랜드 선택](#choose-debugging-brand)
    - [Amazon](#debugging-brand-amazon)
    - [ASUS](#debugging-brand-asus)
    - [Bigme](#debugging-brand-bigme)
    - [BOOX](#debugging-brand-boox)
    - [Fairphone](#debugging-brand-fairphone)
    - [FCNT](#debugging-brand-fcnt)
    - [Google](#debugging-brand-google)
    - [Hisense](#debugging-brand-hisense)
    - [HONOR](#debugging-brand-honor)
    - [Huawei](#debugging-brand-huawei)
    - [Infinix](#debugging-brand-infinix)
    - [iQOO](#debugging-brand-iqoo)
    - [Kyocera](#debugging-brand-kyocera)
    - [Lenovo](#debugging-brand-lenovo)
    - [Meizu](#debugging-brand-meizu)
    - [Moaan](#debugging-brand-moaan)
    - [Motorola](#debugging-brand-motorola)
    - [OnePlus](#debugging-brand-oneplus)
    - [OPPO](#debugging-brand-oppo)
    - [POCO](#debugging-brand-poco)
    - [realme](#debugging-brand-realme)
    - [REDMAGIC](#debugging-brand-redmagic)
    - [Redmi](#debugging-brand-redmi)
    - [Samsung](#debugging-brand-samsung)
    - [Sharp](#debugging-brand-sharp)
    - [Sonim](#debugging-brand-sonim)
    - [Sony](#debugging-brand-sony)
    - [TCL](#debugging-brand-tcl)
    - [Unihertz](#debugging-brand-unihertz)
    - [vivo](#debugging-brand-vivo)
    - [Xiaomi](#debugging-brand-xiaomi)
  - [운영체제 선택](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [무선 페어링 실패](#wireless-pairing)
  - [무선 디버깅을 찾을 수 없음](#wireless-setting-missing)
  - [adb toolbox가 페어링 서비스를 계속 찾음](#pairing-service-search)
  - [페어링 코드는 보이지만 알림이 없음](#pairing-notification-missing)
  - [페어링 코드가 유효하지 않거나 입력하자마자 실패함](#pairing-code-fails)
- [끊긴 연결 복구하기](#reconnect-adb)
  - [화면을 잠그거나 앱을 백그라운드로 보내면 연결이 끊김](#adb-background-disconnect)
  - [Wi-Fi를 바꾸거나 휴대폰을 재시작함](#adb-reconnect-after-network)
  - [페어링했지만 연결되지 않음](#adb-paired-no-connection)
- [ADB 권한 제한](#adb-permissions)
  - [디버깅 스위치가 비활성화되어 있거나 켜지지 않음](#debugging-switch-blocked)
  - [연결했지만 작업에 필요한 권한이 부족함](#adb-operation-denied)
  - [일부 파일을 읽을 수 없거나 스크린샷이 검게 나옴](#adb-files-and-screenshots)
  - [APK가 설치되거나 업데이트되지 않음](#adb-apk-installation)
    - [서명이 일치하지 않음](#apk-signature-mismatch)
    - [Android 버전이 맞지 않음](#apk-android-version)
    - [설치 파일이 불완전함](#apk-missing-split)
    - [이전 버전의 APK로 덮어쓸 수 없음](#apk-version-downgrade)
    - [설치 검증 실패](#apk-verification-failed)
    - [설치 확인을 취소함](#apk-install-confirmation-cancelled)
- [USB 디버깅이 중단됨](#usb-debugging)
  - [USB 디버깅 허용 메시지가 안 나옴](#usb-authorization-missing)
  - [잠긴 상태에서는 충전만 됨](#usb-locked-charge-only)
  - [USB 모드를 바꾼 뒤 연결이 끊김](#usb-mode-disconnect)

USB 디버깅이나 무선 디버깅 스위치를 찾을 수 없으면 휴대폰 또는 태블릿의 [브랜드 안내](#device-brands)를 확인하세요. 연결되지 않으면 [무선 페어링 문제 해결](#wireless-pairing)을 확인하세요. 연결 후 [자주 끊기거나](#reconnect-adb) [권한이 부족하다고 나오면](#adb-permissions) 해당 해결 절차를 바로 확인할 수 있습니다.

<a id="device-brands"></a>

## 기종별로 찾기


<a id="choose-debugging-brand"></a>

### 브랜드 선택

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### USB 디버깅을 켰는데 컴퓨터에서 Fire 태블릿을 찾지 못해요

Fire OS 7에서 USB가 **카메라(PTP)** 또는 다른 모드로 설정된 경우입니다.

1. 알림창을 내리고 USB 알림을 눌러 **파일 전송**을 선택하세요. 알림이 없으면 **설정 → 기기 옵션 → 개발자 옵션 → USB 컴퓨터 연결**에서 변경하세요.
2. **USB 디버깅을 허용하시겠습니까**?가 나타나면 자신의 컴퓨터인지 확인한 뒤 허용하세요.

- [Amazon Fire 태블릿 ADB 연결 안내](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### 측면 포트에 액세서리를 꽂으면 컴퓨터에서 휴대전화를 찾지 못해요

USB-C 포트 두 개를 동시에 사용하면 보통 측면 포트가 우선됩니다. 하단 포트의 기능이 제한될 수 있습니다.

1. 측면 USB-C 포트에서 액세서리를 빼고, 하단 포트에는 컴퓨터와 연결된 데이터 케이블만 남겨 두세요.
2. 컴퓨터의 기기 목록에 휴대전화가 나타나는지 확인하세요.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [ASUS 듀얼 USB-C 포트 안내](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### 빌드 번호를 눌러도 개발자 옵션이 열리지 않아요

Android 14, 시스템 버전 2.4.8.

1. Bigme 앱 스토어의 **시스템 → 설정**(System → Settings)에서 설정 앱을 업데이트하세요.
2. **휴대전화 정보**로 돌아가 빌드 번호를 다시 누른 뒤 **개발자 옵션**이 나타나는지 확인하세요.

- Bigme HiBreak Pro

- [HiBreak Pro 시스템 사양](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### adb toolbox에서 다른 화면으로 전환하면 페어링 검색이 멈춰요

Android 14, 펌웨어 3.0.6이며 설정에 **백그라운드 앱 새로고침**(Background App Refresh)이 있는 경우입니다.

1. **설정 → 백그라운드 앱 새로고침**(Settings → Background App Refresh)에서 adb toolbox의 백그라운드 실행을 허용하세요. adb toolbox를 열고 다시 페어링하세요.

- Bigme HiBreak Pro Color

- [HiBreak Pro Color 시스템 사양](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### 전자책 단말기가 절전 상태로 들어가면 Wi-Fi가 끊겨요

Android 12.

1. **설정 → 전원**에서 절전 중 Wi-Fi 연결이 해제되기까지의 시간을 늘리세요. 디버깅하는 동안 화면을 켜 두어도 됩니다.
2. 단말기를 깨우고 Wi-Fi에 연결되어 있으며 **무선 디버깅**이 켜져 있는지 확인한 뒤 adb toolbox에서 다시 연결하세요.

- Note Air3 C

- [BOOX 전원 및 절전 설정](https://help.boox.com/653d4/bf180/f6bee)
- [BOOX 공식 시스템 사양](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### 설정에서 돌아오면 adb toolbox가 다시 시작돼요

Android 15이며 빌드가 FP5.VT2P.C.089보다 이전인 경우입니다.

1. **설정 → 시스템 → 시스템 업데이트**에서 FP5.VT2P.C.089 이상을 설치하세요.
2. 휴대전화가 재시작되면 adb toolbox에서 다시 페어링하세요.

- Fairphone 5

- [Fairphone 5 출시 노트](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### 무선 디버깅에 사용하는 6 GHz Wi-Fi에 연결되지 않아요

기본 Android 15를 사용하는 Fairphone 5 중 빌드가 FP5.VT31.C.114보다 이전인 경우입니다. 이 문제는 FP5.VT31.C.114에서 수정되었습니다.

1. 두 기기를 신뢰할 수 있는 동일한 2.4 GHz 또는 5 GHz 네트워크에 연결한 뒤 다시 페어링하세요.
2. 6 GHz를 사용하려면 **설정 → 시스템 → 시스템 업데이트**에서 FP5.VT31.C.114 이상을 설치하세요.

- [Fairphone 5의 6 GHz Wi-Fi 수정 안내](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### USB 디버깅을 켰는데 충전만 돼요

/e/OS 4.2의 **Trust**에서 **USB 제한**(Restrict USB)이 USB 연결을 항상 차단하도록 설정된 경우입니다.

1. **설정 → 보안 및 개인정보 보호 → 기타 보안 및 개인정보 보호 → Trust**에서 **USB 제한**(Restrict USB)을 확인하세요.
2. 본인 소유의 휴대전화라면 잠금 해제 중에만 USB를 허용하도록 임시로 바꿀 수 있습니다. 잠금을 풀고 컴퓨터에서 인식하는지 확인하세요. 작업 후에는 원래 설정으로 되돌리세요.

- Fairphone 5

- [Fairphone 5 /e/OS 버전 지원 안내](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### 파일 전송을 선택해도 USB 디버깅 허용 창이 나타나지 않아요

Android 15.

1. **개발자 옵션 → 기본 USB 구성**에서 **데이터 전송 안 함**을 선택하세요.
2. 휴대전화의 잠금을 풀어 두세요. **USB 디버깅을 허용하시겠습니까**?가 나타나면 자신의 컴퓨터인지 확인한 뒤 허용하세요.

- Fairphone 6 (The Fairphone Gen. 6)

- [Fairphone 6 지원 Android 버전](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### 메모리를 정리하면 페어링 알림이 사라져요

Android 16을 사용하는 au 모델입니다.

1. adb toolbox를 다시 열고 페어링을 시작하세요.
2. 페어링 코드를 입력할 때까지 **メモリクリーナー**(메모리 클리너)를 실행하지 마세요.

- arrows We2

- [arrows We2 사용 설명서](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### 휴대전화가 Fastboot 모드라 ADB에서 보이지 않아요

1. 볼륨 버튼으로 **Start**를 선택하고 전원 버튼을 누르세요.
2. Android가 시작되면 잠금을 풀고 디버깅 설정을 확인한 뒤 다시 연결하세요.

- [Android Fastboot 모드 안내](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### 극한 절전 모드에서 페어링 알림이 나타나지 않아요

극한 절전 모드를 지원하는 Pixel 3 이상입니다.

1. **설정 → 배터리 → 절전 모드 → 극한 절전 모드**를 여세요.
2. 계속 실행할 앱으로 adb toolbox를 선택한 뒤 페어링을 시작하세요.

- [Pixel 극한 절전 모드 설정](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### 페어링 알림을 누르면 키보드가 바로 닫혀요

Android 14이며 Edge Gestures가 설치된 경우입니다.

1. 먼저 Edge Gestures를 일시 중지하세요. 그런 다음 adb toolbox의 페어링 알림을 펼치고 입력란을 눌러 6자리 페어링 코드를 입력하세요.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### Wi-Fi 7에 연결한 상태에서 코드를 입력하면 페어링에 실패해요

Android 15에서 Wi-Fi 7의 5 GHz와 6 GHz 대역을 함께 사용하는 경우입니다.

1. 휴대전화를 공유기의 신뢰할 수 있는 2.4 GHz 네트워크에 연결하세요. 다른 기기에서 페어링한다면 그 기기도 같은 네트워크에 연결하세요.
2. 휴대전화에서 페어링 창을 새로 열고 새 6자리 코드를 사용하세요.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### 페어링은 되었는데 연결되지 않아요

Android 17 QPR1 Beta 1(CP31.260403.005.A1).

1. **설정 → 휴대전화 정보**에서 빌드 번호를 확인하세요.
2. 빌드 번호가 일치하면 사용 가능한 시스템 업데이트를 설치한 뒤 다시 페어링하세요.

- [Android 17 QPR1 Beta 4 출시 노트](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### Wi-Fi 빠른 설정을 누른 뒤 디버깅 연결이 끊겨요

Android 17(CP3A.261005.005)에서는 Wi-Fi가 켜져 있어도 기존 네트워크 연결이 해제될 수 있습니다.

1. Wi-Fi 빠른 설정을 길게 눌러 네트워크 목록을 여세요.
2. 디버깅에 사용하던 신뢰할 수 있는 Wi-Fi에 다시 연결하세요. **연결됨**이 표시되면 **무선 디버깅**의 주소를 다시 확인하세요.

- Google Pixel 10a

- [Pixel Wi-Fi 연결 설정](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### 수리 모드에 들어간 뒤 기존 앱이나 파일이 보이지 않아요

수리 모드를 지원하며 2023년 12월 Android 14 업데이트 또는 이후 업데이트가 설치된 Pixel 모델에 해당합니다.

1. 수리가 끝나면 휴대폰 소유자가 **설정 → 시스템 → 수리 모드**에서 모드를 종료하고 안내에 따라 본인 인증을 해야 합니다.
2. 휴대전화가 재시작되면 adb toolbox를 열고 기존 앱이나 파일이 있는지 확인하세요.

- [Pixel 수리 모드 안내](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### 32비트 APK가 설치되지 않아요

이 두 Pixel 모델은 Android 13이 설치되어 출시됐으며 처음부터 64비트 앱만 지원합니다. 32비트 APK를 설치하면 INSTALL_FAILED_NO_MATCHING_ABIS 오류가 발생할 수 있습니다.

1. 앱 배포자에게 64비트 버전을 받아 설치하세요.

- Google Pixel 7
- Google Pixel 7 Pro

- [Android 64비트 앱 호환성](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### USB 포트에 액체나 이물질이 있다는 경고가 뜨고 컴퓨터에서 휴대전화를 찾지 못해요

1. USB 케이블을 빼세요. 포트가 젖었다면 휴대전화를 끄고 실온에서 말리세요.
2. 시스템에서 USB 포트를 사용할 수 있다고 안내하면 컴퓨터에 다시 연결하세요.

- [Pixel USB 포트 경고 도움말](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### 휴대전화가 잠겨 있으면 새 USB 연결이 차단돼요

Android 16 이상에서 고급 보호의 **USB 보호**가 켜진 경우입니다.

1. 휴대전화의 잠금을 푼 뒤 자신의 컴퓨터에 연결하세요.

- [Pixel 모델 및 출시일](https://support.google.com/pixelphone/answer/15738422)
- [USB 보호 기능이 제공되는 Android 버전](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [USB 보호](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### 휴대전화 정보에서 누를 수 있는 빌드 번호를 찾을 수 없어요

Hisense 기본 Android 11.

1. **설정 → 휴대전화 정보**에서 개발자 모드 안내가 나올 때까지 **커널 버전**을 여러 번 누르세요.
2. 설정으로 돌아가 **개발자 옵션**에서 디버깅 스위치를 찾으세요.

- Hisense A9 (HLTE556N)


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### 자녀 모드를 켜면 개발자 옵션을 찾을 수 없어요

Magic UI 4–6 또는 MagicOS 7–11 휴대전화·태블릿에서 디지털 밸런스의 자녀 모드가 켜진 경우입니다.

1. 설정에서 **디지털 밸런스**를 열고 자녀 모드가 켜져 있는지 확인하세요.
2. 보호자에게 디버깅을 허용해도 되는지 확인하세요. 자녀 보호 기능을 유지해야 한다면 디버깅이 허용된 다른 기기를 사용하세요.

- [HONOR 자녀 모드의 ADB 제한 및 적용 시스템](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [HONOR 디지털 밸런스 기기 제한](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### 개발자 옵션에 무선 디버깅이 없어요

Magic UI 5.0의 HONOR 50 또는 Magic UI 6.1(Android 12)의 HONOR X30입니다.

1. **설정 → 휴대전화 정보**에서 버전을 확인하세요. HONOR 50은 **시스템 및 업데이트 → 소프트웨어 업데이트**에서 MagicOS 7.0 이상이 있는지 확인하세요.
2. 업데이트 후에도 스위치를 찾을 수 없다면 [컴퓨터로 무선 디버깅을 켤 수 있습니다](open-wireless-debugging.md).

- HONOR 50 5G
- HONOR X30


<a id="honor-70-wireless-auth-retry"></a>

##### 페어링 후 처음 연결하면 “Unauthorized”가 표시돼요

Android 14에서 자동으로 검색된 주소를 사용하는 경우입니다.

1. **페어링된 기기**에 기록이 남아 있는지 확인하세요. **무선 디버깅** 화면으로 돌아가 현재 IP 주소와 연결 포트를 적어 두세요.
2. adb toolbox에 주소와 포트를 직접 입력하세요. 첫 연결에서 인증되지 않았다고 나오면 같은 정보로 다시 시도하세요.
3. 그래도 연결되지 않으면 [컴퓨터로 무선 디버깅을 켜고](open-wireless-debugging.md) 고정 포트를 사용하세요.

- HONOR 70 (FNE-AN00)


<a id="honor-stay-connected-while-asleep"></a>

##### 화면이 꺼지면 디버깅 연결과 Wi-Fi가 끊겨요

설정에 **절전 중 연결 유지**가 있는 Magic UI 4–6 또는 MagicOS 7–11입니다.

1. 설정에서 **절전 중 연결 유지**를 검색해 켠 뒤 adb toolbox에서 다시 연결하세요.

- [HONOR Wi-Fi 연결 해제 설정 및 적용 시스템](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [HONOR 절전 중 네트워크 연결](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### 화면을 끄거나 앱을 백그라운드로 보내면 시스템이 앱을 종료해요

**앱 실행** 설정이 있는 MagicOS에서 adb toolbox가 자동 관리되는 경우입니다.

1. 설정에서 **앱 실행**을 검색하고 adb toolbox의 **자동 관리**를 끄세요.
2. **백그라운드 실행**을 켜세요. adb toolbox를 다시 열고 화면을 잠가 확인하세요.

- [HONOR 백그라운드 앱 설정](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### 재시작 후 무선 디버깅은 켜져 있지만 연결되지 않아요

MagicOS 11(Android 17).

1. 잠금을 풀고 디버깅에 사용하던 신뢰할 수 있는 Wi-Fi에 다시 연결하세요.
2. **개발자 옵션 → 무선 디버깅**을 껐다 켜세요. 현재 주소와 포트로 adb toolbox에서 다시 연결하세요.

- HONOR Magic8 Pro (BKQ-N49)

- [HONOR Magic8 Pro 모델 및 업데이트](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### 유지보수 모드에 들어간 뒤 기존 데이터가 보이지 않아요

유지보수 모드를 지원하는 Magic UI나 MagicOS에서는 수리하는 동안 기기 소유자의 개인 데이터가 숨겨집니다.

1. 수리가 끝나면 기기 소유자가 **My HONOR → 서비스 → 더 보기 → 기기 수리 → 유지보수 모드**를 열어야 합니다.
2. 수리 중 새로 만든 파일을 보관하려면 먼저 백업하세요. 유지보수 모드를 끄고 화면 잠금 비밀번호를 입력한 뒤 adb toolbox에서 다시 연결하세요.

- [HONOR 유지보수 모드 종료 경로 및 적용 시스템](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [HONOR 유지보수 모드의 개인 데이터 보호](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### USB는 연결되어 있지만 디버깅 허용 창이 나타나지 않아요

MagicOS 7.0에서 USB가 **충전 전용**으로 설정된 경우입니다.

1. **USB 디버깅**이 켜져 있는지 확인하세요. **개발자 옵션 → USB 구성 선택**에 **오디오 소스**가 있다면 임시로 선택해 보세요.
2. 디버깅 허용 창이 나타나면 자신의 컴퓨터인지 확인하고 **허용**을 누른 뒤 기기 목록을 확인하세요. 디버깅이 끝나면 원래 USB 모드로 되돌려도 됩니다.

- HONOR 80 GT (AGT-AN00)


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### 개발자 옵션을 닫거나 휴대전화를 한동안 사용하지 않으면 USB 디버깅이 꺼져요

1. **개발자 옵션**에서 **충전 전용 모드에서 ADB 디버깅 허용**을 켜세요.
2. **USB 디버깅**을 다시 켜고 컴퓨터에서 휴대전화를 찾는지 확인하세요.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### 개발자 옵션에 무선 디버깅이 없어요

EMUI 10–13, EMUI 15.0, HarmonyOS 2–4의 일부 버전과 Mate X3의 EMUI 14.2에 해당합니다.

1. **설정 → 휴대전화 정보**에서 전체 빌드 번호를 적어 두고 아래 Huawei 안내와 비교하세요.
2. 해당 버전에 무선 페어링 스위치가 없다면 Huawei는 데이터 케이블과 컴퓨터를 이용한 USB 디버깅을 권장합니다.

- [무선 디버깅 스위치가 없는 Huawei 버전](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [Huawei Mate X3 EMUI 14.2 안내](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### 자녀 모드에서 개발자 옵션이나 USB 디버깅을 사용할 수 없어요

Huawei 휴대전화·태블릿의 디지털 밸런스에서 자녀 모드가 켜진 경우입니다.

1. 보호자에게 이 기기에서 디버깅을 허용해도 되는지 확인하세요.

- [Huawei USB 디버깅 스위치 문제 해결](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### HarmonyOS NEXT에서 Android 무선 페어링 코드를 찾을 수 없어요

HarmonyOS NEXT를 사용하는 휴대폰은 ADB 대신 HDC로 디버깅하므로 adb toolbox에서 ADB로 연결할 수 없습니다.

1. **설정 → 휴대전화 정보**에서 시스템 버전을 확인하세요.
2. Zhuoyitong에서 **개발자 옵션**을 눌러도 반응이 없고 6자리 코드도 찾을 수 없다면 ADB를 지원하는 다른 Android 기기를 사용하세요.

- [모델 및 시스템 버전](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [모델 및 제품 버전](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [운영체제별 ADB 및 HDC 지원](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [HDC 디버깅 안내](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [Huawei HarmonyOS 앱 호환성 안내](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### 설정으로 전환하면 페어링 검색이 멈춰요

휴대폰 관리자 앱에 **앱 실행** 설정이 있는 EMUI 9.0 이상입니다.

1. **휴대폰 관리자 → 앱 실행**(Optimizer → App launch)에서 adb toolbox를 찾으세요.
2. 앱을 수동으로 관리하고 백그라운드 실행을 허용하세요. adb toolbox로 돌아가 페어링하세요.

- [Huawei 백그라운드 앱 설정](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### Wi-Fi가 약해지면 모바일 데이터로 전환되면서 디버깅이 끊겨요

설정에 **Wi-Fi**+가 있는 휴대전화입니다.

1. **설정 → Wi-Fi**의 추가 옵션에서 **Wi-Fi**+를 찾으세요.
2. **Wi-Fi**+를 잠시 끄고 디버깅에 사용하던 신뢰할 수 있는 Wi-Fi에 다시 연결하세요. 다시 연결해야 한다면 [Wi-Fi 변경 또는 휴대폰 재시작 후 확인할 사항](#adb-reconnect-after-network)을 확인하세요.

- [Huawei Wi-Fi+ 안내](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### 개발자 옵션은 작동하지만 앱과 파일이 보이지 않아요

Huawei 휴대전화나 태블릿에서 유지보수 모드를 사용 중인 경우입니다. 일부 EMUI 12–15 휴대전화에 이 설정이 있습니다.

1. 수리가 끝나면 기기 소유자가 알림창의 **유지보수 모드** 알림을 열고 **닫기**를 선택해야 합니다. **My HUAWEI → 서비스 → 빠른 서비스 → 더 보기 → 유지보수 모드**에서도 종료할 수 있습니다.
2. 안내에 따라 화면 잠금 비밀번호를 입력하고 모드를 종료한 뒤 다시 연결하세요. 수리 중 새로 만든 파일을 보관하려면 모드를 종료하기 전에 백업하세요.

- [Huawei 유지보수 모드의 앱·파일 제한](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [Huawei 유지보수 모드 및 지원 EMUI 버전](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite는 연결되지만 컴퓨터의 ADB 도구에서 휴대전화를 찾지 못해요

HiSuite가 HDB로 연결되어 있고 휴대전화가 USB 디버깅도 지원하는 경우입니다.

1. HiSuite의 HDB 설정은 **USB 디버깅**과 별개입니다. 휴대전화의 **개발자 옵션**에서 **USB 디버깅**을 켜세요.
2. **USB 디버깅을 허용하시겠습니까**?가 나타나면 신뢰할 수 있는 자신의 컴퓨터인지 확인한 뒤 **허용**을 누르세요.

- [Huawei HiSuite HDB 및 ADB 연결 안내](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### 충전 전용 모드에서 ADB가 작동하지 않아요

ADB를 지원하는 EMUI 또는 HarmonyOS 4.x 버전입니다. **개발자 옵션**에 충전 전용 모드에서 ADB 디버깅을 허용하는 설정이 있는지 확인하세요.

1. **개발자 옵션**에서 **충전 전용** 모드의 ADB 디버깅을 허용하세요.
2. **USB 디버깅**이 켜져 있는지 확인하세요.

- [모델 및 시스템 버전](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [충전 전용 모드에서 ADB 디버깅](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### ADB로 APK를 처음 설치할 때 휴대전화에 USB로 설치 안내가 나와요

XOS 16(Android 16).

1. 설치 대상 휴대전화의 **USB로 설치** 안내를 읽고 본인이 시작한 설치인지 확인하세요.
2. APK 출처를 신뢰한다면 휴대전화에서 허용한 뒤 adb toolbox로 돌아가 결과를 확인하세요.

- Infinix HOT 60 Pro+ (X6886)

- [Infinix HOT 60 Pro+의 XOS 16 업데이트 적용 범위](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB는 연결되지만 휴대전화가 APK 설치를 거부해요

Android 14를 사용하는 X678B 모델입니다.

1. 앱 스토어에서 해당 앱을 받을 수 있는지 확인하세요.
2. APK로만 제공되는 앱이라면 파일이 앱 배포자에게서 온 것인지 확인한 뒤 설치할 휴대전화의 파일 관리자에서 여세요. 계속 차단되면 안내를 읽고 배포자에게 사용할 수 있는 버전을 확인하세요.

- Infinix NOTE 30 Pro (X678B)


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### 설정으로 전환하면 앱이 페어링 서비스 검색을 중단해요

설정으로 전환할 때 검색이 멈춘다면 배터리 설정에서 **높은 백그라운드 전력 사용량** 또는 백그라운드 전원 관리를 찾으세요. 일부 OriginOS 6 기기에도 이 설정이 있습니다.

1. **설정 → 배터리 → 높은 백그라운드 전력 사용량** 또는 **백그라운드 전원 관리**에서 adb toolbox를 찾아 백그라운드 실행을 허용한 뒤 다시 페어링하세요.


<a id="iqoo-usb-simulated-touch"></a>

##### USB는 연결됐지만 탭 시뮬레이션이 작동하지 않아요

일부 OriginOS·Funtouch OS 휴대전화에는 **개발자 옵션**에 USB 탭 시뮬레이션 설정이 있습니다.

1. **개발자 옵션**에서 **USB 탭 시뮬레이션**을 켜고 다시 한 번 탭해 보세요.
2. 작업을 마치면 원래 설정으로 되돌리세요.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### 관리되는 휴대전화에서 개발자 옵션이나 USB 디버깅을 사용할 수 없어요

Kyocera Device Control 6.0으로 관리되는 휴대전화에서는 관리자가 개발자 옵션이나 USB 디버깅을 차단할 수 있습니다. Android 13–15의 DuraForce EX도 해당할 수 있습니다.

1. **개발자 옵션** 자체가 열리지 않으면 관리자에게 Device Control의 **디버깅 기능 사용 안 함**(デバッグ機能の無効化)을 확인해 달라고 요청하세요.
2. USB 디버깅 스위치만 켤 수 없다면 관리자에게 **USB 제한 → USB 디버깅 사용 안 함**(USB デバッグの無効化)을 확인해 달라고 요청하세요.

- [Kyocera Device Control 지원 기기 및 시스템](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Kyocera Device Control 6.0 디버깅 정책](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### USB-C 포트 두 개를 함께 쓰면 컴퓨터에서 태블릿을 찾지 못해요

USB-C 포트 두 개에 액세서리나 케이블을 꽂으면 태블릿은 측면의 10 Gbps 포트를 우선합니다.

1. 다른 USB-C 포트의 액세서리를 빼고 컴퓨터와 연결된 케이블만 남겨 두세요.
2. 컴퓨터가 하단 포트에 연결되어 있다면 케이블을 측면 10 Gbps 포트로 옮긴 뒤 기기 목록을 다시 확인하세요.

- Lenovo Legion Tab (TB320FC)

- [Lenovo Legion Tab USB-C 배치 및 포트 우선순위](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### Flyme 휴대전화에 연결했지만 작업할 때 권한이 부족하다고 나와요

**개발자 옵션**에서 **Flyme 결제 보호**를 찾으세요.

1. Flyme 결제 보호가 작업을 막는다면 현재 설정을 적어 두고 잠시 끄세요. 꺼져 있는 동안에는 결제 보호가 작동하지 않습니다.
2. 다시 연결한 뒤 차단된 작업을 시도하세요. 작업을 마치면 원래 설정으로 되돌리세요.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### 개발자 모드는 켜졌지만 USB 디버깅 스위치를 찾을 수 없어요

Android 11, 시스템 버전 MAS_EPD305_L81B804_T44_V09.

1. 전자책 단말기의 **설정 → 앱 관리**에서 **USB 디버깅**을 켜세요.
2. 컴퓨터에 기기가 표시되는지 확인하세요. 계속 보이지 않으면 [USB 디버깅이 작동하지 않을 때](#usb-debugging)를 확인하세요.

- Moaan InkPalm Plus


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### USB 디버깅을 사용한 뒤 재시작하면 무선 디버깅에 IP 주소만 있고 포트가 없어요

Android 15에서 USB 디버깅을 사용한 뒤 재시작하면 발생할 수 있습니다.

1. 연결할 휴대전화의 **개발자 옵션**에서 **무선 디버깅**을 껐다 켜세요.
2. **IP 주소 및 포트**에 두 값이 모두 나타나면 adb toolbox에서 새 포트로 다시 연결하세요.

- motorola edge 40 neo

- [motorola edge 40 neo Android 15 설명서](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### 보안 폴더 안의 앱에서 페어링 알림이 나타나지 않아요

Android 13, 14 또는 16의 Moto Secure **보안 폴더** 안에 adb toolbox를 설치했다면 폴더가 알림을 숨기고 있는지 확인하세요.

1. 보안 폴더 밖에 설치한 adb toolbox로 페어링할 수 있습니다.
2. 폴더 안에서 페어링하려면 폴더 잠금을 풀고 메뉴의 **알림 관리자**를 여세요. 최신 버전이라면 **추가 설정 → 알림 관리자**를 여세요. 알림을 허용한 뒤 다시 페어링하세요.

- [Android 13 Moto Secure 알림](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Android 14 Moto Secure 알림](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Android 16 Moto Secure 알림](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### Moto Unplugged를 켜면 페어링 알림이 보이지 않아요

Android 14·16의 Moto Unplugged는 알림창에서 알림을 숨깁니다.

1. 빠른 설정이나 홈 화면 위젯에서 Moto Unplugged를 종료하세요.
2. adb toolbox를 다시 열고 페어링하세요. 알림창을 내려 페어링 알림을 확인하세요.

- [Android 14 Moto Unplugged 안내](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Android 16 Moto Unplugged 안내](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### 절전 모드에서 adb toolbox 아이콘이 회색으로 표시되고 페어링 알림이 보이지 않아요

Android 16에서 **최대 절전 모드(Maximum battery saver**)가 켜진 경우입니다.

1. 빠른 설정에서 **절전 모드**를 길게 누르세요. **표준**으로 바꾸거나 절전 모드를 잠시 끄세요.
2. adb toolbox 아이콘이 원래대로 돌아오면 앱을 열고 페어링하세요.

- [Android 16 Motorola 최대 절전 모드](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### 화면이 꺼질 때만 연결이 끊겨요

Android 16.

1. **설정 → 배터리 → 앱 대기 최적화**에서 adb toolbox를 선택하세요.
2. 앱의 자동 최적화를 끄세요. **대기 절전 최적화(Standby sleep optimization**)를 **최적화하지 않음**으로 바꾸고 화면을 꺼서 다시 확인하세요.

- moto g35 5G

- [moto g35 5G 대기 최적화 설정](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### 화면 공유 중에 페어링 알림이 열리지 않아요

OxygenOS 15.0.0.203을 사용하는 CPH2451 모델입니다.

1. 화면 공유를 중단하고 다시 페어링하세요. 알림이 여전히 없다면 [페어링 코드는 보이는데 알림이 없을 때](#pairing-notification-missing)를 확인하세요.

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### 화면을 잠그거나 잠금을 풀면 디버깅이 잠시 끊겨요

Android 16에서 고정 포트 5555를 사용하는 경우입니다.

1. 휴대전화가 다시 온라인 상태가 되면 작업을 계속하세요.
2. 오프라인 상태가 계속되면 adb toolbox에서 다시 연결하세요.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### ADB 권한 제한

OnePlus Nord CE5(OxygenOS 16.0.0)에 연결했지만 작업할 때 권한이 부족하다고 나오거나, OnePlus 15(ColorOS 16.0.8.301(CN01B60P01))에서 **권한 모니터링**을 찾을 수 없는 경우입니다.

1. **개발자 옵션**에서 아래에 설명된 스위치를 찾으세요. 바꾸기 전에 원래 켜져 있었는지 꺼져 있었는지 적어 두세요.
2. 스위치 이름이 **권한 모니터링**이면 끄세요. **권한 모니터링 사용 안 함** 또는 **시스템 최적화 사용 안 함(Disable system optimization**)이면 잠시 켜세요.
3. adb toolbox에서 다시 연결한 뒤 작업을 재시도하세요. 작업 후에는 스위치를 원래대로 되돌리세요.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### 파일 전송은 되지만 컴퓨터에서 USB 디버깅 기기를 찾지 못해요

휴대전화가 OxygenOS 15(CPH2573_15.0.0.840(EX01V80P01))이고 컴퓨터가 Windows 10인 경우입니다.

1. 개발자 옵션에 **권한 모니터링 사용 안 함**이 있다면 잠시 켜세요. 휴대전화를 재시작하고 USB 모드를 **파일 전송**으로 바꾸세요.
2. 기기 목록을 확인하세요. 휴대전화에서 컴퓨터 연결을 다시 허용한 뒤 **권한 모니터링 사용 안 함**을 원래 설정으로 되돌리고 연결이 유지되는지 확인하세요.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### 휴대폰 관리자에서 최적화한 뒤 개발자 옵션을 찾을 수 없어요

1. **설정 → 기기 정보 → 버전**에서 **빌드 번호**를 7번 누르세요.
2. **개발자 옵션**으로 돌아가 **무선 디버깅**이 켜져 있는지 확인하세요.

- [OPPO 개발자 옵션 안내](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### 휴대전화는 Wi-Fi에 연결되어 있는데 adb toolbox에서만 다른 기기에 연결하지 못해요

앱별 네트워크 접근 설정이 있는 ColorOS 7 이상입니다.

1. **설정 → 모바일 네트워크** 또는 **SIM 카드 및 모바일 데이터**를 열고 **데이터 사용량**에서 앱 네트워크 권한을 찾으세요.
2. adb toolbox의 Wi-Fi 사용을 허용하세요. 그래도 기기를 찾지 못하면 [페어링 서비스 검색이 끝나지 않을 때](#pairing-service-search)를 확인하세요.

- [OPPO 앱 네트워크 권한](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### 연결이 끊기거나 화면이 꺼진 후 TCP/IP가 작동하지 않을 때

일부 OPPO 휴대전화는 연결이 끊기거나 화면이 꺼지면 TCP/IP 포트가 작동하지 않을 수 있습니다. 다시 연결되지 않으면 TCP/IP를 다시 켜세요.

1. USB 케이블로 휴대전화를 컴퓨터에 연결한 뒤, [컴퓨터로 무선 디버깅 켜기](open-wireless-debugging.md) 안내에 따라 TCP/IP를 다시 켜세요.
2. adb toolbox로 돌아가 기기에 다시 연결하세요.


<a id="oppo-adb-permissions"></a>

##### ADB 권한 제한

작업할 때 권한이 부족하다고 나오면 먼저 **개발자 옵션**에서 **권한 모니터링**을 찾으세요.

1. 스위치의 원래 상태를 적어 두세요. **권한 모니터링**은 끄고, 스위치 이름이 **권한 모니터링 사용 안 함**이라면 켜세요.
2. 다시 연결한 뒤 차단된 작업을 시도하세요. 작업을 마치면 원래 설정으로 되돌리세요.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### 보안 앱으로 검사한 뒤 개발자 옵션을 찾을 수 없어요

1. **휴대전화 정보**를 열고 OS 또는 MIUI 버전을 여러 번 누르세요.
2. **추가 설정 → 개발자 옵션**에서 **USB 디버깅**이 켜져 있는지 확인하세요.
3. 디버깅을 마칠 때까지 휴대전화 검사나 최적화를 다시 실행하지 마세요.

- [보안 앱에서 최적화한 뒤 개발자 옵션을 찾을 수 없음](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### 코드를 입력하자마자 페어링에 실패해요

MIUI 알림 설정에 **알림 표시 스타일**이 있는지 확인하세요.

1. **알림 설정 → 알림 표시 스타일**에서 **기본 Android 스타일**을 선택하세요.
2. 페어링 창을 다시 열고 새로 표시된 6자리 코드를 페어링 알림에 입력하세요.
3. **무선 디버깅 → 페어링된 기기**에 새 항목이 나타나면 adb toolbox에서 연결하세요.


<a id="poco-adb-permissions"></a>

##### 휴대전화에 연결했지만 작업할 때 권한이 부족하다고 나와요

**개발자 옵션**에서 **USB 디버깅(보안 설정**)을 찾으세요.

1. 개발자 옵션에서 **USB 디버깅**과 **USB 디버깅(보안 설정**)을 모두 켜세요.
2. 계정이나 SIM 인증을 요구하면 화면의 안내에 따라 완료하세요.
3. 다시 연결한 뒤 작업을 재시도하세요. 다른 앱의 비공개 파일은 Android에서 계속 접근을 차단할 수 있습니다.


<a id="poco-miui-debugging-account"></a>

##### 디버깅 스위치를 켤 때 계정 로그인이나 SIM 삽입을 요구해요

일부 MIUI·HyperOS 휴대전화에서 **USB 디버깅(보안 설정)** 또는 **USB로 설치**를 켜면 이 안내가 표시됩니다.

1. 휴대전화의 인터넷 연결을 유지하세요. 화면 안내에 따라 자신의 Xiaomi 계정에 로그인하거나 자신의 SIM 카드가 인식되는지 확인하세요.
2. **개발자 옵션**으로 돌아가 같은 스위치를 다시 켜세요. 계속 일시적으로 제한되었다는 메시지가 나오면 Xiaomi 지원팀에 문의하세요.

- [Xiaomi USB 설치의 SIM 제한](https://privacy.mi.com/security-pad-global/en_US/)

##### 휴대전화에 연결했지만 키 입력 시뮬레이션이 작동하지 않아요

Android 12이며 개발자 옵션에 **USB 디버깅(보안 설정**)이 있는 경우입니다.

1. 개발자 옵션에서 **USB 디버깅**과 **USB 디버깅(보안 설정**)을 켜세요.
2. 시스템이 계정이나 SIM 확인을 요청하면 먼저 휴대전화의 안내에 따라 확인을 완료하세요.
3. 휴대전화를 재시작하고 adb toolbox에서 다시 연결한 뒤 키 입력을 시도하세요.

- POCO F3

- [Android 공식 기기 디버깅 설정 안내](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### 무선 디버깅으로 연결했지만 작업할 때 권한이 부족하다고 나와요

개발자 옵션에 **권한 모니터링 사용 안 함**이 있는 Android 13(realme UI 4.0)입니다.

1. **개발자 옵션**의 **앱** 항목으로 내려가 맨 아래의 **권한 모니터링 사용 안 함**을 켜세요.
2. adb toolbox로 돌아가 작업을 다시 시도하세요. 작업 후에는 원래 설정으로 되돌리세요.

- realme GT 2 Pro

- [realme GT 2 Pro Android 13 안내](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### 업데이트 후 USB로 충전만 되고 모드 선택 창도 나타나지 않아요

REDMAGICOS10.0.6MR1_EU에서 USB 디버깅을 켰지만 기기가 충전만 되는 경우입니다.

1. 작업을 저장하세요. 휴대전화의 전원을 완전히 끈 뒤 전원 버튼으로 다시 켜세요.
2. 계속 발생하면 **시스템 업데이트**에서 새 버전을 확인하세요.

- REDMAGIC 9S Pro (NX769J)

- [REDMAGIC 9S Pro 공식 출시 노트](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### 화면이 꺼지면 기기를 찾지 못하고 화면을 켜면 다시 찾을 수 있어요

HyperOS OS4.0.5(Android 16).

1. 연결할 휴대전화의 화면을 켜고 **무선 디버깅** 기본 화면에서 현재 IP 주소와 연결 포트를 확인하세요.
2. 페어링이 유지되어 있다면 해당 주소와 포트를 adb toolbox에 입력해 다시 연결하세요.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### 예약 종료 때문에 디버깅이 끊겨요

매번 같은 시간에 연결이 끊긴다면 먼저 휴대전화에 종료 예약이 설정되어 있는지 확인하세요.

1. **설정 → 배터리 → 추가 기능 → 전원 켜기/끄기 예약**에서 종료 시간을 확인하세요.
2. 디버깅이 끝난 뒤 종료되도록 시간을 바꾸세요. 이미 꺼졌다면 전원을 켜고 잠금을 푼 뒤 **무선 디버깅**을 확인하고 다시 연결하세요.

- REDMI Note 13 Pro 5G

- [REDMI Note 13 Pro 5G 전원 예약 문제 해결](https://www.mi.com/global/support/faq/details/KA-569519/)

##### 휴대전화에 연결했지만 키 입력 시뮬레이션이 작동하지 않아요

Android 12이며 개발자 옵션에 **USB 디버깅(보안 설정**)이 있는 경우입니다.

1. 개발자 옵션에서 **USB 디버깅**과 **USB 디버깅(보안 설정**)을 켜세요.
2. 시스템이 계정이나 SIM 확인을 요청하면 먼저 휴대전화의 안내에 따라 확인을 완료하세요.
3. 휴대전화를 재시작하고 adb toolbox에서 다시 연결한 뒤 키 입력을 시도하세요.

- Redmi K40

- [Android 공식 기기 디버깅 설정 안내](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### 디버깅 스위치를 켤 때 계정 로그인이나 SIM 삽입을 요구해요

일부 MIUI·HyperOS 휴대전화에서 **USB 디버깅(보안 설정)** 또는 **USB로 설치**를 켜면 이 안내가 표시됩니다.

1. 휴대전화의 인터넷 연결을 유지하세요. 화면 안내에 따라 자신의 Xiaomi 계정에 로그인하거나 자신의 SIM 카드가 인식되는지 확인하세요.
2. **개발자 옵션**으로 돌아가 같은 스위치를 다시 켜세요. 계속 일시적으로 제한되었다는 메시지가 나오면 Xiaomi 지원팀에 문의하세요.

- [Xiaomi USB 설치의 SIM 제한](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### 개발자 옵션이 전혀 열리지 않아요

조직에서 관리하는 Android 11 이상의 Samsung 휴대전화입니다.

1. 관리자에게 Knox Guard가 ADB와 개발자 모드를 차단했는지 확인해 달라고 요청하세요.

- [Samsung Knox Guard 디버깅 정책](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### 보안 위험 자동 차단이 디버깅을 막아요

One UI 6.0 이상입니다. Galaxy S23 Ultra에서 디버깅 스위치 두 개가 모두 회색이라면 보안 위험 자동 차단을 확인하세요.

1. **설정 → 보안 및 개인정보 보호 → 보안 위험 자동 차단**에서 켜져 있는지 확인하세요.
2. 본인 소유의 기기이고 주변 기기와 네트워크를 모두 신뢰할 수 있는지 확인한 뒤 **보안 위험 자동 차단**을 잠시 끄세요. **개발자 옵션**으로 돌아가 필요한 디버깅 스위치를 켜세요. 디버깅이 끝나면 보호 기능을 다시 켜세요.
3. 디버깅이 되다가 멈췄다면 **자동으로 켜기**를 확인하세요. One UI 8.5 이상에서는 이 설정이 켜져 있으면 약 30분 후 자동 차단이 다시 켜집니다.
4. 학교나 회사에서 관리하는 기기라 스위치를 바꿀 수 없다면 관리자에게 자동 차단 설정을 확인해 달라고 요청하세요.

- [모델 및 One UI 버전](https://www.samsung.com/us/support/answer/ANS10001639/)
- [모델 및 One UI 업데이트 안내](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [자동 차단 및 USB 제한](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Samsung 보안 위험 자동 차단이 30분 후 다시 켜지는 규칙](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [관리 기기의 Samsung 자동 차단 정책](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### 페어링 코드는 보이지만 알림에 입력란이 없어요

1. **설정 → 알림 → 고급 설정**에서 **앱별 알림 카테고리 관리**를 켜세요.
2. **설정 → 애플리케이션 → adb toolbox → 알림 → 알림 카테고리**에서 **무선 페어링 발견**을 켠 뒤 다시 페어링하세요. 그래도 알림이 없다면 [페어링 코드는 보이는데 알림이 없을 때](#pairing-notification-missing)를 확인하세요.

- [Samsung 알림 카테고리 설정](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### 보안 폴더의 adb toolbox에서 페어링 알림이 나타나지 않아요

adb toolbox가 Samsung **보안 폴더** 안에 설치된 경우입니다.

1. **보안 폴더 → 더보기 → 설정 → 알림 → 앱 알림**에서 adb toolbox의 알림이 허용되어 있는지 확인하세요.
2. 보안 폴더를 잠근 뒤에만 알림을 받지 못한다면 잠금을 풀고 폴더 안의 adb toolbox를 열어 다시 페어링하세요.

- [Samsung 보안 폴더 알림 문제 해결](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### 방해 금지 모드를 켜면 알림창에도 페어링 알림이 보이지 않아요

**방해 금지**가 **모두 숨기기** 또는 알림창에서 알림 숨기기로 설정된 경우입니다.

1. 빠른 설정에서 **방해 금지**를 길게 누른 뒤 **방해 금지 중 허용 → 앱 알림**을 여세요.
2. 알림을 표시할 수 있는 앱에 adb toolbox를 추가한 뒤 페어링을 시작하세요.

- [Samsung 방해 금지 알림 설정](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### 설정으로 전환하면 adb toolbox가 검색을 중단해요

1. **설정 → 배터리 → 백그라운드 앱 사용 제한 → 초절전 상태 앱**을 여세요.
2. 목록에 adb toolbox가 있다면 해당 목록에서 뺀 뒤 앱을 다시 열고 페어링하세요. 그래도 기기를 찾지 못하면 [페어링 서비스 검색이 끝나지 않을 때](#pairing-service-search)를 확인하세요.

- [Samsung 초절전 상태 앱 설정](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### 사용하지 않을 때 휴대전화가 재시작되어 디버깅이 끊겨요

휴대전화가 스스로 재시작된다면 디바이스 케어에서 **필요 시 다시 시작** 또는 **예약 시간에 다시 시작**이 켜져 있는지 확인하세요.

1. **설정 → 디바이스 케어 → 자동 최적화 → 자동으로 다시 시작**을 여세요.
2. 디버깅 중에는 **필요 시 다시 시작**을 잠시 끄거나 예약 시간을 뒤로 미루세요.
3. 이미 재시작되었다면 잠금을 풀고 **무선 디버깅**을 확인한 뒤 다시 연결하세요.

- [Samsung 자동 최적화 및 재시작 안내](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### 화면 잠금 PIN을 입력한 뒤 디버깅이 끊겨요

Android 16에서 USB 또는 고정 Wi-Fi 포트를 사용하는 경우입니다.

1. 잠금을 풀고 홈 화면이 나타날 때까지 기다린 뒤 adb toolbox에서 다시 연결하세요.
2. 기기가 온라인 상태로 돌아오면 작업을 계속하세요.

- Samsung Galaxy S21 FE 5G (SM-G990B)

- [Samsung Galaxy S21 FE 모델 및 Android 16 설명서](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### 수리 모드에 들어간 뒤 기존 앱이나 파일이 보이지 않아요

One UI 5 이상.

1. 수리가 끝나면 휴대폰 소유자가 **설정 → 디바이스 케어 → 수리 모드**에서 종료 및 재시작을 선택하고 안내에 따라 본인 인증을 해야 합니다.
2. 재시작 후 소유자 계정으로 돌아가 adb toolbox에서 기존 앱과 파일을 확인하세요.

- [Samsung 수리 모드 안내](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### 메신저 복제 앱에서 저장한 파일이 adb toolbox에 보이지 않아요

Android 11의 Galaxy Note10+에서 **듀얼 메신저**(Dual Messenger)로 다운로드한 파일은 따로 저장됩니다.

1. 휴대전화의 **내 파일 → 내장 저장공간 → DualApp → DCIM**에서 메신저 폴더를 여세요.
2. 내 파일에서 복사나 공유가 가능하다면 소유자 계정의 **Download** 같은 일반 폴더에 저장한 뒤 adb toolbox에서 확인하세요.

- Samsung Galaxy Note10+

- [Samsung 듀얼 메신저 안내](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### 회사·학교에서 관리하는 Samsung 기기의 여러 앱에서 스크린샷이 안 돼요

Knox Manage를 사용하는 Android 8 이상이며 관리자가 화면 캡처를 차단한 경우입니다.

1. 휴대전화나 직장 프로필에서 일반 화면 몇 개를 열고 휴대전화의 기본 스크린샷 기능으로 촬영해 보세요.
2. 관리자가 스크린샷을 제한했다는 안내가 나오면 관리자에게 Knox Manage의 화면 캡처 설정을 확인해 달라고 요청하세요.

- [Samsung Knox Manage 화면 캡처 설정](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### 컴퓨터에 연결하거나 USB 모드를 바꾸면 디버깅이 끊겨요

Galaxy S20(One UI 5.1, Android 13)에서는 컴퓨터에 연결할 때, Galaxy S23(One UI 9, Android 17)에서는 USB를 **파일 전송**으로 바꿀 때 발생할 수 있습니다.

1. 기기 목록에 휴대전화가 다시 나타날 때까지 기다리세요.
2. 다시 연결한 뒤 작업을 계속하세요.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Samsung One UI 9 버전 안내](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### DeX Station에 휴대폰을 올려놓고 컴퓨터로 디버깅하면 DeX가 종료돼요

휴대전화가 DeX Station 도크에서 DeX를 실행 중인 경우입니다.

1. DeX를 계속 쓰려면 휴대전화와 디버깅에 사용할 기기를 같은 신뢰할 수 있는 네트워크에 연결하세요.
2. 휴대전화가 무선 디버깅을 지원하면 Wi-Fi로 작업을 계속하세요.

- [Samsung DeX Station 디버깅 안내](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### 한 시간 동안 잠가 둔 뒤 컴퓨터에 연결하면 충전만 돼요

One UI 7에서 **잠긴 상태에서 USB 연결 차단**이 켜진 경우입니다. 휴대전화가 한 시간 동안 잠겨 있으면 새 USB 연결이 제한됩니다.

1. 잠금을 풀고 다시 연결하라는 안내가 나오면 먼저 휴대전화 잠금을 푸세요.
2. 컴퓨터에 다시 연결하고 USB 디버깅이 작동하는지 확인하세요.

- [Samsung One UI 7 잠금 중 USB 제한](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### 절전 모드를 켜면 페어링 서비스를 찾지 못해요

**長エネスイッチ** 절전 설정이 켜진 경우입니다.

1. **長エネスイッチ**를 잠시 끄고 같은 Wi-Fi 연결을 유지하세요.
2. adb toolbox로 돌아가 다시 페어링하세요.

- AQUOS sense8

- [AQUOS sense8 절전 설정](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### 충전 도크에서 꺼낸 뒤 잠시 지나면 휴대폰이 자동으로 꺼져요

Android 14의 **USB 절전**(USB Power Saving)에서 외부 전원 연결 해제 후 전원을 끄도록 설정된 경우입니다.

1. 전원을 켜고 잠금을 푼 뒤 **설정 → 배터리**에서 **USB 절전**(USB Power Saving)을 찾으세요.
2. 전원 연결이 해제된 뒤의 **자동 전원 끄기**(Automatic power OFF) 설정을 확인하세요. 직접 설정했다면 대기 시간을 늘리거나 끈 뒤 adb toolbox에서 다시 연결하세요.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Sonim XP Pro USB 절전 안내](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Sonim XP Pro Thermal USB 절전 안내](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### STAMINA를 켠 상태에서 설정으로 전환하면 페어링 서비스를 찾지 못해요

먼저 STAMINA가 켜져 있고 시스템에서 앱별 백그라운드 배터리 사용을 설정할 수 있는지 확인하세요.

1. **설정 → 앱 → adb toolbox → 앱 배터리 사용량**을 여세요.
2. **백그라운드 사용 허용**을 켜고 **제한 없음**을 선택한 뒤 adb toolbox로 돌아가 페어링하세요.

- [Sony STAMINA 설정](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Sony 앱 배터리 사용량 설정](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### 휴대전화가 USB 모드를 선택하라고 해요

1. 현재 모드를 유지하고 창을 닫으세요.
2. **USB 디버깅을 허용하시겠습니까**?가 나타나면 자신의 컴퓨터인지 확인한 뒤 허용하세요.
3. 컴퓨터의 기기 목록에 휴대전화가 남아 있는지 확인하세요.

- [Xperia USB 연결 안내](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### 빌드 번호를 찾을 수 없고 확인 키를 눌러도 개발자 옵션이 나타나지 않아요

Android 11이며 **소프트웨어 정보**에 **SVN**이 표시되는 경우입니다.

1. 휴대폰에서 **설정 → 휴대전화 정보 → 소프트웨어 정보**를 열고 커서를 **SVN**으로 옮기세요.
2. 개발자 모드가 켜졌다는 메시지가 나올 때까지 화면 아래 왼쪽 소프트 키를 연속으로 누르세요. 설정으로 돌아가 **개발자 옵션**이 나타나는지 확인하세요.

- TCL FLIP Go (4058W)

- [TCL FLIP Go 공식 모델 및 지원](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### 화면이 꺼지면 페어링 검색이 멈춰요

Jelly 2(Android 11)과 Jelly Star(Android 13)입니다. 배터리 최적화를 바꾼 뒤에도 화면이 꺼질 때 검색이 멈춘다면 아래 두 설정을 확인하세요.

1. **설정 → DuraSpeed**에서 adb toolbox의 백그라운드 실행을 허용하세요.
2. **설정 → 스마트 지원 → 앱 차단기(App blocker**)에서 adb toolbox가 차단되어 있지 않은지 확인한 뒤 다시 페어링하세요.

- [Android 11 백그라운드 앱 안내](https://www.unihertz.com/products/jelly-2)
- [Android 13 백그라운드 앱 안내](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### 설정을 열거나 화면을 끄면 검색이 멈춰요

배터리 설정에 백그라운드 전원 관리가 있는 OriginOS입니다.

1. adb toolbox의 기기 검색만 멈춘다면 **설정 → 배터리 → 백그라운드 전원 관리**에서 adb toolbox를 선택하고 높은 백그라운드 전력 사용을 허용하세요.
2. **수면 모드**가 Wi-Fi도 끊는다면 **설정 → 배터리**에서 잠시 끄세요. Wi-Fi에 다시 접속하고 adb toolbox에서 연결하세요.

- [vivo 백그라운드 전력 및 네트워크 설정](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [vivo 수면 모드의 Wi-Fi 연결 해제](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### 모바일 데이터로 전환되면 디버깅이 끊겨요

OriginOS의 **네트워크 도우미**에서 **데이터 네트워크 자동 전환**이 켜진 경우입니다.

1. **설정 → WLAN → 네트워크 도우미**에서 **데이터 네트워크 자동 전환**을 잠시 끄세요. 원래 Wi-Fi에 다시 연결한 뒤 adb toolbox를 열고 다시 연결하세요.

- [vivo 데이터 네트워크 자동 전환 문제 해결](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### 비밀번호 화면을 캡처하면 검게 나와요

OriginOS 4(Android 14)에서 보안 입력 또는 화면 캡처·녹화 보호가 켜진 경우입니다.

1. 휴대전화에서 비밀번호를 입력하세요. 비밀번호 화면을 나간 뒤 스크린샷을 찍으세요.

- vivo S18

- [vivo S18 시스템 사양](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### USB는 연결됐지만 탭 시뮬레이션이 작동하지 않아요

일부 OriginOS·Funtouch OS 휴대전화에는 **개발자 옵션**에 USB 탭 시뮬레이션 설정이 있습니다.

1. **개발자 옵션**에서 **USB 탭 시뮬레이션**을 켜고 다시 한 번 탭해 보세요.
2. 작업을 마치면 원래 설정으로 되돌리세요.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### 보안 앱으로 검사한 뒤 개발자 옵션을 찾을 수 없어요

1. **휴대전화 정보**를 열고 OS 또는 MIUI 버전을 여러 번 누르세요.
2. **추가 설정 → 개발자 옵션**에서 **USB 디버깅**이 켜져 있는지 확인하세요.
3. 디버깅을 마칠 때까지 휴대전화 검사나 최적화를 다시 실행하지 마세요.

- [모델 및 시스템 버전](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [Xiaomi 보안 앱 기능](https://www.mi.com/global/support/faq/details/KA-507670/)
- [최적화 후 개발자 옵션이 숨겨져요](https://www.mi.com/global/support/faq/details/KA-168765/)
- [개발자 옵션 찾기](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### 코드를 입력하자마자 페어링에 실패해요

MIUI 알림 설정에 **알림 표시 스타일**이 있는지 확인하세요.

1. **알림 설정 → 알림 표시 스타일**에서 **기본 Android 스타일**을 선택하세요.
2. 페어링 창을 다시 열고 새로 표시된 6자리 코드를 페어링 알림에 입력하세요.
3. **무선 디버깅 → 페어링된 기기**에 새 항목이 나타나면 adb toolbox에서 연결하세요.


<a id="xiaomi-network-switching"></a>

##### 휴대전화가 네트워크를 자동으로 바꾸면 디버깅이 끊겨요

연결이 끊길 때 휴대전화의 네트워크가 바뀌었다면 **네트워크 전환** 설정을 확인하세요.

1. **설정 → Wi-Fi → 네트워크 가속**에서 **네트워크 전환**을 찾으세요.
2. **네트워크 전환**을 잠시 끄고 디버깅에 사용하던 신뢰할 수 있는 Wi-Fi에 다시 연결하세요. 계속 연결되지 않으면 [Wi-Fi 변경·재시작 후 다시 연결하는 방법](#adb-reconnect-after-network)을 확인하세요.

- [Xiaomi 네트워크 전환 안내](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### 휴대전화에 연결했지만 키 입력 시뮬레이션이 작동하지 않아요

Android 12이며 개발자 옵션에 **USB 디버깅(보안 설정**)이 있는 경우입니다.

1. 개발자 옵션에서 **USB 디버깅**과 **USB 디버깅(보안 설정**)을 켜세요.
2. 시스템이 계정이나 SIM 확인을 요청하면 먼저 휴대전화의 안내에 따라 확인을 완료하세요.
3. 휴대전화를 재시작하고 adb toolbox에서 다시 연결한 뒤 키 입력을 시도하세요.

- Mi 11X

- [Android 공식 기기 디버깅 설정 안내](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### 휴대전화에 연결했지만 작업할 때 권한이 부족하다고 나와요

**개발자 옵션**에서 **USB 디버깅(보안 설정**)을 찾으세요.

1. 개발자 옵션에서 **USB 디버깅**과 **USB 디버깅(보안 설정**)을 모두 켜세요.
2. 계정이나 SIM 인증을 요구하면 화면의 안내에 따라 완료하세요.
3. 다시 연결한 뒤 작업을 재시도하세요. 다른 앱의 비공개 파일은 Android에서 계속 접근을 차단할 수 있습니다.
4. 키 입력 시뮬레이션이 계속 작동하지 않으면 휴대전화를 재시작하세요. 다시 연결한 뒤 키 입력이 되는지 확인하세요.


<a id="miui-debugging-sim-account"></a>

##### 디버깅 스위치를 켤 때 계정 로그인이나 SIM 삽입을 요구해요

일부 MIUI·HyperOS 휴대전화에서 **USB 디버깅(보안 설정)** 또는 **USB로 설치**를 켜면 이 안내가 표시됩니다.

1. 휴대전화의 인터넷 연결을 유지하세요. 화면 안내에 따라 자신의 Xiaomi 계정에 로그인하거나 자신의 SIM 카드가 인식되는지 확인하세요.
2. **개발자 옵션**으로 돌아가 같은 스위치를 다시 켜세요. 계속 일시적으로 제한되었다는 메시지가 나오면 Xiaomi 지원팀에 문의하세요.

- [Xiaomi USB 설치의 SIM 제한](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### 듀얼 앱을 열면 원래 앱이 실행돼요

MIUI 또는 HyperOS에서 **듀얼 앱**이 켜진 경우입니다.

1. 연결할 휴대전화의 홈 화면에서 듀얼 앱 배지가 붙은 아이콘을 누르세요.
2. 복제 앱의 계정이 보이면 작업을 계속하세요.

- [Xiaomi 듀얼 앱 안내](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Android에서 사용자별로 앱을 실행하는 방법](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB는 연결되지만 USB로 APK를 설치하면 차단돼요

MIUI의 **개발자 옵션**에 별도의 **USB로 설치** 스위치가 있고 INSTALL_FAILED_USER_RESTRICTED 오류가 나타나는 경우입니다.

1. APK 출처를 신뢰할 수 있는지 확인하세요. 휴대전화 잠금을 풀고 확인을 기다리는 설치 창이 있는지 살펴보세요.
2. **USB로 설치**가 꺼져 있다면 켜고 APK를 다시 설치하세요. 원래 앱 스토어에서 설치해도 됩니다.
3. **USB로 설치**를 켤 때 로그인이나 SIM 인증을 요구하면 [계정 로그인이나 SIM 삽입을 요구할 때](#miui-debugging-sim-account)를 확인하세요.

- [Xiaomi USB 설치 제한](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### 운영체제 선택

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### 방화벽이 무선 연결을 차단해요

**방화벽(Firewall**)에서 adb toolbox의 Wi-Fi 또는 백그라운드 네트워크 접근을 제한했다면 해당 설정을 확인하세요.

1. CalyxOS 방화벽을 열고 adb toolbox가 현재 네트워크를 사용하도록 허용한 뒤 다시 페어링하세요.

- [CalyxOS 방화벽에서 앱 네트워크 접근 허용](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### 휴대전화가 잠겨 있으면 USB 디버깅이 시작되지 않아요

기본 USB 설정에서는 잠금 화면이 새 USB 기기 연결을 제한합니다. 잠긴 Fairphone 5가 새 USB 기기를 계속 허용한다면 CalyxOS 6.4.1 이상으로 업데이트하세요.

1. 휴대전화 잠금을 푼 뒤 자신의 컴퓨터에 다시 연결하세요.
2. 잠금을 풀어도 충전만 된다면 **설정 → 보안 및 개인정보 보호 → USB 제한**이 항상 차단으로 설정되어 있는지 확인하세요. USB 연결이 허용되어 있는데도 창이 없다면 [USB 디버깅 허용 창이 나타나지 않을 때](#usb-authorization-missing)를 확인하세요.

- [CalyxOS 기본 USB 제한](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Fairphone 5 USB 연결 제한](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### 무선 디버깅 빠른 설정이 사라졌어요

Android 17로 업그레이드하면 해당 타일이 사라질 수 있습니다.

1. **설정 → 시스템 → 개발자 옵션**에서 **무선 디버깅**을 켜세요.

- [Android 무선 디버깅 설정](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### 네트워크 권한을 끄면 adb toolbox에서 기기를 찾지 못해요

adb toolbox의 **네트워크** 권한을 끄면 로컬 주소로도 이 휴대폰에 연결할 수 없습니다.

1. Android 설정에서 adb toolbox의 **앱 정보**를 열고 **네트워크**를 켠 뒤 다시 페어링하세요. 그래도 기기를 찾지 못하면 [페어링 서비스 검색이 끝나지 않을 때](#pairing-service-search)를 확인하세요.

- [GrapheneOS 네트워크 권한](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### 잠금을 풀어도 USB로 충전만 돼요

**USB-C 포트**가 **충전 전용**으로 설정되어 있는지 확인하세요.

1. **설정 → 보안 → 익스플로잇 보호 → USB-C 포트**에서 모드를 확인하세요.
2. USB 디버깅에는 기본값인 **잠긴 상태에서 충전 전용**을 선택하세요. 자신의 컴퓨터에 연결하기 전에 잠금을 푸세요. 허용 창이 없다면 [USB 디버깅 허용 창이 나타나지 않을 때](#usb-authorization-missing)를 확인하세요.

- [GrapheneOS USB-C 포트 설정](https://grapheneos.org/faq#file-transfer)

<a id="adyen-payment-terminal-no-adb"></a>

<a id="clover-station-sandbox-wifi-adb"></a>

<a id="epson-moverio-bo-ic400-wifi-channels"></a>

<a id="firefly-adb-over-network"></a>

<a id="pixel-watch-only-24ghz-wifi"></a>

<a id="htc-vive-focus-kiosk-usb-debugging"></a>

<a id="magic-leap-2-wireless-adb"></a>

<a id="meta-quest-2-horizon-26-wifi"></a>

<a id="meta-quest-v63-wireless-authorization-black-screen"></a>

<a id="meta-quest-adb-cloud-backup"></a>

<a id="oneplus-watch-power-saver-adb"></a>

<a id="pax-production-terminal-no-adb"></a>

<a id="philips-10bdl4551t-network-adb-disabled"></a>

<a id="prodvx-adb-over-tcp"></a>

<a id="raspberry-pi-konstakang-network-adb"></a>

<a id="realwear-fort-ari-adb-disabled"></a>

<a id="galaxy-watch-tizen-no-adb"></a>

<a id="galaxy-watch-bluetooth-debugging"></a>

<a id="sony-xperia-sailfish-os-debugging"></a>

<a id="viture-pro-neckband-wireless-prompt"></a>

<a id="wizarpos-q2-production-no-adb"></a>

<a id="zebra-et401-wireless-debugging-switches"></a>

<a id="zebra-device-guardian-lifeguard-adb-install"></a>

<a id="zebra-ehs-config-adb-file-access"></a>

<a id="wireless-pairing"></a>

## 무선 페어링 실패


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### 무선 디버깅을 찾을 수 없음

1. 휴대폰에서 페어링 코드로 연결하려면 Android 11 이상이 필요합니다. **설정 → 휴대전화 정보**에서 버전을 확인한 뒤 **개발자 옵션**에서 **무선 디버깅**을 찾으세요.
2. 휴대폰이 핫스팟만 제공하거나 이더넷에만 연결되어 있다면 먼저 신뢰할 수 있는 Wi-Fi에 접속하세요. 스위치가 있는데 사용할 수 없다면 [디버깅 스위치 비활성화](#debugging-switch-blocked)를 참고하세요.
3. 스위치가 없으면 [컴퓨터로 무선 디버깅을 켤 수 있습니다](open-wireless-debugging.md).

- [Android 무선 디버깅 가이드](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### adb toolbox가 페어링 서비스를 계속 찾음

1. 먼저 연결할 기기에서 **페어링 코드로 기기 페어링** 창을 열고 그대로 두세요. adb toolbox를 실행하는 휴대폰의 설정에서 앱의 백그라운드 실행을 허용하세요. Android 17 이상에서 로컬 네트워크 권한을 요청하면 **허용**을 누르세요. 이전에 거부했다면 adb toolbox의 앱 **권한**에서 로컬 네트워크 권한을 켜세요.
2. 다른 기기에 연결할 때는 두 기기를 같은 신뢰할 수 있는 Wi-Fi에 연결하세요. 게스트 네트워크가 기기 간 통신을 막으면 다른 네트워크를 사용하세요.
3. 휴대폰에 이미 페어링 기록이 있다면 [페어링했지만 연결되지 않을 때](#adb-paired-no-connection)를 확인하세요.

- [Android 무선 디버깅 가이드](https://developer.android.com/tools/adb#wireless)
- [Android 로컬 네트워크 권한](https://developer.android.com/privacy-and-security/local-network-permission)
- [공유기 클라이언트 격리 안내](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### 페어링 코드는 보이지만 알림이 없음

1. 먼저 휴대폰 잠금을 해제하고 알림창을 내려 adb toolbox의 페어링 알림을 찾으세요. **알림 쿨다운**이 켜져 있으면 알림창에만 나타날 수 있습니다.
2. Android 13 이상은 **설정 → 앱 → adb toolbox → 알림**을 허용한 뒤 다시 페어링하세요.
3. 방금 adb toolbox를 중지했다면 다시 여세요. 앱이 비공개 공간이나 직장 프로필에 있다면 먼저 공간 잠금을 해제하거나 직장 프로필을 다시 켠 뒤 앱을 여세요. 화면 공유 중 알림 내용이 숨겨진다면 공유를 종료하고 다시 페어링하세요.

- [Android 13 알림 권한](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Android 15 화면 공유](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### 페어링 코드가 유효하지 않거나 입력하자마자 실패함

1. **무선 디버깅**으로 돌아가 페어링 창을 다시 여세요.
2. 창을 열어 두세요. 알림으로 내 휴대폰에 연결할 때는 새 6자리 코드를 알림에 입력하세요. 알림이 없으면 [페어링 코드는 보이지만 알림이 없음](#pairing-notification-missing)을 확인하세요. 다른 기기라면 adb toolbox 양식의 코드와 페어링 포트를 새 값으로 바꾸세요.
3. 설정을 닫거나 다른 화면으로 전환한 뒤 페어링 창이 사라졌다면 다시 열고 [내 휴대폰 페어링 절차](local-connection.md#section-2) 또는 [다른 기기 페어링 절차](remote-connection.md#section-2)를 따르세요.

- [Android 무선 페어링 절차](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## 끊긴 연결 복구하기


<a id="adb-background-disconnect"></a>

### 화면을 잠그거나 앱을 백그라운드로 보내면 연결이 끊김

1. 휴대폰 잠금을 해제하고 Wi-Fi에 연결되어 있으며 **무선 디버깅**이 켜져 있는지 확인한 뒤 다시 연결하세요.
2. adb toolbox를 벗어나자마자 끊기면 배터리 설정에서 앱의 백그라운드 실행을 허용하세요.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### Wi-Fi를 바꾸거나 휴대폰을 재시작함

1. Android 기본 무선 디버깅을 사용하는 기기라면 먼저 잠금을 해제하고 Wi-Fi에 연결하세요. **무선 디버깅** 화면을 열고 현재 표시된 IP 주소와 연결 포트로 다시 연결하세요.
2. 고정 포트 5555로 다른 기기에 연결할 때는 Wi-Fi 변경 후 새 IP 주소를 확인하세요. 재시작 후에는 대개 포트를 다시 열어야 합니다. 알림으로 설정했다면 [내 휴대폰 재연결](local-connection.md#tcpip-reconnect), 컴퓨터로 설정했다면 [컴퓨터 설정 절차](open-wireless-debugging.md#after-restart)를 따르세요.

- [Android 무선 디버깅 문제 해결](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### 페어링했지만 연결되지 않음

1. 페어링 기록이 남아 있다면 **무선 디버깅**의 현재 IP 주소와 연결 포트를 쓰세요. 내 휴대폰에 연결하려면 [내 휴대폰 재연결 절차](local-connection.md#connection-check)를, 다른 기기에 연결하려면 [다른 기기 재연결 절차](remote-connection.md#already-paired)를 따르세요.
2. VPN을 켰을 때만 실패한다면 VPN이 로컬 네트워크 접근을 허용하는지 확인하세요.
3. 연결이 허용되지 않거나 기존 페어링 기록을 찾을 수 없다면 다시 페어링하세요. adb toolbox 데이터를 지웠다면 연결할 휴대폰에서 기존 페어링을 삭제한 뒤 다시 페어링하세요.

- [Android 무선 디버깅 문제 해결](https://developer.android.com/tools/adb#wireless)

<a id="clover-sandbox-app-market-signature"></a>

<a id="oppo-find-x8-ultra-pm-grant-denied"></a>

<a id="milesight-ds7610-32-bit-apps"></a>

<a id="pico-media-volume-command"></a>

<a id="intune-usb-debugging-compliance"></a>

<a id="wear-os-watch-face-format"></a>

<a id="apk-missing-required-library"></a>

<a id="apk-missing-component-exported"></a>

<a id="apk-platform-shared-uid-allowlist"></a>

<a id="apk-signature-scheme-v2"></a>

<a id="apk-duplicate-permission"></a>

<a id="apk-conflicting-provider"></a>

<a id="apk-test-only"></a>

<a id="android-16kb-app-compatibility"></a>

<a id="android-logcat-old-messages"></a>

<a id="grapheneos-dmesg-permission"></a>

<a id="android-screenrecord-external-display"></a>

<a id="android-input-external-display"></a>

<a id="android-screenrecord-audio-duration"></a>

<a id="wear-os-screenrecord"></a>

<a id="pm-grant-permission-type"></a>

<a id="adb-permissions"></a>

## ADB 권한 제한


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### 디버깅 스위치가 비활성화되어 있거나 켜지지 않음

1. 게스트나 다른 사용자 프로필이라면 소유자 프로필로 돌아가 **개발자 옵션**을 여세요.
2. 부모, 학교 또는 회사가 관리하는 기기는 부모나 관리자에게 디버깅 허용 여부를 문의하세요.

- [Android 기기 관리 제한](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Android 기기의 Family Link 설정](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### 연결했지만 작업에 필요한 권한이 부족함

1. 서류가방 아이콘이 있는 앱에서만 작업할 수 없다면 관리자에게 직장 프로필의 디버깅 허용 여부를 문의하세요.
2. 시스템 앱을 사용 중지하거나 삭제할 수 없다면 휴대폰의 **설정 → 앱**에서 **사용 중지** 또는 **제거**를 확인하세요. 파일이나 스크린샷 문제는 [파일이 안 열리거나 화면이 검게 캡처됨](#adb-files-and-screenshots)을 참고하세요.
3. 숫자는 입력되지만 중국어나 이모지가 안 되면 adb toolbox에서 **텍스트 입력 모드(기본값**)로 돌아가 다시 입력하세요.

- [Android 직장 프로필 디버깅 제한](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### 일부 파일을 읽을 수 없거나 스크린샷이 검게 나옴

1. 재시작 직후라면 잠금을 한 번 해제한 뒤 공유 저장소를 읽으세요. 다른 사용자나 직장 프로필 파일은 해당 프로필로 전환한 뒤 허용되는 경우 원래 앱에서 공유하거나 내보내세요. 프로필을 바꿔도 ADB에 파일 접근 권한이 자동으로 생기지는 않습니다.
2. Android 11 이상에서는 adb toolbox의 **로컬 파일**에서 다른 앱의 `Android/data` 폴더를 열 수 없습니다. 이 파일이 필요하다면 원래 앱에서 내보내세요.
3. 스크린샷이 검게 나오면 휴대폰 홈 화면으로 돌아가 다시 촬영하세요. 홈 화면이 정상적으로 촬영된다면 앞서 사용한 앱으로 돌아가 필요한 내용을 공유하거나 내보낼 수 있는지 확인하세요.

- [Android 보안 창 스크린샷 제한](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Android 사용자 프로필 간 저장소 제한](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### APK가 설치되거나 업데이트되지 않음

1. adb toolbox에 표시된 오류 코드를 아래 목록에서 찾으세요. 휴대폰에 설치 확인 창이 나타나면 먼저 앱 이름과 APK 출처를 확인하세요.

<a id="apk-signature-mismatch"></a>

#### 서명이 일치하지 않음

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

새 설치 파일과 설치된 앱의 서명이 다릅니다. 원래 앱 스토어에서 업데이트하거나 배포자에게 서명이 같은 설치 파일을 요청하세요. 먼저 삭제해야 한다면 앱 데이터를 백업하세요.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### Android 버전이 맞지 않음

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK는 설치 파일이 더 최신 Android를 요구한다는 뜻입니다. 휴대폰의 현재 시스템을 지원하는 버전으로 바꾸세요. DEPRECATED_SDK_VERSION은 시스템이 구형 Android용으로 개발된 앱을 차단했다는 뜻입니다. 앱 배포자에게서 최신 버전을 다운로드하세요.

<a id="apk-missing-split"></a>

#### 설치 파일이 불완전함

- `INSTALL_FAILED_MISSING_SPLIT`

이 앱은 여러 설치 파일로 구성되어 있으며 일부 파일이 빠져 있습니다. 원래 앱 스토어에서 설치하거나 앱 배포자에게 전체 설치 파일을 요청하세요.

<a id="apk-version-downgrade"></a>

#### 이전 버전의 APK로 덮어쓸 수 없음

- `INSTALL_FAILED_VERSION_DOWNGRADE`

APK가 휴대폰에 설치된 버전보다 오래되었습니다. 같거나 더 최신 버전을 받으세요.

<a id="apk-verification-failed"></a>

#### 설치 검증 실패

- `INSTALL_FAILED_VERIFICATION_FAILURE`

설치 파일이 시스템 검증을 통과하지 못했습니다. 먼저 휴대폰의 안내를 확인한 뒤 원래 앱 스토어나 앱 배포자에게서 설치 파일을 받으세요.

<a id="apk-install-confirmation-cancelled"></a>

#### 설치 확인을 취소함

- `INSTALL_FAILED_ABORTED: User rejected permissions`

휴대폰이 설치 요청을 거부했습니다. 잠금을 해제하고 다시 시도하세요. 확인 메시지가 나오면 앱 이름을 확인한 뒤 승인하세요.

- [Android 앱 업데이트 규칙](https://developer.android.com/google/play/app-updates)
- [앱의 최소 Android 버전](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Android 14부터 적용되는 구형 앱 설치 제한](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Android App Bundle 분할 APK 요구사항](https://developer.android.com/guide/app-bundle#other_considerations)
- [Google Play Protect](https://support.google.com/googleplay/answer/2812853)

<a id="advantech-dlt-v73a-adb-at-boot"></a>

<a id="amazon-signage-stick-cms-debugging"></a>

<a id="cipherlab-communication-cradle-adb"></a>

<a id="clover-flex-3-usb-c-orientation"></a>

<a id="datalogic-memor-windows-driver"></a>

<a id="denso-wave-bhtsetting-usb-debugging"></a>

<a id="elo-backpack-5-dedicated-adb-port"></a>

<a id="elo-android-7-usb-device-mode"></a>

<a id="epson-moverio-controller-usb-in-use"></a>

<a id="firefly-px30-connect-to-pc"></a>

<a id="frameo-beta-program-adb-access"></a>

<a id="friendlyelec-nanopi-usb-debugging-reboot"></a>

<a id="honor-600-super-usb-adb-interface"></a>

<a id="honeywell-ct40-display-dock"></a>

<a id="htc-vive-focus-3-usb-compatibility"></a>

<a id="huawei-matebook-e-go-usb-adb-stalls"></a>

<a id="ingenico-axium-dev-mode-no-developer-options"></a>

<a id="khadas-vim4-recovery-ota"></a>

<a id="lenovo-thinkreality-vrx-developer-mode"></a>

<a id="meta-quest-developer-mode"></a>

<a id="meta-quest-vr-app-usb-detection"></a>

<a id="newland-nquire-350-otg-adb"></a>

<a id="nook-glowlight-4-plus-debug-password"></a>

<a id="orange-pi-3b-otg-device-mode"></a>

<a id="panasonic-toughbook-usb-type-c-adb"></a>

<a id="pico-legacy-headset-2d-debugging"></a>

<a id="poynt-v2-dock-usb-debugging"></a>

<a id="radxa-rock-4d-usb-otg"></a>

<a id="rokid-glasses-magnetic-debug-cable"></a>

<a id="sonim-scout-usb-debugging"></a>

<a id="sunmi-payment-usb-debugging"></a>

<a id="supernote-chauvet-sideloading"></a>

<a id="vuzix-connected-devices-allow-adb"></a>

<a id="xreal-beam-pro-glasses-usb-port"></a>

<a id="zebra-ehs-usb-debugging"></a>

<a id="zebra-ws50-ehs-privileged-settings"></a>

<a id="zebra-mx-usb-file-transfer-no-adb"></a>

<a id="zebra-et40-et45-usb-dock"></a>

<a id="zebra-tc22-tc27-charge-only-cradle"></a>

<a id="hexnode-kiosk-usb-authorization"></a>

<a id="grapheneos-android17-sideload-update"></a>

<a id="usb-debugging"></a>

## USB 디버깅이 중단됨


<a id="usb-authorization-missing"></a>

### USB 디버깅 허용 메시지가 안 나옴

1. 잠금을 해제하고 **개발자 옵션**의 **USB 디버깅**이 켜져 있는지 확인하세요. 이미 허용한 컴퓨터는 메시지가 다시 나오지 않을 수 있습니다. 컴퓨터의 Open Wireless Debugging 목록에 **Ready(준비됨)** 상태가 표시되면 바로 계속 진행할 수 있습니다.
2. USB 메모리나 키보드 등 주변기기를 휴대폰에서 분리하세요. 회사나 학교 관리 기기에서 스위치가 비활성화되어 있다면 관리자에게 USB 데이터 전송 허용 여부를 문의하세요.


<a id="usb-locked-charge-only"></a>

### 잠긴 상태에서는 충전만 됨

1. 휴대폰 잠금을 해제하고 컴퓨터에서 기기가 보이는지 확인하세요.


<a id="usb-mode-disconnect"></a>

### USB 모드를 바꾼 뒤 연결이 끊김

1. 휴대폰 잠금을 해제하고 끊기기 전의 USB 모드로 되돌리세요.
2. 허용 메시지가 나오면 본인의 컴퓨터인지 확인하고 **허용**을 누르세요. 메시지가 없으면 [USB 디버깅 허용 메시지가 안 나옴](#usb-authorization-missing)을 참고하세요.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

[TV 연결 가이드의 문제 해결 단계](android-tv.md#aurzen-boom-air-debugging-toggle-stale)를 확인하세요.

<a id="samsung-older-adb-detection"></a>

[컴퓨터 설정 가이드의 문제 해결 단계](open-wireless-debugging.md#samsung-older-adb-detection)를 확인하세요.

<a id="tcl-google-tv-debug-port-unavailable"></a>

[TV 연결 가이드의 문제 해결 단계](android-tv.md#tcl-google-tv-debug-port-unavailable)를 확인하세요.

<a id="chromebook-144-develop-android-apps-missing"></a>

[컴퓨터 설정 가이드의 문제 해결 단계](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing)를 확인하세요.

<a id="managed-chromebook-adb"></a>

[컴퓨터 설정 가이드의 문제 해결 단계](open-wireless-debugging.md#managed-chromebook-adb)를 확인하세요.

<a id="waydroid-default-bridge-adb"></a>

[컴퓨터 설정 가이드의 문제 해결 단계](open-wireless-debugging.md#waydroid-default-bridge-adb)를 확인하세요.

<a id="chromebook-usb-debugging-port"></a>

[컴퓨터 설정 가이드의 문제 해결 단계](open-wireless-debugging.md#chromebook-usb-debugging-port)를 확인하세요.
