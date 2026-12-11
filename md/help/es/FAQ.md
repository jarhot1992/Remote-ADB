<a id="faq"></a>

# Preguntas frecuentes

[README](../../../README.md) · [Centro de ayuda](README.md) · [Guías](tutorials.md) · [Languages](../README.md)

## Categorías de preguntas

- [Conexión y emparejamiento](#faq-group-connection-and-pairing)
- [Problemas de conexión](#faq-group-connection-troubleshooting)
- [Problemas de la aplicación y las herramientas](#faq-group-app-and-tool-troubleshooting)
- [Comandos y permisos](#faq-group-commands-and-permissions)
- [Recuperación de datos](#faq-group-data-recovery)
- [Uso de las funciones y aprendizaje](#faq-group-features-and-learning)
- [Privacidad y seguridad](#faq-group-privacy-and-security)

[Restricciones de depuración según el dispositivo](device-debugging-restrictions.md)

Busca los pasos para resolver un problema de depuración por el modelo Android o el mensaje que aparece. Incluye qué hacer si no encuentras la depuración USB o inalámbrica, si el dispositivo está emparejado pero no conecta, si se desconecta o si faltan permisos.

<a id="faq-group-connection-and-pairing"></a>

## Conexión y emparejamiento

<a id="faq-connection-methods"></a>

### ¿Qué dispositivo quieres conectar?

En adb toolbox, abre **Dispositivos → Añadir nuevo dispositivo**. Elige **Conexión local** para conectar el móvil donde ejecutas adb toolbox, o **Conexión remota** para otro dispositivo. Si vas a configurar la depuración inalámbrica desde un ordenador, prepara un ordenador y un cable USB de datos.

#### Conectar este móvil · Conexión local

Abre adb toolbox, toca **Añadir nuevo dispositivo** y elige **Conexión local**.

[Conectar este móvil](local-connection.md#section-1)

##### Shizuku · Recomendado

Puedes usarlo sin ordenador en un móvil con Android 11 o posterior que tenga **Depuración inalámbrica**. Abre la ventana de emparejamiento y despliega el panel de notificaciones para introducir el código.

[Vídeo de emparejamiento en este móvil](https://youtube.com/shorts/5k7PbHxuu_8)

##### Método universal

Introduce la dirección y el puerto de este móvil. Para emparejarlo manualmente, usa la pantalla dividida y mantén abierta la ventana del código de emparejamiento.

[Vídeo de conexión local con el método universal](https://youtube.com/shorts/ePioznkFEVg)

##### Método de terminal

Ejecuta un comando ADB en el terminal de adb toolbox para conectarte a este móvil.

[Vídeo de conexión local desde el terminal](https://youtube.com/shorts/PPmwlESYqkw)

#### Conectar otro dispositivo · Conexión remota

Conecta tu móvil y el otro móvil, tableta o Android TV a la misma red Wi-Fi. Si vas a conectar una pantalla Android de coche que admita depuración por red, sigue la guía para conectarla a la zona Wi-Fi del móvil.

[Conectar otro móvil o tableta](remote-connection.md#section-1)

[Conectar un Android TV o TV box](android-tv.md#section-1)

[Conectar una pantalla Android de coche](automotive.md#section-1)

##### Método universal · Recomendado

Introduce la dirección y el puerto de conexión del otro dispositivo. Si necesita emparejamiento, introduce también el puerto y el código de emparejamiento.

[Vídeo de conexión remota con el método universal](https://youtube.com/shorts/zF-EuqXL35c)

##### Método de terminal

Ejecuta un comando ADB en el terminal de adb toolbox para conectarte al otro dispositivo.

[Vídeo de conexión remota desde el terminal](https://youtube.com/shorts/07cEMJ6YHII)

#### Activar la depuración inalámbrica desde un ordenador

Puedes configurar la conexión desde un ordenador en móviles con Android 5.0 o posterior, incluido Android 11 y versiones posteriores. El móvil debe admitir ADB y permitir activar la depuración USB. Activa **Depuración USB**, conecta el móvil al ordenador con un cable USB de datos y toca **Permitir** si aparece la solicitud. Cuando el ordenador indique que la depuración inalámbrica está activada, desconecta el cable y conéctate con el **Método universal** de adb toolbox. Para conectar un móvil con Android 5 o 6, usa adb toolbox en otro móvil con Android 7.0 o posterior.

[Activar la depuración inalámbrica desde un ordenador](open-wireless-debugging.md#download)

En la **Depuración inalámbrica** de Android, la pantalla principal muestra la dirección IP y el **Puerto de conexión**. Abre **Vincular dispositivo con código de vinculación** para consultar el **Puerto de emparejamiento** y el código. Rellena por separado los datos de emparejamiento y de conexión. No introduzcas el puerto de emparejamiento en Puerto de conexión.

**No aparece Depuración inalámbrica.** Búscala en **Opciones para desarrolladores**. Si el móvil no tiene ese interruptor, prueba a configurarla desde un ordenador. En un televisor, consulta la guía de Android TV para comprobar si admite depuración por red.

**Está emparejado, pero no se conecta.** Si usas la depuración inalámbrica de Android, comprueba que siga activada y consulta el puerto de conexión actual en su pantalla principal. Para conectar dos dispositivos, usa la misma red Wi-Fi. Si la red de invitados bloquea la comunicación entre dispositivos, prueba con la red principal.

<a id="faq-connection-setup"></a>

### ¿Qué necesito para conectar un dispositivo?

Busca **Depuración inalámbrica** en el dispositivo que quieres conectar. Para otro móvil, tableta o televisor, conecta ambos a la misma red Wi-Fi. Si vas a conectar la pantalla del coche a través de la zona Wi-Fi del móvil, sigue la guía de conexión para ese dispositivo.

**Emparejar sin ordenador.** Necesitas un móvil con Android 11 o posterior que tenga **Depuración inalámbrica**. Conéctalo a Wi-Fi antes de activarla.

Para este móvil, consulta [cómo activar la depuración inalámbrica](local-connection.md#section-1).

Para otro móvil o tableta, consulta [cómo configurar la depuración en ese dispositivo](remote-connection.md#section-1).

**Configurar desde un ordenador.** Necesitas un ordenador y un cable USB que permita transferir datos. Puedes probar este método en móviles que admitan ADB y tengan Android 5.0 o posterior.

Sigue los [pasos de depuración USB](open-wireless-debugging.md#prepare-phone) para conectar el móvil al ordenador y autorizar la depuración. Activa la depuración inalámbrica en la aplicación del ordenador. Cuando se haya activado, [introduce la dirección y el puerto en adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**Televisor o pantalla de coche.** Comprueba que admita ADB y sigue su guía. Tener un interruptor de **Depuración USB** no garantiza que acepte conexiones por red.

[Conectar un Android TV](android-tv.md#section-1)

[Conectar una pantalla Android de coche](automotive.md)

<a id="faq-local-connection"></a>

### ¿Cómo conecto este móvil?

Si tu móvil admite ADB, puedes usar un ordenador para abrir el puerto fijo 5555 y conectarte sin introducir un código de emparejamiento. Funciona en Android 5.0 o posterior, incluido Android 11 y versiones posteriores. Si el móvil tiene **Depuración inalámbrica**, también puedes emparejarlo directamente en él.

#### Sin ordenador: si el móvil admite depuración inalámbrica

1. Abre **Dispositivos** en adb toolbox y toca **Añadir nuevo dispositivo**.
2. Elige **Conexión local → Shizuku** y toca **Continuar**.

Sigue la [guía para conectar este móvil](local-connection.md) para activar la depuración, autorizar la conexión e introducir el código de emparejamiento.

**Configurar desde un ordenador.** Sigue primero la [guía de configuración desde un ordenador](open-wireless-debugging.md#download). Cuando se active la depuración inalámbrica, en Android 7.0 o posterior puedes seguir los [pasos de conexión local](open-wireless-debugging.md#connect-own-phone). Para un móvil con Android 5 o 6, [conéctate de forma remota](open-wireless-debugging.md#connect-another-phone) desde otro móvil.

Si el móvil está emparejado pero no se conecta, comprueba si debajo de su nombre en **Dispositivos** aparece **Modo de emparejamiento** o **Modo inalámbrico TCP/IP**. Sigue los [pasos para volver a conectar este móvil](local-connection.md#connection-check).

<a id="faq-local-connection-without-computer"></a>

### ¿Puedo conectar este móvil sin ordenador?

Sí, si tiene Android 11 o posterior y **Depuración inalámbrica**.

1. Conecta el móvil a Wi-Fi.
2. Sigue los [pasos de emparejamiento de este móvil](local-connection.md).

En Android 10 o anterior, o si no aparece **Depuración inalámbrica**, normalmente necesitarás un ordenador para la configuración inicial. Sigue los [pasos de configuración desde un ordenador](open-wireless-debugging.md#prepare-phone). Cuando el ordenador confirme que la depuración está activada, desconecta el cable y conéctate desde adb toolbox.

Si el puerto fijo 5555 sigue activo, [introduce la dirección y el puerto en adb toolbox](open-wireless-debugging.md#connect-own-phone) para volver a conectarte. Normalmente tendrás que abrir de nuevo el puerto fijo después de reiniciar el móvil.

<a id="faq-wireless-pairing-code"></a>

### ¿Dónde encuentro el código de emparejamiento inalámbrico y cómo lo introduzco?

En el dispositivo que quieres conectar, abre **Opciones para desarrolladores → Depuración inalámbrica → Vincular dispositivo con código de vinculación** para ver el código de seis dígitos. Para emparejar este móvil con **Shizuku**, despliega el panel de notificaciones, expande **Emparejamiento inalámbrico** y toca **Introducir código de emparejamiento**. Para otro móvil o tableta, deja el código en pantalla e introdúcelo en adb toolbox desde tu móvil.

Si el ordenador ya confirmó que la depuración inalámbrica está activada, desactiva **Código de emparejamiento** en adb toolbox. Introduce la dirección y el puerto siguiendo los [pasos de conexión](open-wireless-debugging.md#connect-in-adb-toolbox).

[Introducir el código desde las notificaciones](local-connection.md#section-2)

Para otro móvil o tableta, [introduce los datos de emparejamiento manualmente](remote-connection.md#section-2).

Para conectar este móvil manualmente, abre Ajustes y adb toolbox en pantalla dividida. Si no puedes dividir la pantalla, usa la notificación para emparejarlo.

Para conectar otro móvil, deja el código de emparejamiento visible en él e introduce los datos desde tu móvil. No necesitas dividir la pantalla.

#### Conectar este móvil en pantalla dividida

1. En adb toolbox, elige **Conexión local → Método universal** y toca **Continuar**.
2. Activa **Código de emparejamiento** y desactiva **Habilitar TCP/IP 5555 (recomendado)**. Esta vez usa el puerto de conexión de la pantalla de depuración inalámbrica.
3. Abre Ajustes y adb toolbox en pantalla dividida para que ambos sigan visibles.
4. En la pantalla principal de **Depuración inalámbrica** del móvil, anota la dirección IP y el puerto de conexión.
5. Abre la ventana del código de emparejamiento, anota el puerto y el código de emparejamiento y déjala abierta.
6. En adb toolbox, en la pantalla dividida, introduce la dirección IP, el puerto de conexión, el puerto de emparejamiento y el código. Mantén abierta la ventana del código en Ajustes.
7. Toca **Emparejar** y espera a que aparezca **Dispositivo emparejado. Ya puedes conectarte.** Después toca **Conectar**.

Al volver a abrir la pantalla de emparejamiento, el código y el puerto pueden cambiar. Usa los valores de la pantalla que tienes abierta.

<a id="faq-wireless-pairing-port"></a>

### ¿Qué puerto debo introducir en el emparejamiento inalámbrico?

En **Puerto de conexión** de adb toolbox, introduce el número que aparece después de los dos puntos en la pantalla principal de **Depuración inalámbrica**. En **Puerto de emparejamiento**, usa el número que aparece después de los dos puntos en **Vincular dispositivo con código de vinculación**.

El puerto de conexión puede cambiar al desactivar y activar la depuración inalámbrica. Para volver a conectarte, usa el puerto que aparezca en la pantalla principal en ese momento.

**Puerto fijo 5555.** Si ya está abierto, introduce `5555` en **Puerto de conexión** y desactiva **Código de emparejamiento**. Consulta el [ejemplo de dirección](open-wireless-debugging.md#connect-in-adb-toolbox). No necesitas rellenar el puerto ni el código de emparejamiento.

Para otro móvil o tableta, consulta el [ejemplo de datos de emparejamiento](remote-connection.md#section-2).

<a id="faq-group-connection-troubleshooting"></a>

## Problemas de conexión

<a id="faq-connection-troubleshooting"></a>

### ¿Qué hago si el dispositivo está emparejado pero no conecta, o el ordenador no detecta el móvil?

Si el dispositivo está emparejado pero no se conecta, abre su pantalla principal de **Depuración inalámbrica**. Introduce la dirección IP y el puerto de conexión actuales en adb toolbox y toca **Conectar**. Solo tienes que emparejarlo de nuevo si el emparejamiento anterior ya no es válido.

**El ordenador no detecta el móvil por USB.** Desbloquea el móvil, activa **Depuración USB** y toca **Permitir** si aparece la solicitud. Vuelve a conectarlo con un cable USB de datos. Si sigue sin aparecer, revisa el [cable, el controlador y los permisos USB](open-wireless-debugging.md#computer-usb-problems).

#### Sigue sin conectarse

1. Si usas la depuración inalámbrica de Android, comprueba que siga activada. Si usas el puerto fijo 5555, normalmente tendrás que abrirlo de nuevo después de reiniciar el móvil.
2. Para otro móvil, tableta o televisor, conecta ambos dispositivos a la misma red Wi-Fi. Cambia de red si la Wi-Fi de invitados bloquea la comunicación entre dispositivos.
3. Con la depuración inalámbrica de Android, comprueba la dirección IP y el puerto de conexión en la pantalla principal de **Depuración inalámbrica** del dispositivo que quieres conectar. Si usas el puerto fijo 5555, sigue los [pasos de conexión por puerto fijo](open-wireless-debugging.md#connect-in-adb-toolbox) para comprobar la dirección y el puerto.

**Configurar desde un ordenador.** En móviles que admitan ADB y tengan Android 5.0 o posterior, incluido Android 11 y versiones posteriores, puedes [activar la depuración inalámbrica desde un ordenador](open-wireless-debugging.md#prepare-phone).

**El ordenador indica que la depuración está activada.** Puedes omitir el emparejamiento. Comprueba el tipo de conexión, la dirección IP y el puerto siguiendo los [pasos de adb toolbox](open-wireless-debugging.md#connect-in-adb-toolbox).

**El interruptor se desactiva o la depuración USB deja de funcionar en el modo de solo carga.** Revisa los [ajustes de depuración USB de tu modelo](device-debugging-restrictions.md#usb-debugging).

Si necesitas emparejarlo de nuevo, sigue los pasos para tu dispositivo.

Para este móvil, [emparéjalo desde la notificación](local-connection.md#section-2).

Para otro móvil o tableta, [emparéjalo manualmente](remote-connection.md#section-2).

Si este móvil está emparejado pero sigue sin conectar, sigue los [pasos para volver a conectarlo](local-connection.md#connection-check).

#### El dispositivo se conecta, pero una herramienta muestra un error

1. En **Dispositivos** de adb toolbox, toca el engranaje situado a la derecha del dispositivo y elige **Desconectar**.
2. Vuelve a conectar el dispositivo, abre el menú del engranaje de la derecha y elige **Seleccionar este dispositivo**.
3. Vuelve a abrir la herramienta que mostró el error.

Si el error se repite, busca actualizaciones donde descargaste la aplicación y vuelve a abrirla. Si la instalaste desde Google Play, consulta la [página de adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

Al desinstalar la aplicación podrías perder sus datos. Antes de reinstalarla, guarda los archivos y ajustes que necesites y comprueba que puedas volver a descargarla desde la misma fuente.

<a id="faq-unauthorized-device"></a>

### ¿Qué hago si ADB muestra `unauthorized`?

Si ADB muestra `unauthorized` o menciona `$ADB_VENDOR_KEYS`, normalmente el móvil no ha autorizado la conexión ADB. Para depuración por USB o puerto fijo, desbloquea el móvil y toca **Permitir** cuando lo solicite. Si lo emparejaste con un código, elimina el emparejamiento anterior en ese móvil y vuelve a emparejarlo.

1. Desbloquea el móvil que quieres conectar. Si está conectado por USB, abre **Open Wireless Debugging** en el ordenador. Si usas un puerto fijo, toca **Conectar** en adb toolbox.
2. Toca **Permitir** cuando el móvil solicite autorización para depurar. Tras autorizar un dispositivo conectado por un puerto fijo, comprueba que aparezca como **Conectado** en **Dispositivos** de adb toolbox.

Si sigue apareciendo «Unauthorized» tras el emparejamiento inalámbrico, abre **Depuración inalámbrica** en el móvil de destino, elimina el emparejamiento de adb toolbox y vuelve a emparejarlo.

Para este móvil, [emparéjalo desde la notificación](local-connection.md#section-2).

Para otro móvil o tableta, [emparéjalo manualmente](remote-connection.md#section-2).

Si sigue apareciendo como no autorizado, puedes restablecer la clave ADB en adb toolbox. Al volver a conectar otros dispositivos que ya habían autorizado esta aplicación, puede que tengas que emparejarlos de nuevo o permitir la conexión otra vez.

#### Restablecer la clave ADB

1. En los ajustes de adb toolbox, toca **Restablecer clave ADB**.
2. Vuelve a emparejarlo o autoriza la conexión en el móvil cuando lo solicite.

<a id="faq-pairing-client-error"></a>

### ¿Qué hago si no se inicia el cliente de emparejamiento?

Cuando aparezca este mensaje, activa **Depuración inalámbrica** en el móvil que quieres conectar, abre la ventana del código de emparejamiento y déjala abierta.

1. Para otro móvil, conecta ambos a la misma red Wi-Fi.
2. En el móvil de destino, desactiva y activa **Depuración inalámbrica** y toca **Vincular dispositivo con código de vinculación**.
3. Mantén la pantalla abierta y vuelve a intentarlo con el puerto y el código de emparejamiento que muestra ahora.

#### No aparece la notificación de emparejamiento en este móvil

1. Permite las notificaciones de adb toolbox en los ajustes de Android.
2. Vuelve a la guía de conexión de la aplicación y toca **Conectar**.

También puedes elegir **Método universal** e [introducir los datos de emparejamiento manualmente](#faq-wireless-pairing-code).

Si el emparejamiento sigue fallando, busca actualizaciones donde descargaste la aplicación, vuelve a abrirla e inténtalo de nuevo. Si la instalaste desde Google Play, consulta la [página de adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). [Guía de emparejamiento inalámbrico de Android](https://developer.android.com/tools/adb#wireless)

Para este móvil, [emparéjalo desde la notificación](local-connection.md#section-2).

Para otro móvil o tableta, [empareja el otro dispositivo manualmente](remote-connection.md#section-2).

Si el código falla nada más introducirlo o la búsqueda del servicio de emparejamiento no termina, sigue los [pasos para resolver problemas de emparejamiento inalámbrico](device-debugging-restrictions.md#wireless-pairing).

Si tienes un ordenador, en móviles con Android 5.0 o posterior también puedes [activar la depuración inalámbrica con un ordenador](open-wireless-debugging.md#prepare-phone). Se activa por USB. Cuando se haya activado, vuelve a adb toolbox para conectarte sin seguir intentando el emparejamiento inalámbrico.

<a id="faq-adb-server"></a>

### ¿Qué hago si el servicio ADB no se inicia o deja de responder?

1. En adb toolbox, abre **Dispositivos** y toca **Reiniciar** en la tarjeta **Servicio ADB**.
2. Espera a que el servicio muestre **En ejecución** y conecta el dispositivo.
3. Toca el engranaje a la derecha del dispositivo y elige **Seleccionar este dispositivo**.
4. Cambia el **Puerto de servicio ADB** en los ajustes solo si el error indica que el puerto ya está en uso.

El **Puerto de servicio ADB** corresponde al servicio que se ejecuta en el móvil donde has abierto adb toolbox.

Para conectar un móvil o televisor, introduce el puerto de conexión que aparece en ese dispositivo.

<a id="faq-unstable-connection"></a>

### ¿Qué hago si la conexión ADB es inestable?

#### Depuración inalámbrica de Android

1. Comprueba que el móvil siga conectado a Wi-Fi y que **Depuración inalámbrica** esté activada.
2. Después de cambiar de red o volver a activar la depuración inalámbrica, consulta la dirección IP y el puerto de conexión en su pantalla principal. Actualiza los datos en adb toolbox.

**Si ya has abierto el puerto fijo 5555**, sigue usando `127.0.0.1:5555` para este móvil. Para otro móvil, consulta su nueva dirección IP tras cambiar de red y conserva el puerto `5555`.

#### La conexión solo se corta al bloquear la pantalla o dejar la aplicación en segundo plano

1. En los ajustes de adb toolbox, toca **Ignorar optimización de batería** para permitir que funcione en segundo plano.
2. Si el móvil tiene otro ajuste para las aplicaciones en segundo plano, permite también allí la ejecución de adb toolbox y vuelve a conectarte.

Si conectas este móvil con TCP/IP 5555 activo, puedes desactivar Wi-Fi. Consulta [cómo usar un puerto fijo en este móvil](local-connection.md#tcpip-on-pairing).

Normalmente tendrás que abrir de nuevo el puerto fijo después de reiniciar el móvil. Si lo configuraste con un ordenador, sigue los [pasos para volver a activar la depuración](open-wireless-debugging.md#after-restart). Si lo activaste durante el emparejamiento desde una notificación, sigue los [pasos para volver a conectar este móvil](local-connection.md#tcpip-reconnect).

<a id="faq-slow-connection"></a>

### ¿Qué hago si la conexión no avanza o un comando no responde?

#### La aplicación se queda en «Conectando»

1. Si emparejaste con un código, comprueba que **Depuración inalámbrica** esté activada y revisa la dirección IP y el puerto de conexión en su pantalla principal. Si usas un puerto fijo, comprueba que siga activo. Normalmente tendrás que abrirlo de nuevo después de reiniciar.
2. Para conectar otro móvil, comprueba que ambos estén en la misma red Wi-Fi y vuelve a intentar la conexión.

#### El dispositivo está conectado, pero un comando no devuelve nada

1. Abre **Terminal** y elige una sesión donde no se esté ejecutando otro comando.
2. Introduce `pwd` para ver la carpeta actual.

Si `pwd` muestra la ruta de una carpeta, la conexión funciona. Puede que el comando anterior siga procesando archivos o datos.

Si `pwd` no devuelve nada, sigue los [pasos para volver a conectar y probar un comando](#faq-command-not-working) y vuelve a intentarlo.

Los comandos que buscan muchos archivos o generan mucha salida pueden tardar. Los registros en tiempo real, por ejemplo, siguen ejecutándose hasta que los detienes.

<a id="faq-multiple-devices"></a>

### ¿Cómo elijo entre varios dispositivos o emuladores?

Abre **Dispositivos** y toca **Seleccionar este dispositivo** junto al móvil, televisor o emulador que quieras usar. Cuando aparezca **Dispositivo seleccionado**, vuelve a las herramientas o al terminal para continuar.

1. Abre **Dispositivos** en adb toolbox. Si no aparece el dispositivo, toca **Actualizar lista de dispositivos**.
2. Busca el dispositivo, toca el engranaje de la derecha y elige **Seleccionar este dispositivo**.
3. Cuando aparezca **Dispositivo seleccionado**, vuelve al terminal e introduce el comando.

Si introduces comandos ADB directamente, por ejemplo en el terminal de un ordenador, usa el número de serie para indicar a qué dispositivo van dirigidos.

[Ejemplos de selección de dispositivos](#r7-adb-设备选择命令) · [Documentación ADB de Android](https://developer.android.com/tools/adb)

<a id="r7-adb-设备选择命令"></a>

#### Comandos ADB para seleccionar un dispositivo

Si solo necesitas activar TCP/IP 5555, abre [Open Wireless Debugging](open-wireless-debugging.md), selecciona el móvil y haz clic en **Enable wireless debugging**. No necesitas instalar ADB por separado. Los ejemplos siguientes muestran cómo seleccionar un dispositivo manualmente.

Ejecuta estos comandos en el ordenador. Si no tienes ADB, descarga el paquete para tu ordenador desde la [página oficial de Platform-Tools](https://developer.android.com/tools/releases/platform-tools) y descomprímelo.

Abre un terminal en la carpeta `platform-tools` descomprimida.

En Windows PowerShell, sustituye `adb` al principio de cada comando por `.\adb`. En macOS o Linux, usa `./adb`. Deja el resto del comando como aparece.

1. Introduce este comando para ver la lista de dispositivos.

   ```sh
   adb devices
   ```

   Este ejemplo muestra un móvil, un televisor y un emulador. Usa el número de serie que aparezca en tu ordenador.

   ```text
   List of devices attached
   R58N123ABCD           device
   192.168.1.50:5555     device
   emulator-5554        device
   ```

2. Busca el dispositivo y copia su identificador de la primera columna. La segunda muestra `device` cuando está conectado. En este ejemplo:

   `R58N123ABCD` es un móvil conectado por USB.

   `192.168.1.50:5555` es un televisor conectado por Wi-Fi.

   `emulator-5554` es un emulador Android del ordenador.

   Usa el identificador y el puerto de tu propia lista de dispositivos.

3. Los siguientes ejemplos son para un móvil y un televisor. Antes de ejecutar cada comando, sustituye el identificador que sigue a `-s` por el que has copiado.

   Consultar la versión de Android del móvil

   ```sh
   adb -s R58N123ABCD shell getprop ro.build.version.release
   ```

   Consultar la versión de Android del televisor

   ```sh
   adb -s 192.168.1.50:5555 shell getprop ro.build.version.release
   ```

4. Lee el número de versión que devuelve el comando.

   Ejemplo de salida (no tienes que introducirlo):

   ```text
   14
   ```

   Aquí, `14` indica que el dispositivo seleccionado tiene Android 14. Tu dispositivo puede mostrar otra versión.

La opción `-s` selecciona el dispositivo solo para ese comando. Incluye `-s DEVICE_ID` en cada comando posterior.

Si aparece `unauthorized` en la lista, la conexión aún no está autorizada. Consulta [cómo autorizar el dispositivo](#faq-unauthorized-device).

Si aparece `offline` en la lista, la conexión no funciona correctamente. Consulta los [problemas de conexión](#faq-connection-troubleshooting) y vuelve a conectarte.

<a id="faq-group-app-and-tool-troubleshooting"></a>

## Problemas de la aplicación y las herramientas

<a id="faq-app-not-working"></a>

### ¿Por qué adb toolbox no se abre o no funciona?

#### La aplicación no se abre o se cierra inesperadamente

1. Busca actualizaciones donde descargaste la aplicación. Si la instalaste desde Google Play, abre la [página de adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).
2. Vuelve a abrir la aplicación.

Si actualizarla no soluciona el problema, prueba a reinstalarla. Al desinstalarla podrías perder los datos de la aplicación. Guarda primero los archivos y ajustes que necesites y comprueba que puedas descargarla de nuevo desde la misma fuente.

#### La aplicación se abre, pero una herramienta no funciona

1. Abre **Dispositivos** y comprueba que el dispositivo que quieres usar aparezca como **Conectado**.
2. Si no está conectado, revisa los ajustes de depuración, la dirección IP y el puerto con la [lista de comprobaciones de conexión](#faq-connection-setup).
3. Toca el engranaje a la derecha del dispositivo y elige **Seleccionar este dispositivo**.
4. Si solo falla una herramienta, consulta [qué hacer cuando una herramienta muestra un error](#faq-tool-errors).

<a id="faq-toolbox-initialization"></a>

### ¿Por qué no se abren las herramientas si el dispositivo aparece como «Conectado»?

En **Dispositivos**, abre el menú del engranaje del móvil o televisor conectado y elige **Seleccionar este dispositivo**. Cuando aparezca **Dispositivo seleccionado**, abre la herramienta. Si sigue sin abrirse, vuelve a conectar el dispositivo e inténtalo otra vez.

1. En **Dispositivos** de adb toolbox, toca el engranaje situado a la derecha del dispositivo y elige **Desconectar**.
2. Vuelve a conectar el dispositivo y elige **Seleccionar este dispositivo** en el menú del engranaje de la derecha.
3. Vuelve a abrir la herramienta.

Si los comandos del terminal funcionan y solo falla una herramienta, consulta [qué hacer cuando una herramienta muestra un error](#faq-tool-errors).

Algunas herramientas necesitan acceder a la información del dispositivo o a funciones del sistema. Estar conectado no concede permisos para todas las operaciones.

Si aparece un error de permisos ADB, búscalo en la [guía de permisos de depuración](device-debugging-restrictions.md#adb-permissions). Sigue los pasos correspondientes al error. El sistema seguirá restringiendo algunas operaciones.

<a id="faq-tool-errors"></a>

### ¿Qué hago si una herramienta muestra un error?

1. En **Dispositivos** de adb toolbox, busca el dispositivo que quieres usar y comprueba que aparezca como **Conectado**.
2. Toca el engranaje de la derecha y elige **Seleccionar este dispositivo**.
3. Abre de nuevo la herramienta y repite la operación. Copia el error completo o haz una captura de pantalla.
4. Si el error se repite, anota el modelo del móvil, la versión de Android y la versión de la aplicación. Indica qué botones tocaste antes del error e incluye el mensaje completo en el informe.
5. Antes de compartir una captura, oculta los códigos de emparejamiento y otros datos privados.
6. Envía el informe desde **Sugerencias y comentarios** de la aplicación o por correo a `support@nextaix.com`.

<a id="faq-app-info-redirect"></a>

### ¿Por qué se abre continuamente «Información de la aplicación» de Android?

Busca actualizaciones donde descargaste la aplicación y vuelve a abrirla. Si la instalaste desde Google Play, consulta la [página de adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

#### Se abre la información de la aplicación al abrir un archivo o guardar una captura

1. En el móvil, abre **Ajustes → Aplicaciones**, busca adb toolbox y revisa sus permisos de archivos.
2. En Android 11 o posterior, busca **Acceso a todos los archivos** en Ajustes y permítelo para adb toolbox. En versiones anteriores, permite el acceso al almacenamiento.
3. Vuelve a adb toolbox e intenta abrir el archivo o guardar la captura de nuevo.

Si se abre **Información de la aplicación** cada vez que inicias adb toolbox sin indicar qué permiso necesitas, envía un informe desde la opción de comentarios de la aplicación e indica qué hiciste antes de que ocurriera.

<a id="faq-libfs-error"></a>

### ¿Qué hago si no se puede acceder a `lib/arm/libfs.so` o no se encuentra?

Lee el mensaje completo que sigue a `lib/arm/libfs.so`. La solución depende de si falla la carga de un componente de la aplicación o si un comando no encuentra el archivo indicado.

1. Busca actualizaciones donde descargaste la aplicación. Si la instalaste desde Google Play, abre la [página de adb toolbox](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox). Después de actualizarla, vuelve a abrirla e inténtalo de nuevo.
2. Si el error apareció con un comando que introdujiste, comprueba si apunta a una ruta de una versión anterior de la aplicación y si el archivo sigue allí.
3. Si el error se repite, usa la opción de comentarios de la aplicación para enviar el mensaje completo, la versión de la aplicación y los pasos que seguiste antes del error.

<a id="faq-storage-permission"></a>

### ¿Por qué adb toolbox necesita acceder a los archivos de mi móvil?

adb toolbox necesita acceso al almacenamiento del móvil para explorar archivos locales, guardar archivos de otro dispositivo o guardar capturas de pantalla.

En Android 11 o posterior, el sistema solicita **Acceso a todos los archivos**. En versiones anteriores, solicita permiso de almacenamiento.

Este permiso afecta al almacenamiento del móvil donde se ejecuta adb toolbox. En otro móvil, el acceso a los archivos depende de sus permisos del sistema. Las carpetas privadas de otras aplicaciones siguen protegidas. [Permisos de almacenamiento compartido de Android](https://developer.android.com/training/data-storage/manage-all-files)

<a id="faq-app-installation-source"></a>

### ¿Por qué tengo adb toolbox en el móvil?

1. Abre **Ajustes → Aplicaciones**, busca adb toolbox y abre **Información de la aplicación**.
2. Busca el origen de la instalación o **Detalles de la aplicación**. Si hay un enlace a una tienda, ábrelo y comprueba el nombre de la aplicación y del desarrollador.

Puede que se instalara al transferir datos desde otro móvil o restaurar una copia de seguridad. El nombre de la aplicación no permite saber quién la instaló. Si no la necesitas, puedes desinstalarla en los ajustes de Android.

<a id="faq-group-commands-and-permissions"></a>

## Comandos y permisos

<a id="faq-command-not-working"></a>

### El dispositivo está conectado. ¿Por qué no funcionan los comandos ADB?

#### Comprueba primero la conexión

1. Abre **Dispositivos** en adb toolbox y comprueba que el dispositivo que quieres usar aparezca como **Conectado**.
2. Toca el engranaje a la derecha del dispositivo y elige **Seleccionar este dispositivo**.
3. Abre **Terminal**. En **Lista de dispositivos**, toca la tarjeta del terminal que muestra el nombre del dispositivo. Si ya tienes abierto su terminal, usa la misma pestaña. Si no encuentras la lista, toca el icono de inicio para volver a ella. Introduce `pwd` y envíalo.

Si `pwd` muestra la ruta de una carpeta, la conexión funciona. Comprueba que el comando original esté bien escrito y revisa la ruta del archivo y los permisos.

#### El comando no devuelve nada

1. Vuelve a **Dispositivos**, toca el engranaje a la derecha del dispositivo y elige **Desconectar**.
2. Abre de nuevo el menú del engranaje, elige **Seleccionar este dispositivo** y espera a que aparezca **Dispositivo seleccionado**.
3. Vuelve al terminal de ese dispositivo e introduce `pwd` de nuevo.

Si hay un error de permisos ADB, consulta los [permisos de depuración de tu dispositivo](device-debugging-restrictions.md#adb-permissions). Si el error indica que el archivo no existe, comprueba que esté en el dispositivo conectado y que la ruta sea correcta.

<a id="faq-command-errors"></a>

### ¿Por qué falla un comando o devuelve un resultado inesperado?

1. Comprueba en **Dispositivos** qué dispositivo está seleccionado. La ubicación de los archivos, la versión de Android y los permisos pueden ser distintos entre tu móvil y otro dispositivo.
2. Si el comando no encuentra un archivo, comprueba que esté en el dispositivo conectado y revisa su nombre y su ruta completa.
3. Si aparece un error de permisos, comprueba si el comando intenta leer archivos privados de otra aplicación o cambiar un ajuste protegido.

Usa la ruta completa del archivo en ese dispositivo, por ejemplo `"/sdcard/Download/My File.txt"`. Sustitúyela por la ruta real. Si contiene espacios, encierra la ruta completa entre comillas.

Algunos comandos solo funcionan en determinadas versiones de Android o modelos. Antes de ejecutar uno que pueda borrar archivos o cambiar ajustes del sistema, comprueba qué hace.

<a id="faq-permission-denied"></a>

### ¿Qué hago si un comando muestra `Permission denied`?

`Permission denied` significa que Android ha bloqueado el comando en el dispositivo conectado. Comprueba qué intenta hacer y sigue los pasos del caso correspondiente.

#### Leer archivos privados de otra aplicación

1. Android protege estos archivos. Abre la aplicación original en el dispositivo donde están y busca una opción para **Exportar** o **Compartir**.
2. Si es posible, guárdalos en una carpeta normal, como **Descargas**, y vuelve a adb toolbox.

**Ejecutar un script.** Android no permite la ejecución directa desde el almacenamiento compartido (`/sdcard`). Consulta [cómo ejecutar un script desde la carpeta temporal de ADB](#faq-sdcard-execute-permission).

**Cambiar ajustes del sistema.** Algunas operaciones están reservadas a Android o a aplicaciones con permisos específicos.

Si el error depende de un ajuste ADB adicional del móvil, revisa los [ajustes de depuración de tu modelo](device-debugging-restrictions.md#adb-permissions). Los archivos privados de otras aplicaciones y las funciones protegidas del sistema siguen restringidos.

<a id="faq-stdin-error"></a>

### ¿Por qué `sh: <stdin>` indica que falta un archivo o no se puede abrir?

1. Comprueba que hayas escrito bien el comando y el nombre del archivo.
2. Comprueba que el archivo esté en el dispositivo conectado.
3. Si el nombre del archivo no basta, usa la ruta completa, por ejemplo `/sdcard/Download/filename`. Sustitúyela por la ubicación real del archivo.
4. Si el archivo existe pero no puedes acceder a él, comprueba si el comando tiene permiso para leerlo.

`<stdin>` es la entrada estándar del shell; aquí se refiere a lo que introduces en el terminal. Lee el resto del error para comprobar si no se encuentra el archivo o faltan permisos de lectura.

<a id="faq-sdcard-execute-permission"></a>

### ¿Por qué no puedo dar permisos de ejecución a un script de `/sdcard`?

`/sdcard` es el almacenamiento compartido del móvil. Android bloquea la ejecución directa de scripts y programas desde esa ubicación. `chmod +x` no elimina esta restricción.

#### Ejecutar un script de shell de confianza

1. En adb toolbox, abre el terminal del dispositivo que contiene el script. Este ejemplo usa `example.sh` de la carpeta **Descargas** de ese dispositivo.
2. Introduce `cp -i "/sdcard/Download/example.sh" "/data/local/tmp/example.sh"` para copiar el script a la carpeta temporal de ADB. Usa la ruta real de tu script. Si allí ya existe un archivo con el mismo nombre, elige otro nombre de destino antes de intentarlo.
3. Después de copiarlo, introduce `sh "/data/local/tmp/example.sh"`. Si cambiaste el nombre de destino, usa ese mismo nombre aquí.

Si la copia falla por permisos, comprueba que puedas leer el script y que ADB pueda escribir en la carpeta temporal. Si el script se inicia y después muestra un error de permisos, comprueba qué comando ha bloqueado Android.

<a id="faq-slow-commands"></a>

### ¿Por qué mis comandos van lentos?

1. En **Terminal**, introduce `pwd` en una sesión donde no se esté ejecutando otro proceso. Mostrará la carpeta actual.
2. Si `pwd` también va lento, desconecta el dispositivo y vuelve a conectarlo. Para otro móvil o televisor, comprueba además que ambos tengan una conexión Wi-Fi estable.
3. Si solo va lento un comando, comprueba si busca muchos archivos o genera mucha salida.

Los comandos que muestran registros en tiempo real siguen ejecutándose y normalmente hay que detenerlos manualmente.

<a id="faq-group-data-recovery"></a>

## Recuperación de datos

<a id="faq-deleted-files"></a>

### ¿Puedo recuperar archivos borrados?

adb toolbox no recupera archivos borrados. **Extraer del dispositivo** solo puede copiar archivos que el dispositivo aún pueda leer.

Empieza por la papelera y las copias de seguridad. Si no sabes dónde están las copias, consulta al fabricante del móvil.

#### Fotos y vídeos

1. Abre **Eliminados recientemente** o **Papelera** en la galería. En Google Fotos, abre **Colecciones → Papelera**.
2. Selecciona las fotos o los vídeos y toca **Restaurar**. [Restaurar fotos en Google Fotos](https://support.google.com/photos/answer/9343482)

#### Documentos y descargas

1. Abre la aplicación desde la que borraste el archivo y busca su papelera. En Files de Google, abre el menú de la esquina superior izquierda y toca **Papelera**.
2. Selecciona el archivo y toca **Restaurar**. Los archivos borrados desde un terminal normalmente no pasan por la papelera de la aplicación. [Restaurar archivos en Files de Google](https://support.google.com/files/answer/10607740)

Si no encuentras el archivo en la papelera, busca una copia en la nube, en un ordenador o en una tarjeta de memoria.

Restablecer los ajustes de fábrica borra los datos locales actuales y no recupera los archivos borrados.

<a id="faq-sms-and-chat-recovery"></a>

### ¿Puedo recuperar SMS o mensajes de chat?

adb toolbox no recupera SMS ni mensajes de chat borrados. Estos mensajes los guarda el sistema o la aplicación de mensajería. Para recuperarlos, busca sus copias de seguridad originales.

#### Mensajes SMS

1. Consulta al fabricante del móvil dónde se guardan las copias de SMS de tu modelo y cómo restaurarlas.
2. Si usabas la copia de seguridad de Google, busca **Copia de seguridad** en los ajustes de Android y comprueba si incluye SMS y MMS.
3. Antes de empezar, comprueba qué contiene la copia y cómo restaurarla. [Crear y restaurar copias de seguridad de Android](https://support.google.com/android/answer/2819582)

Si restaurar los SMS requiere restablecer el móvil, ten en cuenta que se borrarán los datos locales. No lo restablezcas directamente solo para intentar recuperarlos.

#### Mensajes de chat

1. En la aplicación de mensajería original, busca **Copia de seguridad**, **Transferir** o sus instrucciones oficiales de recuperación.
2. Comprueba qué cuenta se usó para la copia y cuándo se creó.
3. Comprueba si la restauración sustituirá los mensajes actuales. Guarda antes los mensajes recientes que necesites.

<a id="faq-group-features-and-learning"></a>

## Uso de las funciones y aprendizaje

<a id="faq-capabilities"></a>

### ¿Qué puedo hacer con adb toolbox?

Conecta y selecciona un móvil, tableta o televisor para ejecutar comandos, consultar registros, gestionar aplicaciones y transferir archivos. También puedes hacer capturas, controlar un televisor, introducir texto y consultar el estado de la CPU, la memoria y la batería.

Las funciones disponibles dependen de la versión de Android, el modelo y los permisos que permita el sistema.

<a id="faq-photos-and-videos"></a>

### ¿Puedo ver fotos y vídeos de otro dispositivo?

Puedes reproducir vídeos directamente en el navegador sin descargarlos antes.

1. En **Dispositivos**, conecta el dispositivo donde están las fotos o los vídeos y elige **Seleccionar este dispositivo**.
2. Abre **Archivos del dispositivo** y entra en la carpeta de las fotos o los vídeos. La lista muestra miniaturas de ambos.
3. Toca el nombre de una imagen para abrir su vista previa. Para un vídeo, toca su nombre y después el botón de reproducción del navegador.

Si un vídeo no se reproduce, comprueba si el navegador admite su formato. Para guardar una foto o un vídeo en tu móvil, usa **Extraer del dispositivo**.

#### Guardar una foto o un vídeo en este móvil

1. Abre **Ajustes → Archivos locales → Carpeta predeterminada de extracción**. Entra en la carpeta de destino y toca **Establecer como directorio predeterminado de extracción**.
2. Vuelve a **Archivos del dispositivo**, busca el archivo, toca los tres puntos de la derecha y elige **Extraer del dispositivo**.
3. Cuando la aplicación confirme que se ha guardado, abre la carpeta elegida en el gestor de archivos del móvil.

<a id="faq-scheduled-screenshots"></a>

### ¿Puedo retrasar una captura o hacer varias a intervalos?

Sí. Selecciona el dispositivo y abre **Captura de pantalla**. Para hacer una sola captura, elige **Captura de pantalla con retraso**; para hacerlas a intervalos, elige **Captura de pantalla en bucle**. Las imágenes se guardan en la carpeta de capturas que hayas configurado.

#### Captura de pantalla con retraso

1. En los **Ajustes** de adb toolbox, elige la **Carpeta de capturas de pantalla**.
2. Selecciona el dispositivo y abre **Captura de pantalla**. En su menú, toca **Captura de pantalla con retraso**. Si Android solicita acceso a los archivos, toca **Permitir**.
3. Introduce un retraso de 1 a 60 segundos y toca la marca de verificación de la esquina superior derecha para iniciar el temporizador. Cuando termine, consulta la carpeta elegida.
4. Si capturas este móvil, puedes cambiar a la aplicación que quieras capturar. Deja abierta la herramienta de capturas.

#### Captura de pantalla en bucle

1. En el menú de **Captura de pantalla**, toca **Captura de pantalla en bucle**. Introduce un intervalo de 1 a 60 segundos y toca la marca de verificación de la esquina superior derecha. Cada imagen se guarda en la carpeta de capturas.
2. Mantén el dispositivo conectado. Para terminar, toca el icono de detener en la esquina inferior derecha de la herramienta.

Si primero tienes que elegir una carpeta, hazlo y vuelve a tocar **Captura de pantalla con retraso** o **Captura de pantalla en bucle**. Mantén el dispositivo conectado y seleccionado mientras funcione el temporizador. Este continúa al cambiar de página. Para detenerlo, toca el icono de detener o cierra la herramienta de capturas.

<a id="faq-shell-profiles"></a>

### ¿Cómo uso el historial de comandos y los perfiles de shell?

#### Volver a ejecutar un comando

1. En la barra de herramientas de **Terminal**, toca el reloj para ver el historial de comandos.
2. Toca un comando para copiarlo al campo de entrada. No se ejecuta hasta que lo envías.
3. Antes de ejecutarlo, comprueba el dispositivo seleccionado y las rutas y los argumentos del comando.

#### Usar un perfil guardado

1. En **Ajustes → Variables de entorno**, guarda variables, alias de comandos o `PATH`. La variable `PATH` indica al shell en qué carpetas debe buscar los comandos.
2. Vuelve al terminal, despliega la barra de herramientas y toca el icono de perfil con forma de terminal para abrir **Aplicar variables de entorno**.
3. Elige el perfil local o remoto. Espera a que adb toolbox confirme que se ha aplicado e introduce el comando.

Al cambiar de dispositivo, comprueba que las rutas del comando existan en el nuevo dispositivo seleccionado.

<a id="faq-apk-backup-and-installation"></a>

### ¿Cómo guardo o instalo un APK?

Para guardar el paquete de una aplicación instalada, abre sus detalles y toca **Extraer esta aplicación**. Si tienes un APK que se puede instalar por sí solo, ábrelo con el gestor de archivos del móvil.

Al tocar un APK en las herramientas de archivos de adb toolbox, primero aparece un mensaje y después se abre el menú de acciones del archivo. [Política de Google Play sobre los permisos de instalación de aplicaciones](https://support.google.com/googleplay/android-developer/answer/12085295)

#### Guardar los archivos de instalación de una aplicación

1. En **Dispositivos**, selecciona el dispositivo que tiene la aplicación. Abre **Aplicaciones** y entra en sus detalles.
2. Toca **Extraer esta aplicación**. Permite el acceso a archivos si el móvil lo solicita. Si no has elegido una carpeta de destino, hazlo cuando aparezca la solicitud.
3. Cuando la aplicación confirme que se ha guardado, abre la ruta indicada en el gestor de archivos del móvil.

Se guardan los archivos necesarios para instalar la aplicación. No incluyen el historial de chats, las cuentas ni los ajustes. Estos datos requieren una copia de seguridad aparte desde la aplicación original o Android. [Crear y restaurar copias de seguridad de Android](https://support.google.com/android/answer/2819582)

Algunas aplicaciones usan varios APK. Si guardas solo uno, puede que no puedas volver a instalar la aplicación. Instálala desde su tienda original o pide a quien la publica el paquete de instalación completo para tu dispositivo. [Acerca de Android App Bundle](https://developer.android.com/guide/app-bundle/)

#### Instalar un APK independiente

1. Comprueba que la fuente sea de confianza. Abre el APK en el gestor de archivos de Android del dispositivo donde quieras instalarlo.
2. Sigue las indicaciones del instalador de Android. Si la aplicación está en Google Play, también puedes instalarla desde allí.

<a id="faq-battery-simulation"></a>

### ¿Para qué sirve la simulación de batería?

La simulación cambia temporalmente el nivel de batería o el estado de carga que muestra Android. Por ejemplo, puedes fijar un nivel bajo para comprobar si aparece el aviso de batería baja. No cambia la carga real ni inicia ni detiene el proceso de carga.

1. Selecciona el dispositivo, abre **Batería** y toca **Iniciar simulación de batería**.
2. Ajusta el nivel de batería al valor que quieras probar o cambia el estado de carga. Después, mira los avisos que aparecen en el móvil.
3. Al terminar, toca **Restaurar estado real de la batería**. La página de batería volverá a mostrar el nivel y el estado de carga actuales.

<a id="faq-learn-adb"></a>

### ¿Dónde puedo aprender a usar ADB?

Empieza por la [guía oficial de ADB de Android](https://developer.android.com/tools/adb).

Explica las conexiones Wi-Fi, cómo listar y seleccionar dispositivos y cómo ejecutar comandos de shell.

<a id="faq-group-privacy-and-recovery"></a>

<a id="faq-group-privacy-and-security"></a>

## Privacidad y seguridad

<a id="faq-suspicious-device"></a>

### ¿Qué hago si sospecho que han accedido a mi móvil sin permiso, que tiene software malicioso o que lo están vigilando?

1. Consulta al fabricante del móvil. Indica el modelo y lo que has observado para que te ayuden a revisarlo.
2. Si el móvil tiene Google Play, toca tu foto de perfil en la tienda, abre **Play Protect → Ajustes** y activa el análisis de aplicaciones. [Ayuda de seguridad de Android](https://support.google.com/accounts/answer/9924802?co=GENIE.Platform%3DAndroid)
3. Busca actualizaciones de seguridad en los ajustes de Android.
4. Si ves un inicio de sesión desconocido, usa otro dispositivo de confianza para revisar los eventos de seguridad y los dispositivos con sesión iniciada en la cuenta afectada. Para una cuenta de Google, abre sus ajustes de seguridad.

Si no puedes iniciar sesión, sigue los pasos oficiales de recuperación del proveedor de la cuenta. [Proteger una cuenta de Google](https://support.google.com/accounts/answer/6294825)

Si necesitas restablecer el móvil, guarda primero los datos importantes. Comprueba que puedas abrir la copia de seguridad y acceder a la cuenta que ya está registrada en el móvil.

Restablecer los ajustes de fábrica borra los datos locales. [Antes de restablecer el móvil](https://support.google.com/android/answer/6088915)

<a id="faq-forgotten-lock-screen-password"></a>

### ¿Puede adb toolbox desbloquear el móvil si he olvidado el PIN, el patrón o la contraseña?

adb toolbox no recupera ni permite omitir el PIN, el patrón o la contraseña de bloqueo. Android los comprueba incluso cuando usas **Desbloquear pantalla** en la aplicación.

Consulta al fabricante los pasos oficiales para tu modelo. [Ayuda del bloqueo de pantalla de Android](https://support.google.com/android/answer/7663172)

Si el fabricante recomienda restablecer el móvil, revisa primero lo siguiente. El restablecimiento borra los datos locales y el móvil puede pedirte que verifiques la cuenta que ya estaba registrada.

#### Antes de restablecer el móvil

1. Busca una copia de seguridad. Algunas requieren el PIN, el patrón o la contraseña de bloqueo original para restaurarlas.
2. Desde otro dispositivo, comprueba que puedas acceder a la cuenta que ya está registrada en el móvil.
3. Si has cambiado hace poco la contraseña de tu cuenta de Google, Google recomienda esperar 24 horas antes de restablecer el móvil.
4. Después de revisar la copia y la cuenta, decide si sigues las instrucciones del fabricante para restablecer el móvil. [Antes de restablecer el móvil](https://support.google.com/android/answer/6088915)

<a id="faq-privacy-and-security"></a>

### ¿Qué datos recopila adb toolbox?

La aplicación registra información de uso, como las visitas a páginas. También recopila informes de cierres inesperados o de falta de respuesta para ayudarnos a investigar problemas.

Estos servicios pueden tratar datos como la dirección IP, el modelo, la versión de Android y la versión de la aplicación. Pueden usar la dirección IP para estimar tu ubicación aproximada.

Si envías comentarios, el informe incluye lo que escribes y los archivos adjuntos.

Consulta la [política de privacidad](https://nextaix.com/droidkit/privacy) para saber qué datos tratan los servicios publicitarios y otros terceros, cómo los usan y cómo contactar con nosotros.

<a id="faq-tracking-components"></a>

### ¿Por qué un analizador ha detectado componentes de rastreo?

Los analizadores a veces clasifican los componentes de publicidad, análisis de uso y diagnóstico como rastreadores.

Los componentes de **publicidad** cargan y muestran anuncios.

El **análisis de uso** permite saber cómo se utilizan las páginas y funciones.

El **diagnóstico** ayuda a investigar cierres inesperados, bloqueos y falta de respuesta.

Consulta qué datos tratan estos servicios en la [política de privacidad de adb toolbox](https://nextaix.com/droidkit/privacy) y en la [documentación de Firebase sobre fallos y ANR](https://firebase.google.com/docs/crashlytics/troubleshooting).

<a id="faq-malware-check"></a>

### ¿Es adb toolbox software malicioso?

adb toolbox es una herramienta de depuración para gestionar dispositivos Android con la depuración autorizada. Si tienes dudas sobre la versión instalada en tu móvil, comprueba de dónde procede.

1. Abre **Ajustes → Aplicaciones**, busca adb toolbox y abre **Información de la aplicación**. Consulta el origen de la instalación o **Detalles de la aplicación**.
2. Compara el desarrollador y los datos de la aplicación con la [página oficial de adb toolbox en la tienda](https://play.google.com/store/apps/details?id=com.nextaix.androidtoolbox).

<a id="faq-phone-monitoring"></a>

### ¿Puede adb toolbox vigilar el móvil de otra persona?

La aplicación no tiene funciones de vigilancia oculta. Obtén el permiso del propietario antes de conectar el móvil y después activa la depuración y autoriza la conexión en él.

<a id="faq-unauthorized-access"></a>

### ¿Puede adb toolbox acceder a un dispositivo ajeno sin permiso?

adb toolbox no permite omitir el bloqueo de pantalla ni la verificación de cuenta de otra persona. Antes de conectarte, debes autorizar la depuración en el móvil. Si olvidaste tu propio código, consulta al fabricante.
