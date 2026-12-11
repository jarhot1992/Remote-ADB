<a id="tutorial-open-wireless-debugging"></a>

# Activar la depuración inalámbrica desde un ordenador (Android 5.0 o posterior)

Conecta por USB un móvil compatible con ADB y Android 5.0 o posterior. Abre el puerto fijo 5555 con Open Wireless Debugging y conecta después desde adb toolbox.

[README](../../../README.md) · [Centro de ayuda](README.md) · [Preguntas frecuentes](FAQ.md) · [Guías](tutorials.md) · [Languages](../README.md)

## Índice de la guía

- [Antes de empezar](#preparation-title)
- [Descargar y descomprimir la aplicación](#download)
- [Activar la depuración USB en el móvil](#prepare-phone)
- [Activar la depuración inalámbrica desde un ordenador](#run-tool)
- [Conectar el móvil en adb toolbox](#connect-in-adb-toolbox)
  - [Conectar este móvil](#connect-own-phone)
  - [Conectar otro móvil](#connect-another-phone)
- [Comprobar la conexión](#connection-check)
- [Problemas habituales](#common-problems)
  - [La aplicación no se abre o el móvil no aparece en la lista](#computer-usb-problems)
  - [No se puede activar la depuración inalámbrica](#enable-problems)
  - [La depuración está activada, pero la conexión falla o se corta](#connection-problems)
  - [Dispositivos especiales](#device-debugging-restrictions)

Conecta el móvil al ordenador por USB y usa Open Wireless Debugging para abrir el puerto ADB `5555`. Después puedes retirar el cable y conectarte desde adb toolbox. El móvil debe tener Android 5.0 o posterior, ser compatible con ADB y permitir activar la depuración USB.

1. [Elige la versión para tu ordenador](#download), descarga Open Wireless Debugging y descomprímelo.

   [Descargar v1.0.6 desde GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Ver el proyecto en GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

2. Conecta el móvil por USB, [activa la depuración USB y autoriza al ordenador](#prepare-phone).

3. En **USB devices**, espera a ver **Ready**, selecciona el móvil y haz clic en **Enable wireless debugging**. Desconecta el cable cuando la aplicación confirme que se ha activado.

4. En adb toolbox, conecta [este móvil](#connect-own-phone) u [otro móvil](#connect-another-phone) mediante el puerto `5555`.


adb toolbox requiere Android 7.0 o posterior. Para conectar un móvil con Android 5 o 6, instala adb toolbox en otro móvil y sigue los [pasos de conexión remota](#connect-another-phone).

<a id="preparation-title"></a>

## Antes de empezar

- Prepara un ordenador y un cable USB que permita transferir datos.
- Mantén el móvil desbloqueado para ver y aceptar la solicitud de depuración USB.

<a id="download"></a>

## Descargar y descomprimir la aplicación

1. Elige x64 para Windows. En Mac, elige Apple Silicon o Intel según el chip; en Linux, x64 o ARM64 según el procesador. Después de descargar el ZIP o .tar.xz, extrae todo su contenido en una misma carpeta.


[Descargar v1.0.6 desde GitHub](https://github.com/jarhot1992/adb-usb-to-wifi/releases/tag/v1.0.6) · [Ver el proyecto en GitHub](https://github.com/jarhot1992/adb-usb-to-wifi)

Descargar v1.0.6 desde la web oficial

- [Descargar para Windows x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-windows.zip) — Para ordenadores x64 con Windows 10 u 11. En Windows 11 ARM64, prueba a ejecutarlo en modo de compatibilidad x64. · 17.0 MiB

  Después de descomprimir, abre `Open Wireless Debugging.exe`

- [Descargar para macOS (Apple Silicon)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-arm64.zip) — Para Mac con chip de Apple y macOS 12 o posterior. · 13.6 MiB

  Después de descomprimir, abre `Open Wireless Debugging.app`

- [Descargar para macOS (Intel)](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-macos-x64.zip) — Para Mac con procesador Intel y macOS 12 o posterior. · 14.8 MiB

  Después de descomprimir, abre `Open Wireless Debugging.app`

- [Descargar para Linux x64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-x64.tar.xz) — Requiere un escritorio Linux, GTK 3 y permiso de acceso a los dispositivos USB. · 10.5 MiB

  Después de descomprimir, abre `open-wireless-debugging`

- [Descargar para Linux ARM64](https://nextaix.com/downloads/open-adb-tcpip-5555/1.0.6/Open-Wireless-Debugging-1.0.6-linux-arm64.tar.xz) — Requiere un escritorio Linux, GTK 3 y permiso de acceso a los dispositivos USB. · 9.2 MiB

  Después de descomprimir, abre `open-wireless-debugging`

<a id="prepare-phone"></a>

## Activar la depuración USB en el móvil

1. Abre **Ajustes → Información del teléfono** y busca **Número de compilación (Build number)**. En Samsung Galaxy suele estar en **Acerca del teléfono → Información de software → Número de compilación**. Si no lo encuentras, busca **Número de compilación** en Ajustes.

   ![Número de compilación (Build number) está en la parte inferior de Información del teléfono.](../assets/tutorials/t2.webp)

   Número de compilación (Build number) está en la parte inferior de Información del teléfono.

2. Toca **Número de compilación** siete veces. Introduce el PIN o la contraseña de bloqueo si lo solicita. Cuando Android confirme que eres desarrollador, vuelve a Ajustes.

3. Vuelve a **Ajustes** y abre **Opciones para desarrolladores (Developer options)**. Suelen estar dentro de **Sistema**; también puedes buscarlas directamente en Ajustes.

   ![En Sistema, abre Opciones para desarrolladores (Developer options).](../assets/tutorials/t3.webp)

   En Sistema, abre Opciones para desarrolladores (Developer options).

4. Desplázate hacia abajo hasta **Depuración** y activa **Depuración USB (USB debugging)**. Toca **Aceptar** si Android pide confirmación.

   ![Depuración USB (USB debugging) activada en Opciones para desarrolladores.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Depuración USB (USB debugging) activada en Opciones para desarrolladores.

5. Desbloquea el móvil y conéctalo al ordenador con un cable USB de datos. Abre **Open Wireless Debugging** desde la carpeta descomprimida.

6. Cuando aparezca **¿Permitir depuración USB?** en el móvil, revisa la huella RSA y comprueba que la solicitud sea del ordenador que acabas de conectar. Toca **Permitir** para autorizarlo.

   Si ya autorizaste ese ordenador, el móvil puede conectarse sin mostrar otra solicitud. Si no aparece en la aplicación o sigue pidiendo autorización, consulta los [problemas del ordenador o de la conexión USB](#computer-usb-problems).


- Si aún no conecta, [revisa la autorización USB y el estado del dispositivo](usb-debugging.md#connection-check).
- Si no aparece Depuración USB o está atenuada, consulta las [instrucciones del fabricante o sistema del móvil](device-debugging-restrictions.md#device-brands).

<a id="run-tool"></a>

## Activar la depuración inalámbrica desde un ordenador

1. Abre la aplicación desde la carpeta descomprimida: `Open Wireless Debugging.exe` en Windows, `Open Wireless Debugging.app` en macOS o `open-wireless-debugging` en Linux. Si el móvil necesita autorización, [permite la depuración USB](#prepare-phone).

   ![La aplicación muestra «Plug in your Android device» hasta que detecta una conexión USB.](../assets/tutorials/open-wireless-debugging/01-connect-via-usb.png)

   La aplicación muestra «Plug in your Android device» hasta que detecta una conexión USB.

2. Busca el móvil en **USB devices**. Espera a ver **Ready**, marca su casilla y haz clic en **Enable wireless debugging**. Si hay varios móviles conectados, selecciona solo el que quieras configurar.

   Si no aparece **Ready**, consulta los [problemas del ordenador o de la conexión USB](#computer-usb-problems).

   ![Marca la casilla del móvil y haz clic en Enable wireless debugging, en la esquina inferior derecha.](../assets/tutorials/open-wireless-debugging/02-device-ready.png)

   Marca la casilla del móvil y haz clic en Enable wireless debugging, en la esquina inferior derecha.

3. Mientras aparezca **Enabling…**, no desconectes el cable y espera a la confirmación.

   ![Enabling… indica que se está activando la depuración inalámbrica.](../assets/tutorials/open-wireless-debugging/03-enabling.png)

   Enabling… indica que se está activando la depuración inalámbrica.

4. Cuando aparezca el mensaje verde **Wireless debugging is on** junto al móvil, desconecta el cable. Algunas versiones muestran **Wireless debugging enabled**.

   Después usa adb toolbox para [conectar este móvil](#connect-own-phone) o [conectar otro móvil](#connect-another-phone).

   ![La dirección IP y el puerto del móvil aparecen debajo del mensaje verde.](../assets/tutorials/open-wireless-debugging/04-wireless-debugging-enabled.png)

   La dirección IP y el puerto del móvil aparecen debajo del mensaje verde.


<a id="connect-in-adb-toolbox"></a>

## Conectar el móvil en adb toolbox


<a id="connect-own-phone"></a>

### Conectar este móvil

1. Abre adb toolbox en el móvil que acabas de configurar. En **Dispositivos**, toca **Añadir nuevo dispositivo** y elige **Conexión local**.

2. Elige **Método universal** y toca **Continuar**. Si aparece **Guía para principiantes**, toca **Aceptar** y vuelve a la parte superior de la pantalla. Desactiva **Código de emparejamiento** (Pairing code).

3. Introduce `127.0.0.1` como dirección y `5555` como puerto de conexión y toca **Conectar**. Esta conexión al propio móvil no necesita Wi-Fi.


<a id="connect-another-phone"></a>

### Conectar otro móvil

1. Conecta ambos móviles a la misma red Wi-Fi.

2. Anota la IP del móvil de destino en la aplicación del ordenador. Si no aparece, búscala en los ajustes de Wi-Fi de ese móvil.

3. Abre adb toolbox en tu móvil. En **Dispositivos**, toca **Añadir nuevo dispositivo** y elige **Conexión remota**.

4. Elige **Método universal** y toca **Continuar**. Si aparece **Guía para principiantes**, toca **Aceptar** y vuelve a la parte superior de la pantalla. Desactiva **Código de emparejamiento** (Pairing code).

5. Introduce la IP que has anotado en **Dirección IP o dominio** (IP address or domain) y `5555` en **Puerto de conexión** (Connection port). Toca **Conectar** (Connect). La captura usa `192.0.2.10:5555` como ejemplo; introduce la IP real del móvil de destino.

   ![Introduce la IP del otro móvil y usa 5555 como puerto de conexión.](../assets/tutorials/open-wireless-debugging/phone-remote-connection.png)

   Introduce la IP del otro móvil y usa 5555 como puerto de conexión.


<a id="connection-check"></a>

## Comprobar la conexión

1. Vuelve a **Dispositivos** de adb toolbox y comprueba que el móvil aparezca como **Conectado**.

2. Toca el engranaje a la derecha del nombre del móvil y elige **Seleccionar este dispositivo**. Cuando aparezca **Dispositivo seleccionado**, abre Terminal.

3. Abre **Terminal**. En **Lista de dispositivos**, toca la tarjeta del terminal con el nombre de este dispositivo o cambia a su pestaña si ya está abierta. Introduce `pwd` y envíalo. Si muestra la ruta de una carpeta, aunque sea solo `/`, el terminal de ese dispositivo responde.

   Si el comando no devuelve nada, consulta [qué hacer si no funcionan los comandos ADB](FAQ.md#faq-command-not-working).


<a id="common-problems"></a>

## Problemas habituales


<a id="computer-usb-problems"></a>

### La aplicación no se abre o el móvil no aparece en la lista

#### El Mac no puede verificar al desarrollador de la aplicación

1. Intenta abrir la aplicación una vez. Después entra en **Ajustes del Sistema → Privacidad y seguridad**, haz clic en **Abrir igualmente** y confirma. Si tu Mac está gestionado por una empresa o un centro educativo, consulta al administrador.

- [Guía de Apple para abrir aplicaciones en Mac](https://support.apple.com/102445)

#### El móvil no aparece o pide autorización de depuración USB

1. Desbloquea el móvil y comprueba que **Depuración USB** esté activada. Si aparece **¿Permitir depuración USB?**, toca **Permitir**.
2. Si el móvil sigue sin aparecer, desconecta el cable y vuelve a conectarlo. Prueba otro cable de datos o puerto USB si es necesario.


#### Windows no detecta el móvil o Linux muestra un error de permisos USB

1. En Windows, instala el [controlador USB del fabricante del móvil](https://developer.android.com/studio/run/oem-usb). Windows en ARM necesita un controlador compatible con ARM64.
2. Para un error de permisos USB en Linux, sigue las [instrucciones de configuración USB de Android](https://developer.android.com/studio/run/device#setting-up) para dar a tu usuario del ordenador acceso al dispositivo USB.
3. Después de instalar el controlador o corregir los permisos, conecta de nuevo el cable USB y abre la aplicación.


#### La lista no deja de actualizarse o el móvil desaparece

1. Si tienes abiertas otras herramientas de depuración de móviles en el ordenador, ciérralas y vuelve a abrir Open Wireless Debugging. Si el móvil sigue desconectándose, comprueba si hay actualizaciones para esas herramientas.


<a id="samsung-older-adb-detection"></a>

#### Una versión antigua de ADB no detecta un móvil Samsung

1. Si la herramienta del ordenador incluye ADB, actualízala y vuelve a intentarlo. Si instalaste Google Platform-Tools por separado, actualiza a la versión 36.0.2 o posterior.

- [Notas de versión de Google Platform-Tools](https://developer.android.com/tools/releases/platform-tools#3602_sep_2025)

<a id="enable-problems"></a>

### No se puede activar la depuración inalámbrica

#### El botón de activación no está disponible

1. Si aparece **Enabling…**, espera a que termine. Si aún no puedes pulsar el botón, comprueba que hayas seleccionado un móvil con estado **Ready**.


#### La activación falla al pulsar Enable wireless debugging

1. Lee el error junto al dispositivo. Si muestra **Unauthorized**, busca la solicitud en el móvil y toca **Permitir**. Si se ha cortado la conexión, vuelve a conectar el cable USB.
2. Haz clic en **Retry** (Reintentar) junto al dispositivo. Si fallaron varios móviles, usa **Retry failed devices** (Reintentar con los dispositivos que han fallado) para volver a intentarlo con todos.
3. Si el móvil tiene Android 11 o posterior y **Depuración inalámbrica** en Ajustes, también puedes [emparejarlo desde el propio móvil](local-connection.md).


<a id="connection-problems"></a>

### La depuración está activada, pero la conexión falla o se corta

#### El ordenador indica que ha funcionado, pero adb toolbox no conecta

1. Para este móvil, revisa la dirección y el puerto en los [pasos de conexión local](#connect-own-phone). Comprueba que **Código de emparejamiento** esté desactivado.
2. Para otro móvil, compara su IP y puerto con los [pasos de conexión remota](#connect-another-phone). Conecta ambos a la misma red Wi-Fi. Las redes de invitados pueden bloquear la comunicación entre dispositivos.


<a id="after-restart"></a>

#### El móvil se ha reiniciado o ha cambiado de red Wi-Fi

1. Después de reiniciar, normalmente tendrás que conectar el móvil por USB y [volver a activar la depuración inalámbrica](#run-tool) desde la aplicación del ordenador.
2. Si solo has cambiado de red Wi-Fi, conecta ambos móviles a la misma red y usa la nueva IP del otro móvil con el mismo puerto. Si el puerto fijo sigue activo, no necesitas el ordenador para volver a conectar.


<a id="device-debugging-restrictions"></a>

### Dispositivos especiales

<a id="chromebook-144-develop-android-apps-missing"></a>

#### No aparece «Desarrollar aplicaciones Android» después de actualizar Chromebook

1. Busca actualizaciones en **Configuración → Información de ChromeOS**. Después busca **Desarrollar aplicaciones Android** en los ajustes del entorno de desarrollo Linux.


<a id="managed-chromebook-adb"></a>

#### No se puede activar ADB en un Chromebook gestionado por un centro educativo o una empresa

1. Si una empresa o un centro educativo gestiona tu Chromebook, pregunta al administrador si se puede activar la depuración ADB.

- [Restricciones de depuración ADB de ChromeOS](https://developers.google.com/chromeos/app-development/develop/deploying-apps#enable-adb-debug)

<a id="chromebook-usb-debugging-port"></a>

#### Otro ordenador no detecta el Chromebook por USB

1. Consulta la lista de modelos compatibles para saber si el Chromebook admite depuración USB y qué puerto debes usar. Para conectar por red, sigue los pasos de depuración por red de ChromeOS.

- [Modelos y puertos de depuración USB de Chromium](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-adb-debugging-over-usb/)
- [Guía de depuración por red de ChromeOS](https://developers.google.com/chromeos/app-development/develop/deploying-apps#connect-to-adb-over-a-network)

<a id="waydroid-default-bridge-adb"></a>

#### El ordenador conecta con Waydroid, pero el móvil no

1. Con la red predeterminada de Waydroid, el móvil no puede acceder directamente a la IP que muestra Waydroid. Sigue los [pasos oficiales de conexión](https://docs.waydro.id/faq/using-adb-with-waydroid) en el ordenador Linux donde se ejecuta Waydroid.

- [Guía oficial de conexión ADB de Waydroid](https://docs.waydro.id/faq/using-adb-with-waydroid)

- Si no encuentras el interruptor de depuración o no puedes conectar mediante un código de emparejamiento, busca tu modelo en [problemas de conexión y permisos ADB](device-debugging-restrictions.md).
- Si el dispositivo ya está conectado pero un comando muestra un error de permisos insuficientes, consulta [qué comprobar cuando aparece Permission denied](FAQ.md#faq-permission-denied).
