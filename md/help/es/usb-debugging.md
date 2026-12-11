<a id="tutorial-usb-debugging"></a>

# Activar la depuración USB en Android

Busca el número de compilación y las opciones para desarrolladores del móvil Android, activa la depuración USB y autoriza al ordenador. Incluye capturas completas y pasos para cuando el móvil no está autorizado o el ordenador no lo detecta.

[README](../../../README.md) · [Centro de ayuda](README.md) · [Preguntas frecuentes](FAQ.md) · [Guías](tutorials.md) · [Languages](../README.md)

## Índice de la guía

- [Antes de empezar](#preparation-title)
- [Activar las opciones para desarrolladores](#enable-developer-options)
- [Activar la depuración USB](#turn-on-usb-debugging)
- [Conectar y autorizar el ordenador](#authorize-computer)
- [Comprobar la conexión USB](#connection-check)
- [Resolver problemas de depuración USB](#troubleshoot-usb-debugging)

Para usar ADB desde un ordenador con un móvil Android, activa primero la depuración USB en el móvil y permite que ese ordenador se conecte.

<a id="preparation-title"></a>

## Antes de empezar

- Un cable USB que permita transferir datos.
- Un móvil Android y un ordenador de confianza.

<a id="enable-developer-options"></a>

## Activar las opciones para desarrolladores

1. Abre **Ajustes → Información del teléfono** y busca **Número de compilación (Build number)**. En Samsung Galaxy suele estar en **Acerca del teléfono → Información de software → Número de compilación**. Si no lo encuentras, busca **Número de compilación** en Ajustes.

   ![Número de compilación (Build number) está en la parte inferior de Información del teléfono.](../assets/tutorials/t2.webp)

   Número de compilación (Build number) está en la parte inferior de Información del teléfono.

2. Toca **Número de compilación** siete veces. Introduce el PIN o la contraseña de bloqueo si lo solicita. Cuando Android confirme que eres desarrollador, vuelve a Ajustes.


- La [guía de opciones para desarrolladores de Android](https://developer.android.com/studio/debug/dev-options) indica dónde está el número de compilación en otros dispositivos.

<a id="turn-on-usb-debugging"></a>

## Activar la depuración USB

1. Vuelve a **Ajustes** y abre **Opciones para desarrolladores (Developer options)**. Suelen estar dentro de **Sistema**; también puedes buscarlas directamente en Ajustes.

   ![En Sistema, abre Opciones para desarrolladores (Developer options).](../assets/tutorials/t3.webp)

   En Sistema, abre Opciones para desarrolladores (Developer options).

2. Desplázate hacia abajo hasta **Depuración** y activa **Depuración USB (USB debugging)**. Toca **Aceptar** si Android pide confirmación.

   ![Depuración USB (USB debugging) activada en Opciones para desarrolladores.](../assets/tutorials/open-wireless-debugging/phone-usb-debugging.png)

   Depuración USB (USB debugging) activada en Opciones para desarrolladores.


<a id="authorize-computer"></a>

## Conectar y autorizar el ordenador

1. Desbloquea el móvil y conéctalo al ordenador con un cable USB de datos. En el ordenador, abre **Open Wireless Debugging** o ejecuta `adb devices` si ya tienes ADB instalado.

2. Cuando aparezca **¿Permitir depuración USB?** en el móvil, comprueba que la solicitud corresponda al ordenador que acabas de conectar y toca **Permitir**. La solicitud incluye la huella RSA del ordenador.


<a id="connection-check"></a>

## Comprobar la conexión USB

1. En Open Wireless Debugging, busca el móvil en **USB devices**. El estado **Ready** confirma la conexión USB. Después puedes [abrir el puerto ADB 5555 desde el ordenador](open-wireless-debugging.md#run-tool).

2. Si tienes Android Platform Tools instalado, ejecuta `adb devices`. Si no se encuentra el comando, abre un terminal en la carpeta de Platform Tools. Ejecuta `.\adb.exe devices` en Windows PowerShell o `./adb devices` en macOS o Linux. Si junto al número de serie del móvil aparece `device`, la conexión funciona. La [documentación oficial de ADB](https://developer.android.com/tools/adb) explica los estados de la lista de dispositivos.


<a id="troubleshoot-usb-debugging"></a>

## Resolver problemas de depuración USB


- **El interruptor no aparece o está atenuado.** Comprueba que las opciones para desarrolladores estén activadas y revisa los [ajustes del fabricante o sistema](device-debugging-restrictions.md#device-brands).
- **No aparece la solicitud de autorización.** Desbloquea el móvil, abre la aplicación del ordenador y vuelve a conectar el cable. Si aparece **Ready** o `device`, puedes continuar.
- **ADB muestra `unauthorized`.** Revisa la solicitud de autorización en el móvil y toca **Permitir**. Si sigue sin autorización, toca **Revocar autorizaciones de depuración USB** en las opciones para desarrolladores. Esto borra las autorizaciones de todos los ordenadores. Vuelve a conectar el móvil y toca **Permitir** otra vez.
- **El ordenador no detecta el móvil.** Prueba otro cable USB de datos o conéctalo directamente a otro puerto USB. Si sigue sin aparecer, revisa los [controladores y permisos USB](open-wireless-debugging.md#computer-usb-problems).
