<a id="tutorial-local-connection"></a>

# Conectar este móvil

Empareja y conecta este móvil si tiene Android 11 o posterior y admite depuración inalámbrica. Consulta cómo introducir el código desde la notificación, conectar y seleccionar el dispositivo y volver a conectarlo si se desconecta.

[README](../../../README.md) · [Centro de ayuda](README.md) · [Preguntas frecuentes](FAQ.md) · [Guías](tutorials.md) · [Languages](../README.md)

## Índice de la guía

- [Antes de empezar](#preparation-title)
- [Activar la depuración inalámbrica](#section-1)
- [Introducir el código de emparejamiento](#section-2)
- [Usar un puerto fijo al emparejar (opcional)](#tcpip-on-pairing)
- [Fijar el puerto de un dispositivo conectado (opcional)](#tcpip-connected-device)
- [Volver a conectar después de reiniciar](#tcpip-reconnect)
- [Comprobar la conexión](#connection-check)

Si tu móvil tiene Android 11 o posterior y **Depuración inalámbrica**, puedes emparejarlo y conectarlo sin ordenador. Cuando aparezca **Conectado** en **Dispositivos** de adb toolbox, selecciónalo para ejecutar comandos o abrir herramientas.

Si no aparece ese interruptor o prefieres usar un ordenador, consulta [cómo activar la depuración inalámbrica desde un ordenador](open-wireless-debugging.md). Para usar el mismo puerto en las siguientes conexiones, sigue los pasos de puerto fijo de esta guía.

<a id="preparation-title"></a>

## Antes de empezar

- El móvil debe tener Android 11 o posterior y **Depuración inalámbrica**.
- Conecta el móvil a Wi-Fi.
- Permite las notificaciones de adb toolbox para introducir el código de emparejamiento desde el panel de notificaciones.

Las pantallas de ajustes pueden variar según la versión del sistema. Usa la dirección IP, los puertos y el código de emparejamiento que aparecen en el dispositivo que quieres conectar.

<a id="section-1"></a>

## Activar la depuración inalámbrica

1. En los ajustes del móvil, abre **Información del teléfono**.

   ![Busca Información del teléfono en Ajustes.](../assets/tutorials/t1.webp)

   Busca Información del teléfono en Ajustes.

2. Toca **Número de compilación** varias veces hasta que Android indique que las opciones para desarrolladores están activadas.

   ![Toca varias veces Build number (Número de compilación).](../assets/tutorials/t2.webp)

   Toca varias veces Build number (Número de compilación).

3. Vuelve a **Ajustes → Sistema → Opciones para desarrolladores**. Si no aparece en **Sistema**, busca **Opciones para desarrolladores** en Ajustes.

   ![Abre Developer options (Opciones para desarrolladores).](../assets/tutorials/t3.webp)

   Abre Developer options (Opciones para desarrolladores).

4. Si el móvil te pide activar **Depuración USB** o **Permitir depuración ADB en modo de solo carga**, hazlo antes de activar la depuración inalámbrica.

   ![Busca el interruptor de depuración USB en los ajustes de depuración.](../assets/tutorials/t4.webp)

   Busca el interruptor de depuración USB en los ajustes de depuración.

5. Abre **Depuración inalámbrica** y actívala.

   ![Activa Wireless debugging (Depuración inalámbrica).](../assets/tutorials/t5.webp)

   Activa Wireless debugging (Depuración inalámbrica).


<a id="section-2"></a>

## Introducir el código de emparejamiento

1. En adb toolbox, abre **Dispositivos** y toca **Añadir nuevo dispositivo**.

2. Elige **Conexión local** y **Shizuku** y toca **Continuar**.

3. Toca **Conectar** en la guía de conexión de adb toolbox. **Habilitar TCP/IP 5555 (recomendado)** está activado de forma predeterminada. Tras emparejar y conectar, la aplicación intentará usar el puerto fijo 5555.

4. Si la aplicación solicita acceso a la red local, toca **Permitir acceso** y acepta la solicitud de Android. La configuración continúa al volver a adb toolbox; no necesitas tocar **Conectar** otra vez.

5. Si adb toolbox muestra **Permitir notificaciones**, toca **Aceptar**. Tras tocar **Permitir** en la solicitud de Android, vuelve a la guía de conexión de adb toolbox y toca **Conectar** otra vez.

6. En las instrucciones de emparejamiento, toca **Aceptar** para abrir los ajustes de depuración inalámbrica del móvil.

7. Toca **Vincular dispositivo con código de vinculación** y deja la pantalla abierta.

   ![El número de seis dígitos es el código de emparejamiento.](../assets/tutorials/t6.webp)

   El número de seis dígitos es el código de emparejamiento.

8. Desliza hacia abajo para abrir el panel de notificaciones y despliega la notificación **Emparejamiento inalámbrico** de adb toolbox. Toca **Introducir código de emparejamiento**, escribe los seis dígitos que acabas de ver y toca el icono de enviar.

   Si no aparece la notificación, [consulta qué hacer si aparece el código pero no la notificación](device-debugging-restrictions.md#pairing-notification-missing). Si el código falla de inmediato, [obtén un código nuevo](device-debugging-restrictions.md#pairing-code-fails).

   ![Introduce el código en la notificación y toca el icono de enviar.](../assets/tutorials/t7.webp)

   Introduce el código en la notificación y toca el icono de enviar.

9. Cuando aparezca **Emparejamiento exitoso**, vuelve a **Dispositivos** en adb toolbox y espera a que este móvil muestre **Conectado**.

   Si el emparejamiento se completa pero el móvil no conecta, ve a [Comprobar la conexión](#connection-check) y sigue los pasos de reconexión del modo que aparezca en **Dispositivos**.

10. Toca el engranaje a la derecha del nombre del móvil y elige **Seleccionar este dispositivo**. Cuando aparezca **Dispositivo seleccionado**, [ejecuta un comando](#connection-check) para comprobar la conexión.


<a id="tcpip-on-pairing"></a>

## Usar un puerto fijo al emparejar (opcional)

1. En **Dispositivos**, toca **Añadir nuevo dispositivo** y elige **Conexión local → Shizuku → Continuar**.

2. Comprueba que **Habilitar TCP/IP 5555 (recomendado)** esté activado en la guía. Está activado de forma predeterminada.

3. Toca **Conectar** y sigue los [pasos de emparejamiento desde la notificación](#section-2). Tras conectar, la aplicación intentará cambiar al puerto fijo.


- Si el cambio al puerto 5555 se completa, usa ese puerto la próxima vez. Normalmente tendrás que abrirlo de nuevo después de reiniciar el móvil. Esta opción está activada de forma predeterminada en la guía de emparejamiento desde la notificación.

<a id="tcpip-connected-device"></a>

## Fijar el puerto de un dispositivo conectado (opcional)

1. En **Dispositivos**, busca el dispositivo que quieres configurar, toca el engranaje de la derecha y elige **Seleccionar este dispositivo**.

2. Abre de nuevo el menú del engranaje a la derecha del dispositivo y toca **Habilitar/restablecer puerto de depuración TCP/IP**.

3. Introduce `5555` como puerto y confirma.

4. Espera a que adb toolbox vuelva a conectarse automáticamente.

5. Cuando aparezca **Conectado**, abre el menú del engranaje de la derecha y vuelve a tocar **Seleccionar este dispositivo**.


<a id="tcpip-reconnect"></a>

## Volver a conectar después de reiniciar

1. Si usabas el puerto fijo 5555, normalmente tendrás que abrirlo de nuevo tras reiniciar el móvil. Si admite depuración inalámbrica, sigue los [pasos de emparejamiento desde la notificación](#section-2). También puedes conectarlo a un ordenador con un cable USB de datos y seguir los [pasos de configuración desde el ordenador](open-wireless-debugging.md#run-tool).

2. Si falla el cambio al puerto fijo, desactiva **Habilitar TCP/IP 5555 (recomendado)** en la configuración de emparejamiento y sigue los [pasos desde la notificación](#section-2). Mantén activadas Wi-Fi y la depuración inalámbrica y usa el puerto de conexión actual de su pantalla principal.

   ![En IP address & Port (Dirección IP y puerto), el número que sigue a los dos puntos es el puerto de conexión.](../assets/tutorials/t21.webp)

   En IP address & Port (Dirección IP y puerto), el número que sigue a los dos puntos es el puerto de conexión.


<a id="connection-check"></a>

## Comprobar la conexión

1. Abre **Terminal**. En **Lista de dispositivos**, toca la tarjeta del terminal con el nombre de este dispositivo o cambia a su pestaña si ya está abierta. Introduce `pwd` y envíalo. Si muestra la ruta de una carpeta, aunque sea solo `/`, el terminal de ese dispositivo responde.
2. Si el comando no devuelve nada, consulta [qué hacer si no funcionan los comandos ADB](FAQ.md#faq-command-not-working).

### Si no puedes conectar

#### Aparece «Modo de emparejamiento» en Dispositivos

1. Mantén activadas Wi-Fi y la depuración inalámbrica. Anota la dirección IP y el puerto de conexión de la pantalla principal de depuración inalámbrica del móvil.
2. En adb toolbox, elige **Añadir nuevo dispositivo → Conexión local → Método universal → Continuar**.
3. Mantén activado **Código de emparejamiento** y desactiva **Habilitar TCP/IP 5555 (recomendado)**. Como el emparejamiento anterior sigue siendo válido, no necesitas introducir el código.
4. Introduce la dirección IP y el puerto de conexión que has anotado y toca **Conectar**. No necesitas tocar **Emparejar** otra vez.
5. Si aparece `unauthorized`, consulta los [pasos de autorización ADB](FAQ.md#faq-unauthorized-device) y vuelve a [introducir el código de emparejamiento](#section-2).

#### En Dispositivos aparece «Modo inalámbrico TCP/IP» con el puerto 5555

1. En **Dispositivos** de adb toolbox, toca **Añadir nuevo dispositivo** y elige **Conexión local → Método universal → Continuar**.
2. Desactiva **Código de emparejamiento**.
3. Usa `127.0.0.1` como dirección IP y `5555` como puerto de conexión.
4. Toca **Conectar**.

#### Falla el cambio a TCP/IP 5555

1. Vuelve a la configuración de Shizuku y desactiva **Habilitar TCP/IP 5555 (recomendado)**.
2. Mantén activadas Wi-Fi y la depuración inalámbrica y sigue los pasos para [introducir el código de emparejamiento](#section-2) y volver a conectar.

#### Falla la reconexión automática después de fijar el puerto de un dispositivo conectado

1. Toca **Añadir nuevo dispositivo**. Elige **Conexión local** para este móvil o **Conexión remota** para otro dispositivo.
2. Elige **Método universal**, toca **Continuar** y desactiva **Código de emparejamiento**.
3. Para este móvil, introduce `127.0.0.1`. Para otro dispositivo, usa la dirección IP de sus ajustes de Wi-Fi.
4. Introduce `5555` como puerto de conexión y toca **Conectar**.
