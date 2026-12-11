<a id="tutorial-device-debugging-restrictions"></a>

<a id="start-adb"></a>

<a id="verify-adb"></a>

# Restricciones de depuración según el dispositivo

Busca los pasos para resolver un problema de depuración por el modelo Android o el mensaje que aparece. Incluye qué hacer si no encuentras la depuración USB o inalámbrica, si el dispositivo está emparejado pero no conecta, si se desconecta o si faltan permisos.

[README](../../../README.md) · [Centro de ayuda](README.md) · [Preguntas frecuentes](FAQ.md) · [Guías](tutorials.md) · [Languages](../README.md)

## Índice de la guía

- [Buscar por modelo](#device-brands)
  - [Elegir marca](#choose-debugging-brand)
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
  - [Elegir sistema operativo](#choose-debugging-system)
    - [CalyxOS](#debugging-system-calyxos)
    - [GrapheneOS](#debugging-system-grapheneos)
- [Fallo del emparejamiento inalámbrico](#wireless-pairing)
  - [No aparece Depuración inalámbrica](#wireless-setting-missing)
  - [adb toolbox no termina de buscar el servicio de emparejamiento](#pairing-service-search)
  - [Aparece el código de emparejamiento, pero no la notificación](#pairing-notification-missing)
  - [El código de emparejamiento caduca o falla de inmediato](#pairing-code-fails)
- [Restablecer una conexión interrumpida](#reconnect-adb)
  - [El dispositivo se desconecta al bloquear la pantalla o dejar la aplicación en segundo plano](#adb-background-disconnect)
  - [Has cambiado de red Wi-Fi o reiniciado el móvil](#adb-reconnect-after-network)
  - [El dispositivo está emparejado, pero no conecta](#adb-paired-no-connection)
- [Problemas de permisos ADB](#adb-permissions)
  - [El interruptor de depuración está atenuado o no se puede activar](#debugging-switch-blocked)
  - [El dispositivo está conectado, pero faltan permisos para la operación](#adb-operation-denied)
  - [No se pueden leer algunos archivos o las capturas salen negras](#adb-files-and-screenshots)
  - [No se puede instalar o actualizar un APK](#adb-apk-installation)
    - [Las firmas no coinciden](#apk-signature-mismatch)
    - [Versión de Android incompatible](#apk-android-version)
    - [Faltan archivos de instalación](#apk-missing-split)
    - [Un APK antiguo no puede sustituir la versión instalada](#apk-version-downgrade)
    - [Ha fallado la verificación de la instalación](#apk-verification-failed)
    - [Se ha cancelado la confirmación de instalación](#apk-install-confirmation-cancelled)
- [La depuración USB deja de funcionar](#usb-debugging)
  - [No aparece «¿Permitir depuración USB?»](#usb-authorization-missing)
  - [El móvil solo carga cuando está bloqueado](#usb-locked-charge-only)
  - [La conexión se corta después de cambiar el modo USB](#usb-mode-disconnect)

Si no encuentras la depuración USB o inalámbrica, consulta los [ajustes del fabricante](#device-brands) del móvil o la tableta. Si no puedes conectar, revisa los [pasos de emparejamiento inalámbrico](#wireless-pairing). Después de conectar, consulta qué hacer ante [desconexiones frecuentes](#reconnect-adb) o [errores de permisos insuficientes](#adb-permissions).

<a id="device-brands"></a>

## Buscar por modelo


<a id="choose-debugging-brand"></a>

### Elegir marca

<a id="debugging-brand-amazon"></a>

#### Amazon

<a id="amazon-fire-tablet-usb-file-transfer"></a>

##### El ordenador no detecta una tableta Fire aunque la depuración USB esté activada

Fire OS 7 con el USB en **Cámara (PTP)** u otro modo.

1. Despliega el panel de notificaciones, toca la notificación USB y elige **Transferencia de archivos**. Si no aparece la notificación, cambia el modo en **Configuración → Opciones del dispositivo → Opciones para desarrolladores → Conexión USB al ordenador**.
2. Cuando aparezca **¿Permitir depuración USB?**, comprueba que corresponda a tu ordenador antes de permitirla.

- [Guía de conexión ADB de tabletas Fire de Amazon](https://developer.amazon.com/docs/fire-tablets/connecting-adb-to-device)

<a id="debugging-brand-asus"></a>

#### ASUS

<a id="asus-rog-dual-usb"></a>

##### El ordenador no detecta el móvil con un accesorio conectado al puerto lateral

Al usar ambos puertos USB-C, el lateral suele tener prioridad y las funciones del inferior pueden quedar limitadas.

1. Desconecta el accesorio del puerto USB-C lateral y deja solo el cable de datos del ordenador conectado al puerto inferior.
2. Comprueba si el móvil aparece ahora en la lista de dispositivos del ordenador.

- ROG Phone 7
- ROG Phone 7 Pro
- ROG Phone 7 Ultimate

- [Guía de ASUS sobre los dos puertos USB-C](https://www.asus.com/global/support/faq/1050184/)

<a id="debugging-brand-bigme"></a>

#### Bigme

<a id="bigme-hibreak-pro-developer-options"></a>

##### Tocar el número de compilación no activa las opciones para desarrolladores

Android 14, versión del sistema 2.4.8.

1. En la tienda de aplicaciones Bigme, abre **Sistema → Ajustes** (System → Settings) y actualiza la aplicación de ajustes.
2. Después de actualizar, vuelve a **Información del teléfono**, toca otra vez el número de compilación y comprueba si aparecen las **Opciones para desarrolladores**.

- Bigme HiBreak Pro

- [Especificaciones del sistema de HiBreak Pro](https://store.bigme.vip/pages/hibreak-pro-landing-page)

<a id="bigme-hibreak-pro-background-refresh"></a>

##### La búsqueda de emparejamiento se detiene al salir de adb toolbox

Android 14, firmware 3.0.6, con **Actualización de aplicaciones en segundo plano** (Background App Refresh) en Ajustes.

1. Abre **Ajustes → Actualización de aplicaciones en segundo plano** (Settings → Background App Refresh) y permite que adb toolbox funcione en segundo plano. Vuelve a abrir adb toolbox y empareja de nuevo.

- Bigme HiBreak Pro Color

- [Especificaciones del sistema de HiBreak Pro Color](https://store.bigme.vip/products/bigme-hibreak-pro-color-6-e-ink-eye-friendly-smartphone-with-4g-5g-connection)

<a id="debugging-brand-boox"></a>

#### BOOX

<a id="boox-note-air3c-sleep-wifi"></a>

##### Wi-Fi se desconecta cuando el lector entra en reposo

Android 12.

1. En **Ajustes → Energía**, aumenta el tiempo antes de desconectar Wi-Fi durante el reposo. También puedes mantener la pantalla encendida mientras depuras.
2. Activa la pantalla del lector y comprueba que esté conectado a Wi-Fi y que **Depuración inalámbrica** esté activada. Después, conecta desde adb toolbox.

- Note Air3 C

- [Ajustes de energía y reposo de BOOX](https://help.boox.com/653d4/bf180/f6bee)
- [Especificaciones oficiales de BOOX](https://shop.boox.com/products/noteair3)

<a id="debugging-brand-fairphone"></a>

#### Fairphone

<a id="fairphone-5-background-app-restart"></a>

##### adb toolbox se reinicia al volver desde Ajustes

Android 15 con una compilación anterior a FP5.VT2P.C.089.

1. Abre **Ajustes → Sistema → Actualización del sistema** e instala FP5.VT2P.C.089 o posterior.
2. Después de reiniciar el móvil, vuelve a emparejar desde adb toolbox.

- Fairphone 5

- [Notas de versión de Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-5-6ghz-wifi"></a>

##### No se puede conectar a la red Wi-Fi de 6 GHz usada para la depuración inalámbrica

Fairphone 5 con Android 15 original y una compilación anterior a FP5.VT31.C.114. Esa compilación corrige el problema.

1. Conecta ambos dispositivos a la misma red de confianza de 2.4 GHz o 5 GHz y vuelve a emparejar.
2. Para usar 6 GHz, abre **Ajustes → Sistema → Actualización del sistema** e instala FP5.VT31.C.114 o posterior.

- [Corrección de Wi-Fi de 6 GHz de Fairphone 5](https://support.fairphone.com/hc/en-us/articles/18682800465169-Fairphone-5-release-notes)

<a id="fairphone-eos-restrict-usb-debugging"></a>

##### La depuración USB está activada, pero el móvil solo carga

En /e/OS 4.2, **Restringir USB** (Restrict USB), dentro de **Trust**, está configurado para rechazar siempre las conexiones USB.

1. Abre **Ajustes → Seguridad y privacidad → Más ajustes de seguridad y privacidad → Trust** y comprueba **Restringir USB** (Restrict USB).
2. En tu propio móvil, puedes permitir temporalmente USB solo mientras esté desbloqueado. Desbloquéalo y comprueba si el ordenador lo detecta. Restaura el ajuste original al terminar.

- Fairphone 5

- [Compatibilidad de Fairphone 5 con /e/OS](https://doc.e.foundation/devices/FP5/)

<a id="fairphone-6-usb-no-data-transfer"></a>

##### No aparece la solicitud de depuración USB al seleccionar Transferencia de archivos

Android 15.

1. Abre **Opciones para desarrolladores → Configuración USB predeterminada** y elige **Sin transferencia de datos**.
2. Mantén el móvil desbloqueado. Si aparece **¿Permitir depuración USB?**, comprueba que sea de tu ordenador antes de permitirla.

- Fairphone 6 (The Fairphone Gen. 6)

- [Versiones de Android compatibles con Fairphone 6](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates)

<a id="debugging-brand-fcnt"></a>

#### FCNT

##### La notificación de emparejamiento desaparece al liberar memoria

Versión de au con Android 16.

1. Vuelve a abrir adb toolbox e inicia el emparejamiento.
2. No uses **メモリクリーナー** (limpiador de memoria) hasta haber introducido el código de emparejamiento.

- arrows We2

- [Manual de usuario de arrows We2](https://www.au.com/content/dam/au-com/support/service/mobile/guide/manual/arrows_we2/pdf/arrows_we2_torisetsu_shousai_android_16_cb1c87831b462646.pdf)

<a id="debugging-brand-google"></a>

#### Google

<a id="pixel-fastboot-mode"></a>

##### El móvil está en modo Fastboot y ADB no lo detecta

1. Selecciona **Start** con los botones de volumen y pulsa el botón de encendido.
2. Cuando se inicie Android, desbloquea el móvil, comprueba los ajustes de depuración y vuelve a conectar.

- [Guía del modo Fastboot de Android](https://source.android.com/docs/core/architecture/bootloader/fastbootd)

##### No aparece la notificación con Ahorro de batería extremo activado

Pixel 3 o posterior compatible con Ahorro de batería extremo.

1. Abre **Ajustes → Batería → Ahorro de batería → Ahorro de batería extremo**.
2. Añade adb toolbox a las aplicaciones que pueden seguir funcionando e inicia el emparejamiento.

- [Ajustes de Ahorro de batería extremo de Pixel](https://support.google.com/pixelphone/answer/6187458)

<a id="pixel-pairing-keyboard"></a>

##### El teclado desaparece enseguida al tocar la notificación de emparejamiento

El móvil tiene Android 14 y Edge Gestures instalado.

1. Pausa Edge Gestures. Despliega la notificación de emparejamiento de adb toolbox e introduce los seis dígitos en su campo de texto.

- Google Pixel 8


<a id="pixel-wifi-7-mlo-pairing"></a>

##### El código de emparejamiento falla con Wi-Fi 7

Android 15 con Wi-Fi 7 usando a la vez las bandas de 5 GHz y 6 GHz.

1. Conecta el móvil a la red de confianza de 2.4 GHz del router. Si emparejas desde otro dispositivo, conéctalo a esa misma red.
2. Abre de nuevo la pantalla de emparejamiento del móvil y usa el código nuevo de seis dígitos.

- Google Pixel 9 Pro Fold


<a id="pixel-android-17-qpr1-beta-adb"></a>

##### El móvil está emparejado, pero no conecta

Android 17 QPR1 Beta 1 (CP31.260403.005.A1).

1. Consulta el número de compilación en **Ajustes → Información del teléfono**.
2. Si coincide, instala las actualizaciones del sistema disponibles y vuelve a emparejar.

- [Notas de versión de Android 17 QPR1 Beta 4](https://developer.android.com/about/versions/17/qpr1/release-notes#top-issues-fixed-in-beta-4-june-2026)

<a id="pixel-10a-wifi-tile-paused"></a>

##### La depuración se desconecta al tocar el ajuste rápido de Wi-Fi

En Android 17 (CP3A.261005.005), el móvil puede desconectarse de la red anterior aunque Wi-Fi siga activada.

1. Mantén pulsado el ajuste rápido de Wi-Fi para abrir la lista de redes.
2. Vuelve a la red Wi-Fi de confianza que usabas para depurar. Cuando aparezca **Conectado**, consulta de nuevo la dirección en **Depuración inalámbrica**.

- Google Pixel 10a

- [Ajustes de conexión Wi-Fi de Pixel](https://support.google.com/pixelphone/answer/2819519)

<a id="google-pixel-repair-mode"></a>

##### Las aplicaciones o los archivos originales no aparecen en el modo de reparación

Pixel que admite el modo de reparación y tiene instalada la actualización de Android 14 de diciembre de 2023 o una posterior.

1. Después de la reparación, el propietario puede salir desde **Ajustes → Sistema → Modo de reparación** y verificar su identidad cuando se solicite.
2. Después de reiniciar, abre adb toolbox y comprueba que aparezcan las aplicaciones o archivos originales.

- [Guía del modo de reparación de Pixel](https://support.google.com/pixelphone/answer/16444475)

<a id="pixel-32-bit-apk"></a>

##### No se puede instalar un APK de 32 bits

Estos dos modelos Pixel solo admiten aplicaciones de 64 bits desde su lanzamiento con Android 13. Un APK de 32 bits puede fallar con INSTALL_FAILED_NO_MATCHING_ABIS.

1. Pide una versión de 64 bits a quien publica la aplicación e instálala.

- Google Pixel 7
- Google Pixel 7 Pro

- [Compatibilidad de aplicaciones Android de 64 bits](https://developer.android.com/google/play/requirements/64-bit)

<a id="pixel-usb-liquid"></a>

##### Aparece un aviso de líquido o de un objeto extraño en el puerto USB y el ordenador no detecta el móvil

1. Desconecta el cable USB. Si el puerto está mojado, apaga el móvil y deja que se seque a temperatura ambiente.
2. Vuelve a conectar al ordenador cuando Android indique que se puede usar el puerto USB con seguridad.

- [Qué hacer si aparece un aviso del puerto USB de Pixel](https://support.google.com/pixelphone/answer/9280079)

<a id="google-usb-lock"></a>

##### Se rechazan las conexiones USB nuevas mientras el móvil está bloqueado

Android 16 o posterior con **Protección USB** activada en Protección avanzada.

1. Desbloquea el móvil y vuelve a conectarlo a tu ordenador.

- [Modelos Pixel y fechas de lanzamiento](https://support.google.com/pixelphone/answer/15738422)
- [Versiones de Android con protección USB](https://blog.google/security/whats-new-in-android-security-privacy-2026/)
- [Protección USB](https://support.google.com/android/answer/16778864)

<a id="debugging-brand-hisense"></a>

#### Hisense

<a id="hisense-a9-kernel-version"></a>

##### No hay un número de compilación que se pueda tocar en Información del teléfono

Android 11 original de Hisense.

1. Abre **Ajustes → Información del teléfono** y toca **Versión del kernel** varias veces hasta que aparezca el aviso de que el modo de desarrollador está activado.
2. Vuelve a Ajustes y abre **Opciones para desarrolladores** para buscar los interruptores de depuración.

- Hisense A9 (HLTE556N)


<a id="debugging-brand-honor"></a>

#### HONOR

<a id="honor-digital-balance-child-adb"></a>

##### No aparecen las opciones para desarrolladores en un dispositivo configurado para un menor

Magic UI 4–6 o MagicOS 7–11 con modo infantil activado en Balance digital de un móvil o tableta.

1. Abre **Balance digital** en Ajustes y comprueba si está activado el modo infantil.
2. Consulta con tu padre, madre o tutor si puedes activar la depuración. Si necesitas mantener esta protección, usa otro dispositivo en el que esté permitida la depuración.

- [Restricciones ADB del modo infantil de HONOR y sistemas a los que se aplican](https://www.honor.com/cn/support/content/zh-cn00410040/)
- [Restricciones de dispositivos de Balance digital de HONOR](https://www.honor.com/global/support/content/en-us00410040/)

<a id="honor-older-magic-ui-no-wireless-option"></a>

##### No aparece Depuración inalámbrica en Opciones para desarrolladores

HONOR 50 con Magic UI 5.0 o HONOR X30 con Magic UI 6.1 (Android 12).

1. Consulta la versión en **Ajustes → Información del teléfono**. En HONOR 50, busca MagicOS 7.0 o posterior en **Sistema y actualizaciones → Actualización de software**.
2. Si sigue sin aparecer después de actualizar, [activa la depuración inalámbrica desde un ordenador](open-wireless-debugging.md).

- HONOR 50 5G
- HONOR X30


<a id="honor-70-wireless-auth-retry"></a>

##### La primera conexión tras emparejar muestra «Unauthorized»

Android 14 cuando se usa una dirección detectada automáticamente.

1. Comprueba que el registro siga en **Dispositivos vinculados**. Vuelve a **Depuración inalámbrica** y anota la IP y el puerto de conexión actuales.
2. Introduce la dirección y el puerto manualmente en adb toolbox. Si la primera conexión no está autorizada, repite con los mismos datos.
3. Si aún no conecta, [activa la depuración inalámbrica desde un ordenador](open-wireless-debugging.md) y usa un puerto fijo.

- HONOR 70 (FNE-AN00)


<a id="honor-stay-connected-while-asleep"></a>

##### La conexión se corta al apagar la pantalla y también se desconecta Wi-Fi

Magic UI 4–6 o MagicOS 7–11 con **Mantener la conexión durante el reposo** en Ajustes.

1. Busca **Mantener la conexión durante el reposo** en Ajustes, actívalo y vuelve a conectar desde adb toolbox.

- [Ajustes de desconexión Wi-Fi de HONOR y sistemas a los que se aplican](https://www.honor.com/cn/support/content/zh-cn00409806/)
- [Acceso a la red durante el reposo en HONOR](https://www.honor.com/mea/support/content/en-us00409806/)

<a id="honor-app-launch-debugging"></a>

##### Android cierra la aplicación al apagar la pantalla o dejarla en segundo plano

MagicOS con **Inicio de aplicaciones** y gestión automática de adb toolbox.

1. Busca **Inicio de aplicaciones** en Ajustes, selecciona adb toolbox y desactiva **Gestionar automáticamente**.
2. Activa **Ejecutar en segundo plano**. Vuelve a abrir adb toolbox y bloquea la pantalla para probar otra vez.

- [Ajustes de aplicaciones en segundo plano de HONOR](https://www.honor.com/cn/support/content/zh-cn00406916/)

<a id="honor-magic8-pro-wireless-debugging-after-restart"></a>

##### La depuración inalámbrica está activada tras reiniciar, pero el móvil no conecta

MagicOS 11 (Android 17).

1. Desbloquea el móvil y vuelve a la red Wi-Fi de confianza que usabas para depurar.
2. Abre **Opciones para desarrolladores → Depuración inalámbrica**, desactívala y vuelve a activarla. Vuelve a conectar desde adb toolbox con la dirección y el puerto que aparecen ahora en esa página.

- HONOR Magic8 Pro (BKQ-N49)

- [Modelos y actualizaciones de HONOR Magic8 Pro](https://www.honor.com/de/support/phones/honor-magic8-pro/)

<a id="honor-maintenance-mode-app-data"></a>

##### Los datos originales no aparecen en el modo de mantenimiento

En versiones compatibles de Magic UI o MagicOS, el modo de mantenimiento oculta los datos personales del propietario durante la reparación.

1. Después de la reparación, el propietario debe abrir **Mi HONOR → Servicios → Más → Reparación del dispositivo → Modo de mantenimiento**.
2. Haz una copia de seguridad de los archivos creados durante la reparación que quieras conservar. Sal del modo de mantenimiento, introduce la contraseña de bloqueo y vuelve a conectar desde adb toolbox.

- [Modo de mantenimiento de HONOR: cómo salir y sistemas a los que se aplica](https://www.honor.com/cn/support/content/zh-cn00759892/)
- [Protección de datos personales del modo de mantenimiento de HONOR](https://www.honor.com/cn/privacy/)

<a id="honor-80-gt-usb-audio-source"></a>

##### El USB está conectado, pero no aparece la solicitud de depuración

MagicOS 7.0 con USB en **Solo carga**.

1. Comprueba que **Depuración USB** esté activada. Si aparece **Fuente de audio** en **Opciones para desarrolladores → Seleccionar configuración USB**, prueba a seleccionarla temporalmente.
2. Cuando aparezca la solicitud, comprueba que sea de tu ordenador y toca **Permitir**. Revisa la lista de dispositivos. Al terminar de depurar, puedes restaurar el modo USB original.

- HONOR 80 GT (AGT-AN00)


<a id="honor-magic7-usb-debugging-turns-off"></a>

##### La depuración USB se desactiva al salir de las opciones para desarrolladores o dejar el móvil inactivo

1. En **Opciones para desarrolladores**, activa **Permitir depuración ADB en modo de solo carga**.
2. Vuelve a activar **Depuración USB** y comprueba si el ordenador detecta el móvil.

- HONOR Magic7


<a id="debugging-brand-huawei"></a>

#### Huawei

<a id="huawei-missing-wireless-debugging"></a>

##### No aparece Depuración inalámbrica en Opciones para desarrolladores

Algunas versiones de EMUI 10–13, EMUI 15.0 y HarmonyOS 2–4, además de EMUI 14.2 en Mate X3.

1. Abre **Ajustes → Información del teléfono** y anota el número de compilación completo. Compáralo con las guías de Huawei que aparecen abajo.
2. Si esa versión no tiene el interruptor de emparejamiento inalámbrico, Huawei recomienda depuración USB con un cable de datos y un ordenador.

- [Versiones de Huawei sin el interruptor de depuración inalámbrica](https://consumer.huawei.com/cn/support/content/zh-cn15997564/)
- [Información de Huawei Mate X3 con EMUI 14.2](https://consumer.huawei.com/uk/support/content/en-gb15973394/)

<a id="huawei-minor-mode"></a>

##### Las opciones para desarrolladores o la depuración USB no están disponibles en el modo infantil

El modo infantil está activado en Balance digital del móvil o tableta Huawei.

1. Consulta con tu padre, madre o tutor si puedes activar la depuración en este dispositivo.

- [Solución de problemas del interruptor de depuración USB de Huawei](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

##### HarmonyOS NEXT no muestra un código de emparejamiento inalámbrico de Android

adb toolbox no puede conectar por ADB con móviles que usan HarmonyOS NEXT. Esos dispositivos utilizan HDC para depurar.

1. Consulta la versión del sistema en **Ajustes → Información del teléfono**.
2. Si tocar **Opciones para desarrolladores** en Zhuoyitong no hace nada y no aparece un código de seis dígitos, usa un dispositivo Android compatible con ADB.

- [Modelos y versiones del sistema](https://consumer.huawei.com/cn/support/content/zh-cn16074833/)
- [Modelos y versiones de producto](https://consumer.huawei.com/cn/support/content/zh-cn16092083/)
- [Compatibilidad con ADB y HDC según el sistema operativo](https://developer.huawei.com/consumer/en/doc/tools-guides/prerequisites-0000001629966946/)
- [Guía de depuración HDC](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/hdc/)
- [Guía de compatibilidad de aplicaciones de HarmonyOS de Huawei](https://consumer.huawei.com/cn/support/content/zh-cn16061787/)

##### La búsqueda de emparejamiento se detiene al cambiar a Ajustes

EMUI 9.0 o posterior con **Inicio de aplicaciones** en el gestor del sistema.

1. Abre **Optimizador → Inicio de aplicaciones** y busca adb toolbox.
2. Gestiona la aplicación manualmente y permite su ejecución en segundo plano. Vuelve a adb toolbox y empareja.

- [Ajustes de aplicaciones en segundo plano de Huawei](https://consumer.huawei.com/en/support/content/en-us15850065/)

<a id="huawei-wifi-plus"></a>

##### El móvil cambia automáticamente a datos móviles cuando la señal Wi-Fi es débil y se corta la conexión de depuración

El móvil tiene **Wi-Fi+** en Ajustes.

1. Abre las opciones adicionales de **Ajustes → Wi-Fi** y busca **Wi-Fi+**.
2. Desactiva **Wi-Fi+** temporalmente y vuelve a la red Wi-Fi de confianza que usabas para depurar. Si es necesario, consulta [cómo volver a conectar tras cambiar de Wi-Fi o reiniciar](#adb-reconnect-after-network).

- [Guía de Wi-Fi+ de Huawei](https://consumer.huawei.com/en/support/content/en-us00801768/)

<a id="huawei-maintenance-mode-data-hidden"></a>

##### Las opciones para desarrolladores funcionan, pero no aparecen las aplicaciones y los archivos

El modo de mantenimiento está activo en un móvil o tableta Huawei. Algunos dispositivos con EMUI 12–15 tienen este ajuste.

1. Después de la reparación, el propietario debe abrir la notificación **Modo de mantenimiento** y elegir **Cerrar**. También puede desactivarlo en **Mi HUAWEI → Servicios → Servicios rápidos → Más → Modo de mantenimiento**.
2. Introduce la contraseña de bloqueo cuando lo solicite y vuelve a conectar después de salir. Si quieres conservar los archivos creados durante la reparación, haz una copia antes de salir.

- [Restricciones de aplicaciones y archivos del modo de mantenimiento de Huawei](https://consumer.huawei.com/cn/support/content/zh-cn15758715/)
- [Modo de mantenimiento de Huawei y versiones de EMUI compatibles](https://consumer.huawei.com/ca/support/content/en-us00781007/)

<a id="huawei-hisuite-hdb"></a>

##### HiSuite conecta, pero la herramienta ADB del ordenador no detecta el móvil

Se aplica si HiSuite conecta por HDB y el móvil también admite depuración USB.

1. El ajuste HDB de HiSuite es independiente de **Depuración USB**. En el móvil, activa **Depuración USB** en **Opciones para desarrolladores**.
2. Cuando aparezca **¿Permitir depuración USB?**, comprueba que la solicitud corresponda a tu ordenador de confianza y toca **Permitir**.

- [Guía de conexiones HDB y ADB de Huawei HiSuite](https://consumer.huawei.com/en/support/content/en-us00698619/)

<a id="huawei-charge-only"></a>

##### ADB no funciona en el modo de solo carga

El móvil usa una versión de EMUI o HarmonyOS 4.x compatible con ADB. Busca en **Opciones para desarrolladores** el ajuste que permite depuración ADB en modo de solo carga.

1. En **Opciones para desarrolladores**, permite la depuración ADB en modo de **Solo carga**.
2. Comprueba que **Depuración USB** esté activada.

- [Modelos y versiones del sistema](https://consumer.huawei.com/cn/support/content/zh-cn16049799/)
- [Depuración ADB en modo de solo carga](https://consumer.huawei.com/cn/support/content/zh-cn00407281/)

<a id="debugging-brand-infinix"></a>

#### Infinix

<a id="infinix-hot-60-pro-plus-install-confirmation"></a>

##### Al instalar un APK por ADB por primera vez, aparece «Instalar por USB»

XOS 16 (Android 16).

1. Lee la solicitud **Instalar por USB** en el móvil de destino. Comprueba que hayas iniciado tú la instalación.
2. Si confías en la fuente del APK, confirma en el móvil. Vuelve a adb toolbox para comprobar el resultado.

- Infinix HOT 60 Pro+ (X6886)

- [Disponibilidad de XOS 16 para Infinix HOT 60 Pro+](https://www.infinixmobility.com/xos/)

<a id="infinix-note-30-pro-adb-install"></a>

##### ADB está conectado, pero el móvil rechaza la instalación del APK

Modelo X678B con Android 14.

1. Comprueba si la aplicación está disponible en la tienda.
2. Si la aplicación solo se ofrece como APK, comprueba que el archivo proceda de quien la publica. Ábrelo con el gestor de archivos del móvil donde quieras instalarla. Si sigue bloqueado, lee el mensaje y consulta a quien publica la aplicación qué versión corresponde a tu dispositivo.

- Infinix NOTE 30 Pro (X678B)


<a id="debugging-brand-iqoo"></a>

#### iQOO

<a id="iqoo-background-power-control"></a>

##### La búsqueda del servicio de emparejamiento se detiene al cambiar a Ajustes

Si la búsqueda se detiene al cambiar a Ajustes, busca **Alto consumo de energía en segundo plano** o **Gestión del consumo en segundo plano** en los ajustes de batería. Algunos dispositivos con OriginOS 6 también tienen esta opción.

1. Abre **Ajustes → Batería → Alto consumo de energía en segundo plano** o **Gestión del consumo en segundo plano**. Busca adb toolbox, permite que funcione en segundo plano y vuelve a iniciar el emparejamiento.


<a id="iqoo-usb-simulated-touch"></a>

##### El USB está conectado, pero las pulsaciones simuladas no responden

Algunos móviles con OriginOS o Funtouch OS tienen una opción de simulación de pulsaciones por USB en **Opciones para desarrolladores**.

1. Activa **Simular pulsaciones por USB** en **Opciones para desarrolladores** y vuelve a probar.
2. Restaura el ajuste original al terminar.


<a id="debugging-brand-kyocera"></a>

#### Kyocera

<a id="kyocera-device-control-debugging"></a>

##### Las opciones para desarrolladores o la depuración USB no están disponibles en un móvil gestionado

Con Kyocera Device Control 6.0, el administrador puede desactivar las opciones para desarrolladores o la depuración USB. También puede afectar a DuraForce EX con Android 13–15.

1. Si no puedes abrir **Opciones para desarrolladores**, pide al administrador que revise **Desactivar funciones de depuración** (デバッグ機能の無効化) en Device Control.
2. Si el problema es que no puedes activar **Depuración USB**, pide al administrador que revise **Desactivar depuración USB** (USB デバッグの無効化) en las restricciones USB.

- [Dispositivos y sistemas compatibles con Kyocera Device Control](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/service/mdm/dcapp/)
- [Políticas de depuración de Kyocera Device Control 6.0](https://www.kyocera.co.jp/prdct/telecom/office/phone/app-service/DC_App_7.1.1_JP_UG_202610602.pdf#page=21)

<a id="debugging-brand-lenovo"></a>

#### Lenovo

<a id="lenovo-legion-tab-dual-usb"></a>

##### El ordenador no detecta la tableta cuando se usan ambos puertos USB-C

Si ambos puertos USB-C tienen cables o accesorios conectados, la tableta da prioridad al puerto lateral de 10 Gbps.

1. Desconecta el accesorio del otro puerto USB-C. Deja conectado solo el cable del ordenador.
2. Si el ordenador está conectado al puerto inferior, mueve el cable al lateral de 10 Gbps y revisa de nuevo la lista de dispositivos.

- Lenovo Legion Tab (TB320FC)

- [Diagrama y prioridad de puertos USB-C de Lenovo Legion Tab](https://psref.lenovo.com/syspool/Sys/PDF/Lenovo_Tablets/Legion_Tab/Legion_Tab_Spec.pdf#page=1)

<a id="debugging-brand-meizu"></a>

#### Meizu

<a id="meizu-adb-permissions"></a>

##### El móvil con Flyme está conectado, pero una operación muestra un error de permisos insuficientes

Busca **Protección de pagos de Flyme** en **Opciones para desarrolladores**.

1. Si la protección de pagos de Flyme bloquea la operación, anota su estado actual y desactívala temporalmente. Mientras esté desactivada, no ofrecerá protección de pagos.
2. Vuelve a conectar y repite la operación bloqueada. Restaura el ajuste original al terminar.


<a id="debugging-brand-moaan"></a>

#### Moaan

<a id="moaan-inkpalm-plus-usb-apps-management"></a>

##### El modo de desarrollador está activo, pero no aparece Depuración USB

Android 11, versión del sistema MAS_EPD305_L81B804_T44_V09.

1. En el lector, abre **Ajustes → Gestión de aplicaciones** y activa **Depuración USB** allí.
2. Comprueba si el ordenador detecta el dispositivo. Si sigue sin aparecer, consulta [qué hacer si se interrumpe la depuración USB](#usb-debugging).

- Moaan InkPalm Plus


<a id="debugging-brand-motorola"></a>

#### Motorola

<a id="motorola-edge-40-neo-wireless-port-missing"></a>

##### Tras usar la depuración USB y reiniciar, la depuración inalámbrica muestra la IP, pero no el puerto

Puede ocurrir en Android 15 si reinicias después de usar depuración USB.

1. En el móvil de destino, desactiva **Depuración inalámbrica** en **Opciones para desarrolladores** y vuelve a activarla.
2. Espera a que aparezcan ambos valores en **Dirección IP y puerto** y vuelve a conectar desde adb toolbox con el nuevo puerto.

- motorola edge 40 neo

- [Manual de Android 15 de motorola edge 40 neo](https://help.motorola.com/hc/7144/15/global/en-us/index.html)

<a id="motorola-moto-secure-pairing-notification"></a>

##### La aplicación de Carpeta segura no muestra la notificación de emparejamiento

Si adb toolbox está en **Carpeta segura** de Moto Secure en Android 13, 14 o 16, comprueba si la carpeta oculta notificaciones.

1. Puedes emparejar con una copia de adb toolbox instalada fuera de Carpeta segura.
2. Para emparejar dentro de la carpeta, desbloquéala y abre **Gestor de notificaciones** en su menú. En versiones recientes, abre primero **Más ajustes**. Permite las notificaciones antes de volver a emparejar.

- [Notificaciones de Moto Secure en Android 13](https://help.motorola.com/hc/3473/13/na/en-us/CG1542955260.html)
- [Notificaciones de Moto Secure en Android 14](https://help.motorola.com/hc/5514/14/na/en-us/CG1542955260.html)
- [Notificaciones de Moto Secure en Android 16](https://help.motorola.com/hc/3659/16/global/en-us/CG1542955260.html)

<a id="motorola-unplugged-pairing-notification"></a>

##### No aparece la notificación de emparejamiento con Moto Unplugged activado

En Android 14 y 16, Moto Unplugged oculta las notificaciones del panel.

1. Finaliza Moto Unplugged desde los ajustes rápidos o su widget de la pantalla de inicio.
2. Abre de nuevo adb toolbox e inicia el emparejamiento. Despliega el panel y comprueba que aparezca la notificación de emparejamiento.

- [Guía de Moto Unplugged para Android 14](https://help.motorola.com/hc/5514/14/pdf/help-motorola-razr-2024-14-na-en-gb.pdf#page=66)
- [Guía de Moto Unplugged para Android 16](https://help.motorola.com/hc/7178/16/global/es-us/CGT1811062324.html)

<a id="motorola-maximum-battery-saver"></a>

##### Al activar el ahorro de batería, el icono de adb toolbox se atenúa y desaparece la notificación de emparejamiento

Android 16 con **Ahorro máximo de batería** (Maximum battery saver) activado.

1. Abre los ajustes rápidos y mantén pulsado **Ahorro de batería**. Elige **Estándar** o desactiva temporalmente el ahorro.
2. Espera a que el icono de adb toolbox vuelva a la normalidad, abre la aplicación y empareja.

- [Ahorro máximo de batería de Motorola en Android 16](https://help.motorola.com/hc/3657/16/global/en-us/CGjcb703131450.html)

##### La conexión solo se corta al apagar la pantalla

Android 16.

1. Abre **Ajustes → Batería → Optimización de aplicaciones en espera** y elige adb toolbox.
2. Desactiva la optimización automática de adb toolbox. Cambia **Optimización de suspensión en espera** (Standby sleep optimization) a **No optimizar**, apaga la pantalla y vuelve a probar.

- moto g35 5G

- [Ajustes de optimización en espera de moto g35 5G](https://help.motorola.com/hc/3535/16/global/en-us/CG2007980805.html)

<a id="debugging-brand-oneplus"></a>

#### OnePlus

<a id="oneplus-screen-sharing"></a>

##### La notificación de emparejamiento no se abre al compartir pantalla

Modelo CPH2451 con OxygenOS 15.0.0.203.

1. Deja de compartir pantalla y vuelve a emparejar. Si sigue sin aparecer la notificación, consulta [qué hacer si aparece el código, pero no la notificación](#pairing-notification-missing).

- OnePlus 11 5G


<a id="oneplus-11-offline-on-screen-lock"></a>

##### La depuración se desconecta brevemente al bloquear o desbloquear la pantalla

Android 16 usando el puerto fijo 5555.

1. Espera a que el móvil vuelva a estar en línea y continúa la operación.
2. Si sigue sin conexión, vuelve a conectar desde adb toolbox.

- OnePlus 11 5G


<a id="oneplus-adb-permissions"></a>

##### Problemas de permisos ADB

Sigue estos pasos si tu OnePlus Nord CE5 (OxygenOS 16.0.0) está conectado pero una operación muestra un error de permisos insuficientes, o si no encuentras **Supervisión de permisos** en OnePlus 15 (ColorOS 16.0.8.301(CN01B60P01)).

1. Abre **Opciones para desarrolladores**, busca el interruptor indicado abajo y anota su estado original.
2. Si el interruptor se llama **Supervisión de permisos**, desactívalo. Si se llama **Desactivar supervisión de permisos** o **Desactivar optimización del sistema** (Disable system optimization), actívalo temporalmente.
3. Vuelve a conectar desde adb toolbox y repite la operación. Restaura el ajuste original al terminar.


<a id="oneplus-12-file-transfer-no-adb"></a>

##### La transferencia de archivos funciona, pero el ordenador no detecta el dispositivo para la depuración USB

El móvil usa OxygenOS 15 (CPH2573_15.0.0.840(EX01V80P01)) y el ordenador Windows 10.

1. Si aparece **Desactivar supervisión de permisos** en las opciones para desarrolladores, actívalo temporalmente. Reinicia el móvil y elige **Transferencia de archivos** como modo USB.
2. Revisa la lista de dispositivos. Cuando el móvil vuelva a estar autorizado, restaura **Desactivar supervisión de permisos** a su estado original y comprueba que la conexión siga funcionando.

- OnePlus 12


<a id="debugging-brand-oppo"></a>

#### OPPO

<a id="oppo-phone-manager"></a>

##### No aparecen las opciones para desarrolladores tras optimizar en el gestor del teléfono

1. Abre **Ajustes → Información del dispositivo → Versión** y toca **Número de compilación** siete veces.
2. Vuelve a **Opciones para desarrolladores** y comprueba si **Depuración inalámbrica** está activada.

- [Guía de opciones para desarrolladores de OPPO](https://support.oppo.com/en/answer/?aid=neu7554)

<a id="oppo-network-access"></a>

##### Solo adb toolbox falla al conectar con otro dispositivo, aunque el móvil esté conectado a Wi-Fi

ColorOS 7 o posterior con permisos de red por aplicación.

1. Abre **Ajustes → Red móvil** o **Tarjeta SIM y datos móviles** y entra en **Uso de datos → Permisos de red**.
2. Permite que adb toolbox use Wi-Fi. Si sigue sin encontrar el dispositivo, consulta [qué hacer si no termina la búsqueda del servicio de emparejamiento](#pairing-service-search).

- [Permisos de red de aplicaciones de OPPO](https://support.oppo.com/en/answer/?aid=neu4380)

<a id="oppo-tcpip-expired"></a>

##### TCP/IP puede dejar de funcionar al desconectarse o apagarse la pantalla

En algunos móviles OPPO, el puerto TCP/IP puede dejar de funcionar al desconectarse o apagarse la pantalla. Si no puedes volver a conectarte, activa TCP/IP de nuevo.

1. Conecta el móvil al ordenador con un cable USB y vuelve a activar TCP/IP siguiendo la guía [Activar la depuración inalámbrica desde un ordenador](open-wireless-debugging.md).
2. Vuelve a adb toolbox y conecta el dispositivo otra vez.


<a id="oppo-adb-permissions"></a>

##### Problemas de permisos ADB

Si una operación muestra un error de permisos insuficientes, busca **Supervisión de permisos** en **Opciones para desarrolladores**.

1. Anota el ajuste original. Desactiva **Supervisión de permisos**, o activa **Desactivar supervisión de permisos** si el interruptor tiene ese nombre.
2. Vuelve a conectar y repite la operación bloqueada. Restaura el ajuste original al terminar.


<a id="debugging-brand-poco"></a>

#### POCO

<a id="poco-phone-manager"></a>

##### Las opciones para desarrolladores desaparecen tras un análisis de Seguridad

1. Abre **Información del teléfono** y toca varias veces la versión del sistema o de MIUI.
2. Abre **Ajustes adicionales → Opciones para desarrolladores** y comprueba **Depuración USB**.
3. Espera a terminar la depuración antes de volver a analizar u optimizar el móvil.

- [Las opciones para desarrolladores desaparecen tras optimizar desde Seguridad](https://www.mi.com/global/support/faq/details/KA-168765/)

<a id="poco-notification-style"></a>

##### El emparejamiento falla nada más introducir el código

Comprueba si los ajustes de notificaciones de MIUI incluyen **Estilo de notificaciones**.

1. Abre **Gestión de notificaciones → Estilo de notificaciones** y elige el estilo nativo.
2. Abre de nuevo la pantalla de emparejamiento e introduce el nuevo código de seis dígitos en la notificación.
3. Cuando aparezca una entrada nueva en **Depuración inalámbrica → Dispositivos vinculados**, conecta desde adb toolbox.


<a id="poco-adb-permissions"></a>

##### El móvil está conectado, pero una operación muestra un error de permisos insuficientes

Busca **Depuración USB (ajustes de seguridad)** en **Opciones para desarrolladores**.

1. En las opciones para desarrolladores, activa **Depuración USB** y **Depuración USB (ajustes de seguridad)**.
2. Si el móvil pide verificar la cuenta o la SIM, sigue sus indicaciones.
3. Vuelve a conectar y repite la operación. Android puede seguir bloqueando el acceso a archivos privados de otras aplicaciones.


<a id="poco-miui-debugging-account"></a>

##### Al activar un interruptor de depuración, el móvil pide iniciar sesión o insertar una SIM

Algunos móviles con MIUI o HyperOS piden iniciar sesión en una cuenta Xiaomi o insertar una SIM al activar **Depuración USB (ajustes de seguridad)** o **Instalar por USB**.

1. Mantén el móvil conectado a Internet. Inicia sesión en tu cuenta Xiaomi siguiendo las indicaciones de la pantalla o comprueba que el móvil reconozca tu SIM.
2. Vuelve a **Opciones para desarrolladores** y activa el interruptor otra vez. Si sigue indicando que está restringido temporalmente, consulta al soporte de Xiaomi.

- [Restricciones de SIM para instalar por USB en Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

##### El móvil está conectado, pero las pulsaciones de teclas simuladas no responden

Android 12 con **Depuración USB (ajustes de seguridad)** en las opciones para desarrolladores.

1. En las opciones para desarrolladores, activa **Depuración USB** y **Depuración USB (ajustes de seguridad)**.
2. Completa la verificación de cuenta o SIM que solicite el móvil.
3. Reinicia el móvil, vuelve a conectar desde adb toolbox y prueba la tecla otra vez.

- POCO F3

- [Guía de configuración de depuración de dispositivos Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="debugging-brand-realme"></a>

#### realme

<a id="realme-adb-permissions"></a>

##### El móvil está conectado por depuración inalámbrica, pero una operación muestra un error de permisos insuficientes

Android 13 (realme UI 4.0) con **Desactivar supervisión de permisos** en las opciones para desarrolladores.

1. En **Opciones para desarrolladores**, baja a **Aplicaciones** y activa **Desactivar supervisión de permisos** al final de esa sección.
2. Vuelve a adb toolbox y repite la operación. Restaura el ajuste original al terminar.

- realme GT 2 Pro

- [Notas de Android 13 de realme GT 2 Pro](https://www.realme.com/in/realme-ui-4)

<a id="debugging-brand-redmagic"></a>

#### REDMAGIC

<a id="redmagic-9s-pro-usb-charging-only"></a>

##### Después de actualizar, el móvil solo carga por USB y no muestra la selección del modo USB

REDMAGICOS10.0.6MR1_EU con depuración USB activada, pero el móvil solo carga.

1. Guarda tu trabajo, apaga completamente el móvil y enciéndelo con el botón de encendido.
2. Si se repite, busca una versión más reciente en **Actualización del sistema**.

- REDMAGIC 9S Pro (NX769J)

- [Notas de versión oficiales de REDMAGIC 9S Pro](https://help.redmagic.gg/hc/en-us/articles/54937952274969-REDMAGIC-9S-Pro)

<a id="debugging-brand-redmi"></a>

#### Redmi

<a id="redmi-k90-screen-off"></a>

##### No se encuentran dispositivos con la pantalla apagada, pero sí al encenderla

HyperOS OS4.0.5 (Android 16).

1. Activa la pantalla del móvil de destino y consulta su IP y puerto de conexión actuales en la pantalla principal de **Depuración inalámbrica**.
2. Si aún aparece el emparejamiento anterior, usa esa dirección y ese puerto en adb toolbox para volver a conectar.

- REDMI K90


<a id="redmi-scheduled-power"></a>

##### El apagado programado interrumpe la depuración

Si la conexión siempre se corta a la misma hora, comprueba si el móvil tiene un apagado programado.

1. Abre **Ajustes → Batería → Funciones adicionales → Programar encendido/apagado** y consulta la hora de apagado.
2. Programa el apagado para después de terminar de depurar. Si el móvil ya está apagado, enciéndelo y desbloquéalo. Comprueba **Depuración inalámbrica** y vuelve a conectar.

- REDMI Note 13 Pro 5G

- [Problemas con el encendido y apagado programados en REDMI Note 13 Pro 5G](https://www.mi.com/global/support/faq/details/KA-569519/)

##### El móvil está conectado, pero las pulsaciones de teclas simuladas no responden

Android 12 con **Depuración USB (ajustes de seguridad)** en las opciones para desarrolladores.

1. En las opciones para desarrolladores, activa **Depuración USB** y **Depuración USB (ajustes de seguridad)**.
2. Completa la verificación de cuenta o SIM que solicite el móvil.
3. Reinicia el móvil, vuelve a conectar desde adb toolbox y prueba la tecla otra vez.

- Redmi K40

- [Guía de configuración de depuración de dispositivos Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="redmi-miui-debugging-account"></a>

##### Al activar un interruptor de depuración, el móvil pide iniciar sesión o insertar una SIM

Algunos móviles con MIUI o HyperOS piden iniciar sesión en una cuenta Xiaomi o insertar una SIM al activar **Depuración USB (ajustes de seguridad)** o **Instalar por USB**.

1. Mantén el móvil conectado a Internet. Inicia sesión en tu cuenta Xiaomi siguiendo las indicaciones de la pantalla o comprueba que el móvil reconozca tu SIM.
2. Vuelve a **Opciones para desarrolladores** y activa el interruptor otra vez. Si sigue indicando que está restringido temporalmente, consulta al soporte de Xiaomi.

- [Restricciones de SIM para instalar por USB en Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="debugging-brand-samsung"></a>

#### Samsung

<a id="samsung-knox-debugging"></a>

##### No se pueden abrir las opciones para desarrolladores

Móvil Samsung gestionado por una organización con Android 11 o posterior.

1. Pregunta al administrador si Knox Guard ha desactivado ADB y el modo de desarrollador.

- [Políticas de depuración de Samsung Knox Guard](https://docs.samsungknox.com/admin/knox-guard/how-to-guides/manage-devices/block-and-unblock-adb-command-and-developer-mode/)

<a id="samsung-auto-blocker"></a>

##### El Bloqueador automático impide la depuración

One UI 6.0 o posterior. En Galaxy S23 Ultra, comprueba el Bloqueador automático si ambos interruptores de depuración están atenuados.

1. Abre **Ajustes → Seguridad y privacidad → Bloqueador automático** y comprueba si está activado.
2. Antes de desactivar temporalmente **Bloqueador automático**, comprueba que sea tu dispositivo y que los equipos y la red de tu entorno sean de confianza. Vuelve a **Opciones para desarrolladores** y activa la depuración que necesites. Activa de nuevo el Bloqueador automático al terminar.
3. Si la depuración funcionaba y deja de hacerlo, comprueba **Activar automáticamente**. En One UI 8.5 o posterior, el Bloqueador automático se reactiva al cabo de unos 30 minutos si ese ajuste está activado.
4. Si una empresa o centro educativo gestiona el dispositivo y no puedes cambiar el interruptor, pide al administrador que revise el Bloqueador automático.

- [Modelos y versiones de One UI](https://www.samsung.com/us/support/answer/ANS10001639/)
- [Modelos y anuncios de actualización de One UI](https://news.samsung.com/us/samsungs-one-ui-8-expands-more-galaxy-devices/)
- [Bloqueador automático y restricciones USB](https://www.samsung.com/us/support/answer/ANS10003636/)
- [Ajuste de reactivación a los 30 minutos del Bloqueador automático de Samsung](https://galaxystore.samsung.com/detail/com.samsung.android.rampart?langCd=ko)
- [Políticas del Bloqueador automático de Samsung para dispositivos gestionados](https://docs.samsungknox.com/admin/knox-platform-for-enterprise/knox-service-plugin/release-notes/26-08/#configure-auto-blocker)

<a id="samsung-pairing-notifications"></a>

##### El móvil muestra el código de emparejamiento, pero la notificación no tiene campo de entrada

1. Abre **Ajustes → Notificaciones → Ajustes avanzados** y activa **Administrar categorías de notificación por aplicación**.
2. Abre **Ajustes → Aplicaciones → adb toolbox → Notificaciones → Categorías de notificación** y activa **Detección de emparejamiento inalámbrico**. Empareja de nuevo. Si no aparece la notificación, consulta [qué hacer si aparece el código, pero no la notificación](#pairing-notification-missing).

- [Ajustes de categorías de notificación de Samsung](https://www.samsung.com/us/support/answer/ANS10002521/)

<a id="samsung-secure-folder-notifications"></a>

##### adb toolbox en Carpeta segura no muestra la notificación de emparejamiento

adb toolbox está instalado en **Carpeta segura** de Samsung.

1. Abre **Carpeta segura → Más opciones → Ajustes → Notificaciones → Notificaciones de aplicaciones** y comprueba que se permitan para adb toolbox.
2. Si las notificaciones solo desaparecen al bloquear la carpeta, desbloquéala, abre adb toolbox dentro de ella y vuelve a emparejar.

- [Solución de problemas de notificaciones de Carpeta segura de Samsung](https://www.samsung.com/us/support/troubleshoot/TSG10007275/)

<a id="samsung-dnd-notifications"></a>

##### No molestar oculta la notificación de emparejamiento del panel

**No molestar** está configurado para **Ocultar todo** u ocultar las notificaciones del panel.

1. Mantén pulsado **No molestar** en los ajustes rápidos y abre **Permitido durante No molestar → Notificaciones de aplicaciones**.
2. Añade adb toolbox a las aplicaciones que pueden mostrar notificaciones e inicia el emparejamiento.

- [Ajustes de notificaciones de No molestar de Samsung](https://www.samsung.com/us/support/answer/ANS10002889/)

<a id="samsung-deep-sleep"></a>

##### adb toolbox deja de buscar al cambiar a Ajustes

1. Abre **Ajustes → Batería → Límites de uso en segundo plano → Aplicaciones en suspensión profunda**.
2. Si aparece adb toolbox, quítalo de la lista y ábrelo para emparejar. Si sigue sin encontrar el dispositivo, consulta [qué hacer si no termina la búsqueda del servicio de emparejamiento](#pairing-service-search).

- [Ajustes de aplicaciones en suspensión profunda de Samsung](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sleeping-apps/)

<a id="samsung-auto-restart"></a>

##### El móvil se reinicia cuando está inactivo y se desconecta la depuración

Si el móvil se reinicia solo, comprueba **Reiniciar cuando sea necesario** o **Reiniciar según horario** en Mantenimiento del dispositivo.

1. Abre **Ajustes → Mantenimiento del dispositivo → Optimización automática → Reinicio automático**.
2. Desactiva temporalmente **Reiniciar cuando sea necesario** mientras depuras o programa el reinicio para más tarde.
3. Si ya se ha reiniciado, desbloquea el móvil, comprueba **Depuración inalámbrica** y vuelve a conectar.

- [Guía de optimización y reinicio automático de Samsung](https://www.samsung.com/us/support/answer/ANS10001374/)

<a id="galaxy-s21-fe-pin-unlock-adb-disconnects"></a>

##### La depuración se desconecta después de introducir el PIN de bloqueo

Android 16 con USB o puerto Wi-Fi fijo.

1. Desbloquea el móvil y espera a la pantalla de inicio antes de volver a conectar desde adb toolbox.
2. Cuando vuelva a estar en línea, continúa la operación.

- Samsung Galaxy S21 FE 5G (SM-G990B)

- [Modelos Galaxy S21 FE de Samsung y manual de Android 16](https://www.samsung.com/ie/support/model/SM-G990BLVDEUA/)

<a id="samsung-maintenance-mode"></a>

##### No aparecen las aplicaciones o los archivos originales en el modo de mantenimiento

One UI 5 o posterior.

1. Después de la reparación, el propietario puede abrir **Ajustes → Mantenimiento del dispositivo → Modo Mantenimiento**, salir del modo, reiniciar y verificar su identidad.
2. Después de reiniciar, vuelve a la cuenta del propietario y comprueba las aplicaciones y archivos originales en adb toolbox.

- [Guía del modo Mantenimiento de Samsung](https://www.samsung.com/us/support/answer/ANS10003675/)

<a id="samsung-dual-messenger-downloaded-files"></a>

##### adb toolbox no muestra los archivos guardados por una copia de una aplicación de mensajería

En Galaxy Note10+ con Android 11, los archivos descargados mediante **Mensajería dual** (Dual Messenger) se guardan por separado.

1. En el móvil, abre **Mis archivos → Almacenamiento interno → DualApp → DCIM** y entra en la carpeta de la aplicación de mensajería.
2. Si Mis archivos permite copiar o compartir los elementos, guárdalos en una carpeta normal, como **Download**, de la cuenta del propietario y compruébalos en adb toolbox.

- Samsung Galaxy Note10+

- [Guía de Mensajería dual de Samsung](https://www.samsung.com/us/support/answer/ANS10001650/)

<a id="samsung-knox-screen-capture"></a>

##### No se pueden hacer capturas en varias aplicaciones de un Samsung gestionado por una empresa o centro educativo

Android 8 o posterior con Knox Manage y capturas desactivadas por el administrador.

1. Abre varias pantallas normales en el móvil o en el perfil de trabajo y prueba la función de captura de pantalla del propio móvil.
2. Si el móvil indica que el administrador restringe las capturas, pídele que revise ese ajuste en Knox Manage.

- [Ajustes de capturas de Samsung Knox Manage](https://docs.samsungknox.com/admin/knox-manage/new-console/references/android-policies/)

<a id="galaxy-s20-adb-restarts-on-usb"></a>

##### La depuración se desconecta al conectar el móvil al ordenador o cambiar el modo USB

En Galaxy S20 (One UI 5.1, Android 13), puede ocurrir al conectar al ordenador. En Galaxy S23 (One UI 9, Android 17), al cambiar el USB a **Transferencia de archivos**.

1. Espera a que el móvil vuelva a aparecer en la lista de dispositivos.
2. Vuelve a conectar antes de continuar la operación.

- Samsung Galaxy S20
- Samsung Galaxy S23

- [Información de versión de Samsung One UI 9](https://www.samsung.com/in/support/mobile-devices/one-ui-software-update/)

<a id="samsung-dex-station"></a>

##### DeX se cierra al conectar al ordenador un móvil que está en DeX Station para depurarlo

El móvil está ejecutando DeX en una base DeX Station.

1. Para seguir usando DeX, conecta el móvil y el dispositivo desde el que depuras a la misma red de confianza.
2. Si el móvil admite depuración inalámbrica, continúa por Wi-Fi.

- [Guía de depuración de Samsung DeX Station](https://developer.samsung.com/samsung-dex/testing.html)

<a id="samsung-one-ui-7-locked-usb"></a>

##### El móvil solo carga por USB después de una hora bloqueado

One UI 7 con **Bloquear conexiones USB mientras está bloqueado** activado. El ajuste restringe las conexiones USB nuevas después de una hora de bloqueo.

1. Si Android pide desbloquear y volver a conectar, desbloquea el móvil primero.
2. Vuelve a conectar el móvil al ordenador y comprueba si la depuración USB vuelve a funcionar.

- [Restricciones USB durante el bloqueo de One UI 7 de Samsung](https://www.samsung.com/us/support/troubleshoot/TSG10005233/)

<a id="debugging-brand-sharp"></a>

#### Sharp

##### No se encuentra el servicio de emparejamiento al activar el ahorro de energía

El ajuste de ahorro de energía **長エネスイッチ** está activado.

1. Desactiva temporalmente **長エネスイッチ** y permanece en la misma red Wi-Fi.
2. Vuelve a adb toolbox y empareja de nuevo.

- AQUOS sense8

- [Ajustes de ahorro de energía de AQUOS sense8](https://sharpmobile.zendesk.com/hc/ja/articles/24727176637081)

<a id="debugging-brand-sonim"></a>

#### Sonim

<a id="sonim-usb-power-saving"></a>

##### El móvil se apaga automáticamente un rato después de retirarlo de la base de carga

Android 14 con **Ahorro de energía USB** (USB Power Saving) configurado para apagar el móvil al desconectar la alimentación externa.

1. Enciende y desbloquea el móvil. En **Ajustes → Batería**, busca **Ahorro de energía USB** (USB Power Saving).
2. Revisa el ajuste de apagado automático al desconectar la alimentación (**Automatic power OFF**). Si lo configuraste tú, amplía el tiempo de espera o desactívalo y vuelve a conectar desde adb toolbox.

- Sonim XP Pro
- Sonim XP Pro Thermal

- [Guía de ahorro de energía USB de Sonim XP Pro](https://sonimtech.com/hubfs/Sonim/phones__xp-pro/SonimXPPro_UG_ATT_v2.0_20260408_EN_FINAL.pdf#page=47)
- [Guía de ahorro de energía USB de Sonim XP Pro Thermal](https://sonimtech.com/hubfs/Sonim/phones__xp-pro-thermal/SonimXPProThermal_UG_ATT_v2.02_20260701_EN_FINAL-1.pdf)

<a id="debugging-brand-sony"></a>

#### Sony

##### No se encuentra el servicio de emparejamiento al cambiar a Ajustes con STAMINA activado

Comprueba primero que STAMINA esté activado y que el sistema permita ajustar el consumo en segundo plano de cada aplicación.

1. Abre **Ajustes → Aplicaciones → adb toolbox → Uso de batería de la aplicación**.
2. Activa **Permitir uso en segundo plano**, elige **Sin restricciones** y vuelve a adb toolbox para emparejar.

- [Ajustes de STAMINA de Sony](https://helpguide.sony.net/mobile/xperia-1m7/v1/en/contents/stamina_mode.html)
- [Ajustes de batería por aplicación de Sony](https://helpguide.sony.net/mobile/xperia-1m6/v1/en/contents/stamina_mode.html)

<a id="sony-usb-purpose"></a>

##### El móvil pide elegir un modo USB

1. Conserva el modo actual y cierra la ventana.
2. Si aparece **¿Permitir depuración USB?**, comprueba que corresponda a tu ordenador antes de permitirla.
3. Revisa la lista de dispositivos del ordenador para comprobar si el móvil sigue apareciendo.

- [Guía de conexión USB de Xperia](https://www.sony.com/electronics/support/articles/SX187901)

<a id="debugging-brand-tcl"></a>

#### TCL

<a id="tcl-flip-go-developer-options-svn"></a>

##### No hay número de compilación y pulsar la tecla de confirmación no abre las opciones para desarrolladores

Android 11 con **SVN** en **Información de software**.

1. Abre **Ajustes → Información del teléfono → Información de software** y sitúa el cursor sobre **SVN**.
2. Pulsa varias veces la tecla de función izquierda bajo la pantalla hasta que aparezca el aviso de que el modo de desarrollador está activado. Vuelve a Ajustes y busca **Opciones para desarrolladores**.

- TCL FLIP Go (4058W)

- [Modelos oficiales y soporte de TCL FLIP Go](https://support.tcl.com/repairsreplacements-flip/tcl-flip-go-eol-service-and-support)

<a id="debugging-brand-unihertz"></a>

#### Unihertz

##### La búsqueda de emparejamiento se detiene al apagar la pantalla

Jelly 2 (Android 11) o Jelly Star (Android 13). Si cambiar la optimización de batería no ha servido, revisa los dos ajustes siguientes.

1. Abre **Ajustes → DuraSpeed** y permite la ejecución de adb toolbox en segundo plano.
2. En **Ajustes → Asistencia inteligente → App blocker** (Bloqueador de aplicaciones), comprueba que adb toolbox no esté bloqueado y vuelve a emparejar.

- [Guía de aplicaciones en segundo plano de Android 11](https://www.unihertz.com/products/jelly-2)
- [Guía de aplicaciones en segundo plano de Android 13](https://www.unihertz.com/products/jelly-star)

<a id="debugging-brand-vivo"></a>

#### vivo

<a id="vivo-background-wifi-debugging"></a>

##### La búsqueda se detiene al abrir Ajustes o apagar la pantalla

OriginOS con **Gestión del consumo en segundo plano** en los ajustes de batería.

1. Si solo adb toolbox deja de buscar dispositivos, abre **Ajustes → Batería → Gestión del consumo en segundo plano**, selecciona adb toolbox y activa **Permitir alto consumo en segundo plano**.
2. Si **Modo de reposo** también desconecta Wi-Fi, desactívalo temporalmente en **Ajustes → Batería**. Conecta de nuevo a Wi-Fi y vuelve a conectar desde adb toolbox.

- [Ajustes de energía en segundo plano y red de vivo](https://kefu.vivo.com.cn/robot/imgmsgData/4ec81ca5ab19401687347b14173c9608/index_1.html?t=1)
- [Desconexiones Wi-Fi del modo de reposo de vivo](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-network-assistant-switching"></a>

##### La depuración se desconecta al cambiar a datos móviles

OriginOS con **Cambio automático de red de datos** activado en **Asistente de red**.

1. Abre **Ajustes → WLAN → Asistente de red** y desactiva temporalmente **Cambio automático de red de datos**. Vuelve a la red Wi-Fi original, abre de nuevo adb toolbox y vuelve a conectar.

- [Solución de problemas del cambio automático de red de vivo](https://aikefu.vivo.com.cn/imgtextdata/ssr/imagetext/4ec81ca5ab19401687347b14173c9608)

<a id="vivo-secure-input-screenshot"></a>

##### Las capturas de la pantalla de contraseña salen negras

OriginOS 4 (Android 14) con entrada segura o protección contra capturas y grabaciones de pantalla activada.

1. Introduce la contraseña en el móvil. Haz la captura después de salir de la pantalla de contraseña.

- vivo S18

- [Especificaciones del sistema de vivo S18](https://www.vivo.com.cn/vivo/param/s18)

<a id="vivo-usb-simulated-touch"></a>

##### El USB está conectado, pero las pulsaciones simuladas no responden

Algunos móviles con OriginOS o Funtouch OS tienen una opción de simulación de pulsaciones por USB en **Opciones para desarrolladores**.

1. Activa **Simular pulsaciones por USB** en **Opciones para desarrolladores** y vuelve a probar.
2. Restaura el ajuste original al terminar.


<a id="debugging-brand-xiaomi"></a>

#### Xiaomi

<a id="xiaomi-phone-manager"></a>

##### Las opciones para desarrolladores desaparecen tras un análisis de Seguridad

1. Abre **Información del teléfono** y toca varias veces la versión del sistema o de MIUI.
2. Abre **Ajustes adicionales → Opciones para desarrolladores** y comprueba **Depuración USB**.
3. Espera a terminar la depuración antes de volver a analizar u optimizar el móvil.

- [Modelos y versiones del sistema](https://www.mi.com/global/product/xiaomi-14t/specs/)
- [Funciones de la aplicación Seguridad de Xiaomi](https://www.mi.com/global/support/faq/details/KA-507670/)
- [Las opciones para desarrolladores se ocultan tras optimizar](https://www.mi.com/global/support/faq/details/KA-168765/)
- [Buscar las opciones para desarrolladores](https://www.mi.com/global/support/faq/details/KA-503361/)

<a id="xiaomi-notification-style"></a>

##### El emparejamiento falla nada más introducir el código

Comprueba si los ajustes de notificaciones de MIUI incluyen **Estilo de notificaciones**.

1. Abre **Gestión de notificaciones → Estilo de notificaciones** y elige el estilo nativo.
2. Abre de nuevo la pantalla de emparejamiento e introduce el nuevo código de seis dígitos en la notificación.
3. Cuando aparezca una entrada nueva en **Depuración inalámbrica → Dispositivos vinculados**, conecta desde adb toolbox.


<a id="xiaomi-network-switching"></a>

##### La depuración se desconecta cuando el móvil cambia de red automáticamente

Si el móvil cambió de red cuando se cortó la conexión, comprueba el ajuste **Cambio de red**.

1. Abre **Ajustes → Wi-Fi → Aceleración de red** y busca **Cambio de red**.
2. Desactiva temporalmente **Cambio de red** y vuelve a la red Wi-Fi de confianza que usas para depurar. Si sigue sin conectar, consulta [cómo volver a conectar tras cambiar de Wi-Fi o reiniciar](#adb-reconnect-after-network).

- [Guía de cambio de red de Xiaomi](https://www.mi.com/uk/support/faq/details/KA-639845/)

##### El móvil está conectado, pero las pulsaciones de teclas simuladas no responden

Android 12 con **Depuración USB (ajustes de seguridad)** en las opciones para desarrolladores.

1. En las opciones para desarrolladores, activa **Depuración USB** y **Depuración USB (ajustes de seguridad)**.
2. Completa la verificación de cuenta o SIM que solicite el móvil.
3. Reinicia el móvil, vuelve a conectar desde adb toolbox y prueba la tecla otra vez.

- Mi 11X

- [Guía de configuración de depuración de dispositivos Android](https://developer.android.com/studio/run/device#device-mirroring)

<a id="xiaomi-adb-permissions"></a>

##### El móvil está conectado, pero una operación muestra un error de permisos insuficientes

Busca **Depuración USB (ajustes de seguridad)** en **Opciones para desarrolladores**.

1. En las opciones para desarrolladores, activa **Depuración USB** y **Depuración USB (ajustes de seguridad)**.
2. Si el móvil pide verificar la cuenta o la SIM, sigue sus indicaciones.
3. Vuelve a conectar y repite la operación. Android puede seguir bloqueando el acceso a archivos privados de otras aplicaciones.
4. Si las teclas simuladas siguen sin funcionar, reinicia el móvil, vuelve a conectar y pruébalas otra vez.


<a id="miui-debugging-sim-account"></a>

##### Al activar un interruptor de depuración, el móvil pide iniciar sesión o insertar una SIM

Algunos móviles con MIUI o HyperOS piden iniciar sesión en una cuenta Xiaomi o insertar una SIM al activar **Depuración USB (ajustes de seguridad)** o **Instalar por USB**.

1. Mantén el móvil conectado a Internet. Inicia sesión en tu cuenta Xiaomi siguiendo las indicaciones de la pantalla o comprueba que el móvil reconozca tu SIM.
2. Vuelve a **Opciones para desarrolladores** y activa el interruptor otra vez. Si sigue indicando que está restringido temporalmente, consulta al soporte de Xiaomi.

- [Restricciones de SIM para instalar por USB en Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="xiaomi-dual-apps"></a>

##### Al abrir una aplicación dual se inicia la original

MIUI o HyperOS con **Aplicaciones duales** activadas.

1. En la pantalla de inicio del móvil de destino, toca el icono con la insignia de aplicaciones duales.
2. Cuando veas la cuenta en la aplicación duplicada, continúa.

- [Guía de aplicaciones duales de Xiaomi](https://www.mi.com/global/support/faq/details/KA-484739/)
- [Cómo iniciar aplicaciones para un usuario concreto en Android](https://developer.android.com/work/managed-profiles)

<a id="xiaomi-usb-install"></a>

##### ADB está conectado, pero la instalación USB está bloqueada

MIUI con el interruptor **Instalar por USB** en **Opciones para desarrolladores** y el error INSTALL_FAILED_USER_RESTRICTED.

1. Comprueba que el APK proceda de una fuente de confianza. Desbloquea el móvil y busca una solicitud de instalación pendiente de confirmar.
2. Si **Instalar por USB** está desactivado, actívalo y vuelve a instalar el APK. También puedes instalar la aplicación desde su tienda original.
3. Si al activar **Instalar por USB** te pide iniciar sesión o verificar una SIM, consulta [qué hacer si el móvil pide iniciar sesión o insertar una SIM](#miui-debugging-sim-account).

- [Restricciones de instalación USB de Xiaomi](https://privacy.mi.com/security-pad-global/en_US/)

<a id="choose-debugging-system"></a>

### Elegir sistema operativo

<a id="debugging-system-calyxos"></a>

#### CalyxOS

<a id="calyxos-firewall-wireless-debugging"></a>

##### El cortafuegos bloquea la conexión inalámbrica

Si has restringido Wi-Fi o el acceso a la red en segundo plano de adb toolbox en **Cortafuegos** (Firewall), revisa ese ajuste.

1. Abre el cortafuegos de CalyxOS, permite que adb toolbox use la red actual y vuelve a emparejar.

- [Permitir acceso a la red por aplicación en el cortafuegos de CalyxOS](https://calyxos.org/docs/guide/getting-started/#datura-firewall-guide)

<a id="calyxos-locked-usb-debugging"></a>

##### La depuración USB no se inicia mientras el móvil está bloqueado

Con los ajustes USB predeterminados, el móvil restringe las nuevas conexiones USB mientras está bloqueado. Si un Fairphone 5 bloqueado aún acepta nuevos dispositivos USB, puedes actualizar a CalyxOS 6.4.1 o posterior.

1. Desbloquea el móvil y vuelve a conectarlo a tu ordenador.
2. Si el móvil sigue cargando solamente después de desbloquearlo, comprueba si **Ajustes → Seguridad y privacidad → Restringir USB** (Restrict USB) está configurado para rechazar siempre. Si permite USB pero no aparece la solicitud, consulta [qué hacer si no aparece «¿Permitir depuración USB?»](#usb-authorization-missing).

- [Restricciones USB predeterminadas de CalyxOS](https://calyxos.org/docs/guide/faq/#why-is-my-usb-device-not-working)
- [Restricciones de conexión USB de Fairphone 5](https://calyxos.org/news/2025/02/20/usb-restriction-fp5-security/)

<a id="debugging-system-grapheneos"></a>

#### GrapheneOS

<a id="grapheneos-wireless-debugging-tile"></a>

##### Ha desaparecido el ajuste rápido de depuración inalámbrica

Este acceso puede desaparecer después de actualizar a Android 17.

1. Abre **Ajustes → Sistema → Opciones para desarrolladores** y activa **Depuración inalámbrica**.

- [Ajustes de depuración inalámbrica de Android](https://developer.android.com/tools/adb#wireless)

<a id="grapheneos-network-permission"></a>

##### adb toolbox no encuentra el dispositivo al desactivar el permiso de red

Sin el permiso de **Red**, adb toolbox no puede conectar al propio móvil, ni siquiera con una dirección local.

1. En los ajustes de Android, abre **Información de la aplicación** de adb toolbox, activa **Red** y vuelve a emparejar. Si sigue sin encontrar el dispositivo, consulta [qué hacer si no termina la búsqueda del servicio de emparejamiento](#pairing-service-search).

- [Permiso de red de GrapheneOS](https://grapheneos.org/features#network-permission-toggle)

<a id="grapheneos-usb-charging-only"></a>

##### El móvil solo carga por USB incluso después de desbloquearlo

Comprueba si **Puerto USB-C** (USB-C port) está en **Solo carga** (Charging-only).

1. Abre **Ajustes → Seguridad → Protección contra vulnerabilidades → Puerto USB-C** y comprueba el modo.
2. Para usar la depuración USB, elige el modo predeterminado **Solo carga cuando está bloqueado** (Charging-only when locked). Desbloquea el móvil antes de conectarlo a tu ordenador. Si no aparece la solicitud, consulta [qué hacer si no aparece «¿Permitir depuración USB?»](#usb-authorization-missing).

- [Ajustes del puerto USB-C de GrapheneOS](https://grapheneos.org/faq#file-transfer)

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

## Fallo del emparejamiento inalámbrico


<a id="android-kiosk-pairing-notifications"></a>

<a id="phone-manager-recovery"></a>

<a id="android-17-debugging-status"></a>

<a id="wireless-setting-missing"></a>

### No aparece Depuración inalámbrica

1. En un móvil, el emparejamiento con código requiere Android 11 o posterior. Comprueba la versión en **Ajustes → Información del teléfono** y busca **Depuración inalámbrica** en **Opciones para desarrolladores**.
2. Si el móvil solo está compartiendo una zona Wi-Fi o está conectado por Ethernet, conéctalo primero a una red Wi-Fi de confianza. Si ves el interruptor pero no puedes usarlo, consulta [qué hacer si el interruptor está atenuado o no se puede activar](#debugging-switch-blocked).
3. Si el móvil no tiene ese interruptor, puedes [activar la depuración inalámbrica desde un ordenador](open-wireless-debugging.md).

- [Guía de depuración inalámbrica de Android](https://developer.android.com/tools/adb#wireless)

<a id="wifi-randomized-mac"></a>

<a id="openwrt-wpa3-wifi-join-failure"></a>

<a id="wireless-debugging-ipv4-address"></a>

<a id="wireless-discovery-multicast-filter"></a>

<a id="pairing-service-search"></a>

### adb toolbox no termina de buscar el servicio de emparejamiento

1. En el dispositivo de destino, abre **Vincular dispositivo con código de vinculación** y deja la pantalla abierta. En el móvil donde se ejecuta adb toolbox, permite la ejecución en segundo plano desde Ajustes. En Android 17 o posterior, toca **Permitir** si solicita acceso a la red local. Si antes lo rechazaste, actívalo en los **Permisos** de la aplicación en Ajustes.
2. Para otro dispositivo, conecta ambos a la misma red Wi-Fi de confianza. Cambia de red si la Wi-Fi de invitados impide la comunicación entre dispositivos.
3. Si ya hay un registro de emparejamiento en el móvil, consulta [qué hacer si aparece emparejado, pero no conecta](#adb-paired-no-connection).

- [Guía de depuración inalámbrica de Android](https://developer.android.com/tools/adb#wireless)
- [Permisos de red local de Android](https://developer.android.com/privacy-and-security/local-network-permission)
- [Guía del aislamiento de clientes del router](https://www.asus.com/us/support/faq/1044821/)

<a id="android-focus-mode-pairing-notification"></a>

<a id="pairing-screen-sharing"></a>

<a id="pairing-notification-missing"></a>

### Aparece el código de emparejamiento, pero no la notificación

1. Desbloquea el móvil y despliega el panel de notificaciones para buscar la de adb toolbox. Con **Atenuación de notificaciones** activada, puede aparecer solo en ese panel.
2. En Android 13 o posterior, abre **Ajustes → Aplicaciones → adb toolbox → Notificaciones**, permítelas y vuelve a emparejar.
3. Si acabas de detener adb toolbox, ábrelo de nuevo. Si está en Espacio privado o en un perfil de trabajo, desbloquea el espacio o reanuda el perfil primero y después abre la aplicación. Si compartir pantalla oculta la notificación, deja de compartirla y vuelve a emparejar.

- [Permisos de notificaciones de Android 13](https://developer.android.com/develop/ui/compose/notifications/notification-permission)
- [Compartir pantalla en Android 15](https://developer.android.com/about/versions/15/behavior-changes-all)

<a id="wireless-pairing-no-split-screen"></a>

<a id="pairing-code-fails"></a>

### El código de emparejamiento caduca o falla de inmediato

1. Vuelve a **Depuración inalámbrica** y abre otra vez la pantalla de emparejamiento.
2. Deja la ventana del código abierta. Para emparejar este móvil desde una notificación, introduce en ella el nuevo código de seis dígitos. Si no encuentras la notificación, consulta [qué hacer si aparece el código, pero no la notificación](#pairing-notification-missing). Para otro dispositivo, actualiza el código y el puerto de emparejamiento en el formulario de adb toolbox.
3. Si la pantalla de emparejamiento se cierra al salir de Ajustes, ábrela de nuevo y sigue los pasos para [este móvil](local-connection.md#section-2) u [otro dispositivo](remote-connection.md#section-2).

- [Instrucciones de emparejamiento inalámbrico de Android](https://developer.android.com/tools/adb#wireless)

<a id="reconnect-adb"></a>

## Restablecer una conexión interrumpida


<a id="adb-background-disconnect"></a>

### El dispositivo se desconecta al bloquear la pantalla o dejar la aplicación en segundo plano

1. Desbloquea el móvil. Comprueba que esté conectado a Wi-Fi y que **Depuración inalámbrica** siga activada y vuelve a conectar.
2. Si se desconecta en cuanto sales de adb toolbox, permite la ejecución en segundo plano en los ajustes de batería de la aplicación.


<a id="android-find-hub-lost-network-restricted"></a>

<a id="android-advanced-protection-wifi-autoconnect"></a>

<a id="adb-reconnect-after-network"></a>

### Has cambiado de red Wi-Fi o reiniciado el móvil

1. Con la depuración inalámbrica de Android, desbloquea el dispositivo y conéctalo a Wi-Fi. Abre **Depuración inalámbrica** y usa la IP y el puerto de conexión actuales para volver a conectar.
2. Si usas el puerto fijo 5555 para otro dispositivo, consulta su nueva IP después de cambiar de Wi-Fi. Normalmente tendrás que abrir el puerto de nuevo tras reiniciar. Si lo activaste desde una notificación de emparejamiento, consulta [cómo volver a conectar este móvil](local-connection.md#tcpip-reconnect). Si usaste un ordenador, sigue los [pasos de configuración desde el ordenador](open-wireless-debugging.md#after-restart).

- [Solución de problemas de depuración inalámbrica de Android](https://developer.android.com/tools/adb#wireless)

<a id="adb-paired-no-connection"></a>

### El dispositivo está emparejado, pero no conecta

1. Si el registro de emparejamiento sigue ahí, usa la IP y el puerto de conexión actuales de **Depuración inalámbrica**. Sigue los [pasos para volver a conectar este móvil](local-connection.md#connection-check) o los [pasos para volver a conectar otro dispositivo](remote-connection.md#already-paired).
2. Si solo falla al activar una VPN, comprueba si la VPN permite el acceso a la red local.
3. Vuelve a emparejar si el dispositivo aparece como no autorizado o si no encuentras el registro anterior. Si acabas de borrar los datos de adb toolbox, elimina el emparejamiento anterior en el móvil de destino antes de repetirlo.

- [Solución de problemas de depuración inalámbrica de Android](https://developer.android.com/tools/adb#wireless)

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

## Problemas de permisos ADB


<a id="family-link-developer-options"></a>

<a id="debugging-switch-blocked"></a>

### El interruptor de depuración está atenuado o no se puede activar

1. Si usas el perfil de invitado u otro usuario, vuelve al perfil del propietario antes de abrir **Opciones para desarrolladores**.
2. Si el móvil está gestionado por tus padres, un centro educativo o una empresa, pregunta a tus padres o al administrador si puedes activar la depuración.

- [Restricciones de administración de dispositivos Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)
- [Ajustes de Family Link para dispositivos Android](https://support.google.com/families/answer/18753591)

<a id="app-requires-debugging-disabled"></a>

<a id="android-archived-app-unavailable"></a>

<a id="android-wait-for-debugger"></a>

<a id="android-work-profile-adb-restriction"></a>

<a id="adb-text-input-characters"></a>

<a id="android-protected-package-management"></a>

<a id="adb-operation-denied"></a>

### El dispositivo está conectado, pero faltan permisos para la operación

1. Si solo afecta a aplicaciones con el icono de un maletín, consulta al administrador si el perfil de trabajo permite la depuración.
2. Si no puedes desactivar o desinstalar una aplicación del sistema, busca **Desactivar** o **Desinstalar** en **Ajustes → Aplicaciones** del móvil. Para problemas con archivos o capturas, consulta [qué hacer si no se pueden leer algunos archivos o las capturas salen negras](#adb-files-and-screenshots).
3. Si se introducen números, pero no caracteres chinos o emojis, vuelve a **Modo de entrada de texto (predeterminado)** en adb toolbox e introduce el texto otra vez.

- [Restricciones de depuración en perfiles de trabajo de Android](https://developer.android.com/reference/android/os/UserManager#DISALLOW_DEBUGGING_FEATURES)

<a id="fat32-target-file-size-limit"></a>

<a id="android-protected-window-capture"></a>

<a id="adb-files-and-screenshots"></a>

### No se pueden leer algunos archivos o las capturas salen negras

1. Después de reiniciar el móvil, desbloquéalo una vez antes de acceder al almacenamiento compartido. Si los archivos pertenecen a otro usuario o perfil de trabajo, abre la aplicación original desde ese usuario o perfil y usa las opciones de compartir o exportar que permita el sistema. Cambiar de usuario no concede automáticamente a ADB acceso a sus archivos.
2. En Android 11 o posterior, **Archivos locales** de adb toolbox no puede abrir la carpeta `Android/data` de otra aplicación. Exporta los archivos desde la aplicación original si los necesitas.
3. Si una captura sale negra, vuelve a la pantalla de inicio del móvil y haz otra. Si esa captura sale bien, vuelve a la aplicación anterior y comprueba si puedes compartir o exportar el contenido que necesitas.

- [Restricciones de capturas de ventanas seguras de Android](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE)
- [Restricciones de almacenamiento entre perfiles de usuario de Android](https://source.android.com/docs/devices/admin/multi-user-testing#device-paths)

<a id="apk-insufficient-target-storage"></a>

<a id="adb-apk-installation"></a>

### No se puede instalar o actualizar un APK

1. Busca abajo el código de error que aparece en adb toolbox. Si el móvil pide instalar la aplicación, comprueba su nombre y la fuente del APK.

<a id="apk-signature-mismatch"></a>

#### Las firmas no coinciden

- `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

La firma del APK no coincide con la de la aplicación instalada. Actualiza desde la tienda original o pide a quien publica la aplicación un APK con la misma firma. Si tienes que desinstalarla primero, haz una copia de sus datos antes.

<a id="apk-minimum-android-version"></a>

<a id="apk-android-version"></a>

#### Versión de Android incompatible

- `INSTALL_FAILED_OLDER_SDK`
- `INSTALL_FAILED_DEPRECATED_SDK_VERSION`

OLDER_SDK indica que el APK requiere una versión de Android más reciente. Usa una versión compatible con el sistema actual del móvil. DEPRECATED_SDK_VERSION indica que Android ha bloqueado una aplicación creada para una versión antigua. Descarga una versión más reciente de quien publica la aplicación.

<a id="apk-missing-split"></a>

#### Faltan archivos de instalación

- `INSTALL_FAILED_MISSING_SPLIT`

Esta aplicación necesita varios archivos de instalación y falta al menos uno. Instálala desde la tienda original o pide el paquete completo a quien la publica.

<a id="apk-version-downgrade"></a>

#### Un APK antiguo no puede sustituir la versión instalada

- `INSTALL_FAILED_VERSION_DOWNGRADE`

El APK corresponde a una versión anterior a la de la aplicación instalada en el móvil. Usa un paquete de la misma versión o de una posterior.

<a id="apk-verification-failed"></a>

#### Ha fallado la verificación de la instalación

- `INSTALL_FAILED_VERIFICATION_FAILURE`

El APK no ha superado la verificación de Android. Lee el mensaje del móvil y obtén el APK desde la tienda original o de quien publica la aplicación.

<a id="apk-install-confirmation-cancelled"></a>

#### Se ha cancelado la confirmación de instalación

- `INSTALL_FAILED_ABORTED: User rejected permissions`

El móvil ha rechazado la solicitud de instalación. Desbloquéalo e inténtalo de nuevo. Cuando aparezca la solicitud, comprueba el nombre de la aplicación antes de confirmar.

- [Reglas de actualización de aplicaciones Android](https://developer.android.com/google/play/app-updates)
- [Versión mínima de Android de una aplicación](https://developer.android.com/guide/topics/manifest/uses-sdk-element)
- [Restricciones para instalar aplicaciones antiguas a partir de Android 14](https://developer.android.com/about/versions/14/behavior-changes-all#minimum-target-api-level)
- [Requisitos de APK divididos de Android App Bundle](https://developer.android.com/guide/app-bundle#other_considerations)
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

## La depuración USB deja de funcionar


<a id="usb-authorization-missing"></a>

### No aparece «¿Permitir depuración USB?»

1. Desbloquea el móvil y comprueba que **Depuración USB** esté activada en **Opciones para desarrolladores**. Si ya autorizaste el ordenador, puede que no vuelva a aparecer la solicitud. Si Open Wireless Debugging muestra **Ready**, puedes continuar.
2. Desconecta los accesorios USB del móvil, como memorias o teclados. Si lo gestiona una empresa o centro educativo y el interruptor está atenuado, pregunta al administrador si se permite transferir datos por USB.


<a id="usb-locked-charge-only"></a>

### El móvil solo carga cuando está bloqueado

1. Desbloquea el móvil y comprueba si el ordenador lo detecta.


<a id="usb-mode-disconnect"></a>

### La conexión se corta después de cambiar el modo USB

1. Desbloquea el móvil y vuelve al modo USB que usabas antes de la desconexión.
2. Cuando aparezca la solicitud, comprueba que sea de tu ordenador y toca **Permitir**. Si no aparece, consulta [qué hacer si no aparece «¿Permitir depuración USB?»](#usb-authorization-missing).


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

Consulta los [pasos para resolver problemas de conexión del televisor](android-tv.md#aurzen-boom-air-debugging-toggle-stale).

<a id="samsung-older-adb-detection"></a>

Consulta los [pasos para resolver problemas de configuración desde el ordenador](open-wireless-debugging.md#samsung-older-adb-detection).

<a id="tcl-google-tv-debug-port-unavailable"></a>

Consulta los [pasos para resolver problemas de conexión del televisor](android-tv.md#tcl-google-tv-debug-port-unavailable).

<a id="chromebook-144-develop-android-apps-missing"></a>

Consulta los [pasos para resolver problemas de configuración desde el ordenador](open-wireless-debugging.md#chromebook-144-develop-android-apps-missing).

<a id="managed-chromebook-adb"></a>

Consulta los [pasos para resolver problemas de configuración desde el ordenador](open-wireless-debugging.md#managed-chromebook-adb).

<a id="waydroid-default-bridge-adb"></a>

Consulta los [pasos para resolver problemas de configuración desde el ordenador](open-wireless-debugging.md#waydroid-default-bridge-adb).

<a id="chromebook-usb-debugging-port"></a>

Consulta los [pasos para resolver problemas de configuración desde el ordenador](open-wireless-debugging.md#chromebook-usb-debugging-port).
