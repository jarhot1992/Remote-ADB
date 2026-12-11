<a id="tutorial-android-tv"></a>

# Conectar un Android TV

Activa la depuración en un Android TV o TV box que admita depuración ADB por red. Introduce en el móvil el código de emparejamiento del televisor, o su dirección y puerto. Después de conectar, puedes usar el móvil como mando.

[README](../../../README.md) · [Centro de ayuda](README.md) · [Preguntas frecuentes](FAQ.md) · [Guías](tutorials.md) · [Languages](../README.md)

## Índice de la guía

- [Antes de empezar](#preparation-title)
- [Activar la depuración en el televisor](#section-1)
- [Emparejar un televisor que muestra un código](#section-2)
- [Si el televisor solo muestra una dirección IP y un puerto](#section-3)
- [Comprobar la conexión](#connection-check)

Puedes controlar un Android TV o TV box que admita depuración ADB por red con adb toolbox. Si muestra un código, emparéjalo desde el móvil. Si el fabricante admite la conexión por dirección y puerto, usa esos datos. Tras conectar y seleccionar el televisor, abre **Control remoto de TV** y pulsa un botón de dirección. Comprueba si se mueve la selección en el televisor.

<a id="preparation-title"></a>

## Antes de empezar

- Conecta el móvil y el televisor a la misma red Wi-Fi y ten a mano el mando del televisor.
- El emparejamiento estándar de seis dígitos de Android TV requiere Android 13 o posterior. Si aparece **Vincular dispositivo con código de vinculación**, sigue los [pasos de emparejamiento del televisor](#section-2). Consulta la [guía de depuración inalámbrica de Android](https://developer.android.com/tools/adb#wireless).
- Si la depuración por red ya está activada y basta con una dirección IP y un puerto, sigue los [pasos de conexión por dirección y puerto](#section-3).
- Si el televisor solo tiene **Depuración USB**, consulta al fabricante si ese modelo admite depuración por red.
- Después de conectar, puedes [comprobar la conexión del televisor en Terminal](#connection-check).
- Si un televisor TCL indica que la dirección y el puerto no están disponibles tras reiniciar, consulta [cómo volver a conectar un televisor TCL](#tcl-google-tv-debug-port-unavailable).
- Si tu Fire TV muestra el puerto 5555 pero no conecta, [comprueba si tiene Fire OS o Vega OS](#fire-tv-vega-os).

Las pantallas de ajustes pueden variar según la versión del sistema. Usa la dirección IP, los puertos y el código de emparejamiento que aparecen en el dispositivo que quieres conectar.

<a id="section-1"></a>

## Activar la depuración en el televisor

1. Usa el mando para abrir los ajustes del televisor. Entra en **Preferencias del dispositivo** (Device Preferences) y elige **Información** (About).

   ![Abre la información de versión desde About (Información).](../assets/tutorials/t101.webp)

   Abre la información de versión desde About (Información).

2. Selecciona **Compilación del SO de Android TV** y pulsa varias veces el botón de confirmación del mando hasta que aparezca el aviso de que las opciones para desarrolladores están activadas.

   ![Selecciona Android TV OS build (Compilación del SO de Android TV) y pulsa varias veces el botón de confirmación del mando.](../assets/tutorials/t102.webp)

   Selecciona Android TV OS build (Compilación del SO de Android TV) y pulsa varias veces el botón de confirmación del mando.

3. Vuelve a **Preferencias del dispositivo** y abre **Opciones para desarrolladores**.

   ![Abre Developer options (Opciones para desarrolladores).](../assets/tutorials/t103.webp)

   Abre Developer options (Opciones para desarrolladores).

4. Activa **Depuración USB** o la opción de **Depuración ADB** del televisor.

   ![Busca Depuración USB o Depuración ADB en Opciones para desarrolladores.](../assets/tutorials/t104.webp)

   Busca Depuración USB o Depuración ADB en Opciones para desarrolladores.

5. Si el televisor tiene **Depuración inalámbrica**, ábrela y actívala.

   ![Elige Enabled (Activado) para activar la depuración inalámbrica.](../assets/tutorials/t105.webp)

   Elige Enabled (Activado) para activar la depuración inalámbrica.


<a id="sony-bravia-developer-options"></a>

### No aparecen las opciones para desarrolladores al pulsar siete veces el número de compilación en Sony BRAVIA

Estos pasos se aplican a las pantallas profesionales Sony BRAVIA BZ40P, BZ35P y BZ30P.

1. Pulsa el botón **Options** (Opciones) del mando. Abre **Ajustes → Información** y selecciona **Compilación del SO de Android TV**.
2. Pulsa el botón de confirmación 10 veces. Después abre **Ajustes → Sistema → Opciones para desarrolladores** y activa la depuración inalámbrica.

- [Manual de las pantallas profesionales Sony BRAVIA](https://helpguide.sony.net/tv/nusltn3/v1/en-003/contents/TP1002274403.html)

### El ordenador no detecta SHIELD TV aunque la depuración USB esté activada

Si tu SHIELD TV tiene dos puertos USB-A y no tiene un puerto Micro-USB de depuración, sigue estos pasos para conectarlo al ordenador.

1. Comprueba que **Opciones para desarrolladores → Depuración USB** esté activada. Sigue las instrucciones de NVIDIA y conecta el ordenador al puerto USB más alejado del HDMI.
2. Al terminar de depurar, devuelve el puerto a su modo USB predeterminado antes de conectar una memoria USB, un teclado u otro accesorio.

- [Guía de puertos MTP y ADB de NVIDIA SHIELD TV](https://nvidia.custhelp.com/app/answers/detail/a_id/4367/)

<a id="tcl-wireless-debugging-missing-pairing-code"></a>

### TCL muestra una dirección IP y un puerto, pero no la opción de código de emparejamiento

Puede ocurrir en los TCL 85Q9M Pro y 75Q9L Pro con V8-0015T11-LF1V487.

1. En el televisor, abre **Ajustes → Información** y comprueba el modelo y la versión del firmware.
2. Si al activar ADB solo aparece una dirección IP y un puerto, sin **Vincular dispositivo con código de vinculación**, indica el modelo y el firmware al soporte de TCL y pregunta cómo autorizar la conexión.


<a id="insignia-f30-developer-options-sign-in"></a>

### Insignia F30: las opciones para desarrolladores no aparecen tras siete pulsaciones

Si tu Insignia F30 tiene Fire OS y aún no has iniciado sesión en Amazon, inicia sesión y vuelve a buscar **Opciones para desarrolladores**.

1. Inicia sesión en tu cuenta de Amazon en el televisor.
2. Abre **Configuración → Mi Fire TV → Acerca de**. Selecciona el nombre del televisor y pulsa siete veces el botón de confirmación del mando. Vuelve a la pantalla anterior y busca **Opciones para desarrolladores**.

- [Notas de configuración de Insignia F30 de Home Assistant](https://www.home-assistant.io/integrations/androidtv/#device-preparation)
- [Guía de configuración ADB de Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="fire-tv-vega-os"></a>

### Fire TV tiene opciones para desarrolladores, pero ADB no conecta

Se aplica a los Fire TV con Vega OS, como Fire TV Stick 4K Select (2025).

1. Consulta el sistema en **Configuración → Mi Fire TV → Acerca de** o busca tu modelo en la lista de dispositivos de Amazon.
2. Si tiene Vega OS, sigue las instrucciones de depuración VDA de Amazon. Aunque aparezca el puerto 5555, no puedes conectarlo con los pasos ADB de esta guía.

- [Modelos y sistemas operativos de Amazon Fire TV](https://developer.amazon.com/docs/device-specs/identify-fire-tv-devices)
- [Guía de depuración de Amazon Vega OS](https://developer.amazon.com/docs/vega/0.22/vda-over-tcpip)

<a id="fire-tv-smart-tv-usb-adb"></a>

### El televisor con Fire TV tiene puerto USB, pero el ordenador no detecta ningún dispositivo ADB

Las instrucciones ADB de Amazon para televisores con Fire OS integrado usan Wi-Fi.

1. En el televisor, activa **Depuración ADB** en **Opciones para desarrolladores**.
2. Conecta el televisor y el dispositivo donde se ejecuta adb toolbox a la misma red Wi-Fi de confianza y [conecta con la dirección y el puerto del televisor](#section-3).

- [Guía de depuración de televisores con Fire TV de Amazon](https://developer.amazon.com/docs/fire-tv/fire-tv-edition-faq)

<a id="fire-tv-usb-debugging-accessories"></a>

### La memoria USB o el teclado dejan de funcionar al activar la depuración USB en Fire TV

Se aplica a un Fire TV con Fire OS y con el interruptor independiente de **Depuración USB** activado.

1. Cuando termines de usar la depuración USB, desactiva **Depuración USB** en **Opciones para desarrolladores** del Fire TV.
2. Vuelve a conectar la memoria USB o el teclado y comprueba que funcionen.

- [Guía de depuración USB de Amazon Fire TV](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device)

<a id="section-2"></a>

## Emparejar un televisor que muestra un código

1. En la pantalla principal de **Depuración inalámbrica** del televisor, anota la dirección IP y el puerto de conexión.

   ![Introduce la IP de la pantalla principal en el campo de dirección y su puerto en Puerto de conexión.](../assets/tutorials/t106.webp)

   Introduce la IP de la pantalla principal en el campo de dirección y su puerto en Puerto de conexión.

2. En el televisor, abre la ventana del código de emparejamiento. Anota el puerto y el código de emparejamiento y déjala abierta.

3. En tu móvil, abre adb toolbox. En **Dispositivos**, elige **Añadir nuevo dispositivo → Conexión remota → Método universal → Continuar**.

4. Activa **Código de emparejamiento** y desactiva **Habilitar TCP/IP 5555 (recomendado)**.

5. Introduce en el móvil la dirección IP y el **Puerto de conexión** de la pantalla principal de **Depuración inalámbrica** del televisor. Introduce también el **Puerto de emparejamiento** y el **Código de emparejamiento** de seis dígitos de su pantalla de emparejamiento.

   ![Introduce el puerto de la ventana en Puerto de emparejamiento y los seis dígitos en Código de emparejamiento.](../assets/tutorials/t107.webp)

   Introduce el puerto de la ventana en Puerto de emparejamiento y los seis dígitos en Código de emparejamiento.

6. Toca **Emparejar** en el móvil y espera a que aparezca **Dispositivo emparejado. Ya puedes conectarte.**

7. Toca **Conectar**. Si el televisor está emparejado pero no conecta, consulta su IP y su puerto de conexión actuales en la pantalla principal de **Depuración inalámbrica**. Si ha cambiado de red Wi-Fi, conecta también el móvil a esa red.


### El emparejamiento no avanza cuando Chromecast está conectado por Ethernet

Si tu Chromecast with Google TV tiene Android 14 y el emparejamiento se detiene al usar Ethernet, prueba Wi-Fi.

1. Desconecta el cable Ethernet y conecta Chromecast y el móvil a la misma red Wi-Fi de confianza.
2. Vuelve a activar **Depuración inalámbrica** y obtén un código de emparejamiento nuevo.


<a id="section-3"></a>

## Si el televisor solo muestra una dirección IP y un puerto

1. Comprueba que la depuración por red esté activada. Si no aparece el interruptor, consulta al fabricante si tu modelo la admite.

2. Consulta la IP y el puerto en los ajustes del televisor o en las instrucciones del fabricante. Muchos televisores usan 5555; introduce el puerto de tu modelo.

3. En adb toolbox del móvil, elige **Añadir nuevo dispositivo → Conexión remota → Método universal** y toca **Continuar**.

4. Desactiva **Código de emparejamiento**.

5. Introduce la dirección IP y el puerto de conexión del televisor.

   ![Usa la dirección IP y el puerto de tu televisor.](../assets/tutorials/t20.webp)

   Usa la dirección IP y el puerto de tu televisor.

6. Toca **Conectar**.

7. Si el televisor solicita autorización para depurar, elige Permitir con el mando.


<a id="philips-tpm191e-network-adb"></a>

### Un televisor Philips no tiene opción de código de emparejamiento y aparece como no autorizado en la primera conexión

Puede ocurrir en la primera conexión por Ethernet con los Philips 55OLED705/12, 43PUS7304/12 y 55PUS7334/12 con Android TV 12 (STT2.230526.001, 4215).

1. En el televisor, activa **Depuración USB** en **Opciones para desarrolladores** y consulta su IP en los ajustes de red.
2. Conecta el móvil a la red doméstica del televisor y usa la IP del televisor y el puerto 5555. Cuando aparezca **¿Permitir depuración USB?**, acepta con el mando e intenta conectar de nuevo.


<a id="tcl-home-assistant-adb-conflict"></a>

### Home Assistant controla un televisor TCL, pero adb toolbox no conecta

Si la integración **Android Debug Bridge** de Home Assistant controla tu TCL 55C61B (Google TV 12, firmware V8-0008T01-LF1V548.002110), ponla en pausa e inténtalo de nuevo.

1. Pon en pausa la integración **Android Debug Bridge** del televisor en Home Assistant.
2. Vuelve a adb toolbox y conecta de nuevo el televisor.

- [Solución de problemas ADB de Home Assistant](https://www.home-assistant.io/integrations/androidtv/#adb-troubleshooting)

<a id="xiaomi-tv-box-usb-ethernet-debugging"></a>

### El adaptador de red USB del TV box se desconecta al activar la depuración USB

Si un Xiaomi TV Box S (3rd Gen, MiTV-AFMU0, Google TV 14) pierde la conexión al activar **Depuración USB** mientras usa un adaptador de red USB, prueba primero con Wi-Fi.

1. Conecta el TV box a una red Wi-Fi de confianza y continúa la depuración con la IP actual de sus ajustes de red.
2. Al terminar de depurar, desactiva **Depuración USB** y comprueba que el adaptador de red USB vuelva a conectarse.


<a id="xiaomi-mitv-astp0-adb-after-reboot"></a>

### Un televisor Xiaomi o REDMI no vuelve a conectar tras reiniciar

En Xiaomi o REDMI MiTV-ASTP0 (mulan, Android 9), comprueba si **Depuración ADB** se ha desactivado al reiniciar.

1. Vuelve a las opciones para desarrolladores del televisor y activa **Depuración ADB** de nuevo.
2. Consulta la IP actual en los ajustes de red y vuelve a conectar desde adb toolbox.


<a id="insignia-f30-screen-off-disconnect"></a>

### Insignia F30 pierde la conexión ADB al apagar la pantalla

Se aplica a los Insignia F30 con Fire OS que tienen la opción **Comandos de voz con la pantalla del televisor apagada** (Voice Commands When TV Screen Is Off).

1. Enciende la pantalla con el mando y vuelve a conectar desde adb toolbox.
2. Para mantener la conexión con la pantalla apagada, abre **Configuración → Pantalla y sonidos → Controles de energía** (Settings → Display & Sounds → Power Controls) y activa **Comandos de voz con la pantalla del televisor apagada** (Voice Commands When TV Screen Is Off).
3. Apaga la pantalla y vuelve a probar. Este ajuste aumenta el consumo en espera.

- [Notas de Home Assistant sobre desconexiones de Insignia F30](https://www.home-assistant.io/integrations/androidtv/#device-unavailable)
- [Guía del modo de bajo consumo de Amazon Fire TV](https://digprjsurvey.amazon.co.uk/csad/help/node/G7J66VJEVDY8EX9X)

<a id="tcl-google-tv-debug-port-unavailable"></a>

### El emparejamiento funciona tras reiniciar, pero la IP y el puerto no están disponibles

Puede afectar a TCL 65Q7D Pro (V8-T653T01-LF1V641) y TCL 65T8C (V8-T653T01-LF1V643) con Google TV (Android 14, UTT2.250416.001 AU02).

1. Espera a que el televisor se conecte a Wi-Fi. Desactiva y vuelve a activar **Depuración inalámbrica**.
2. Si el 65T8C sigue sin mostrar la dirección y el puerto y no está instalando una actualización, apágalo normalmente. Después, desenchúfalo y vuelve a encenderlo.
3. Cuando **Dirección IP y puerto** muestre ambos valores, conecta desde adb toolbox con la nueva dirección y el nuevo puerto de conexión.


<a id="aurzen-boom-air-debugging-toggle-stale"></a>

### El proyector indica que la depuración está activada, pero rechaza la conexión por red

Si antes desactivaste ADB con un comando en un Aurzen BOOM air (Google TV, Android 11, RTMA.250416.043), pero **Depuración USB** sigue apareciendo activada en Ajustes, prueba a desactivar y activar ese interruptor.

1. En las opciones para desarrolladores del proyector, desactiva y activa **Depuración USB** y reinicia el proyector.
2. Conecta el móvil y el proyector a la misma red Wi-Fi de confianza y [conecta por dirección y puerto](#section-3). En esta versión puedes probar el puerto 5555.

- [Ayuda oficial de BOOM air](https://aurzen.com/pages/aurzen-boom-air-projector-help-center)

<a id="connection-check"></a>

## Comprobar la conexión

1. En adb toolbox, comprueba que el televisor aparezca como **Conectado** en **Dispositivos**.
2. Toca el engranaje a la derecha del televisor y elige **Seleccionar este dispositivo**. Espera a que aparezca **Dispositivo seleccionado**.
3. Abre **Terminal**. En **Lista de dispositivos**, toca la tarjeta del terminal con el nombre de este dispositivo o cambia a su pestaña si ya está abierta. Introduce `pwd` y envíalo. Si muestra la ruta de una carpeta, aunque sea solo `/`, el terminal de ese dispositivo responde.
4. Si el comando no devuelve nada, consulta [qué hacer si no funcionan los comandos ADB](FAQ.md#faq-command-not-working).
5. Abre **Control remoto de TV** y pulsa un botón de dirección. Comprueba que se mueva la selección en el televisor.
