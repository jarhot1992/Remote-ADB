<a id="tutorial-remote-connection"></a>

# Conectar otro móvil o tableta

Conecta otro móvil o tableta Android por Wi-Fi desde adb toolbox. La primera vez, consulta el código de emparejamiento y los puertos en el otro dispositivo. Si el emparejamiento anterior sigue siendo válido, puedes volver a conectar directamente.

[README](../../../README.md) · [Centro de ayuda](README.md) · [Preguntas frecuentes](FAQ.md) · [Guías](tutorials.md) · [Languages](../README.md)

## Índice de la guía

- [Antes de empezar](#preparation-title)
- [Activar la depuración inalámbrica en Android 11 o posterior](#section-1)
- [Introducir los datos de emparejamiento y conectar](#section-2)
  - [Volver a conectar un dispositivo ya emparejado](#already-paired)
- [Activar la depuración inalámbrica desde un ordenador (Android 5.0 o posterior)](#section-3)
- [Comprobar la conexión](#connection-check)

Activa la depuración en el móvil o la tableta Android de destino y conéctate por Wi-Fi desde adb toolbox en tu móvil. Cuando el otro dispositivo aparezca como **Conectado**, toca su engranaje y elige **Seleccionar este dispositivo**.

Si tiene **Depuración inalámbrica**, [conéctalo con un código de emparejamiento](#section-1). Si no aparece el interruptor o prefieres usar un ordenador, consulta [cómo activar la depuración inalámbrica desde un ordenador](open-wireless-debugging.md).

<a id="preparation-title"></a>

## Antes de empezar

- Conecta ambos dispositivos a la misma red Wi-Fi. Las redes de invitados pueden bloquear la comunicación entre dispositivos.
- En el otro dispositivo, abre **Ajustes → Información del teléfono** o **Información de la tableta** para consultar la versión de Android. Comprueba si tiene **Depuración inalámbrica**.

Las pantallas de ajustes pueden variar según la versión del sistema. Usa la dirección IP, los puertos y el código de emparejamiento que aparecen en el dispositivo que quieres conectar.

<a id="section-1"></a>

## Activar la depuración inalámbrica en Android 11 o posterior

1. En el otro móvil o tableta, abre Ajustes y entra en **Información del teléfono** o **Información de la tableta**.

   ![Abre Información del teléfono en el móvil de destino.](../assets/tutorials/t1.webp)

   Abre Información del teléfono en el móvil de destino.

2. Toca **Número de compilación** varias veces hasta que Android active las opciones para desarrolladores.

   ![Toca varias veces el número de compilación.](../assets/tutorials/t2.webp)

   Toca varias veces el número de compilación.

3. Vuelve a Ajustes y abre **Opciones para desarrolladores**. Si no las encuentras, usa el buscador de Ajustes.

   ![Abre Developer options (Opciones para desarrolladores).](../assets/tutorials/t3.webp)

   Abre Developer options (Opciones para desarrolladores).

4. Abre **Depuración inalámbrica**. Activa también **Depuración USB** si el móvil lo solicita.

   ![La depuración USB y la inalámbrica están en Opciones para desarrolladores.](../assets/tutorials/t4.webp)

   La depuración USB y la inalámbrica están en Opciones para desarrolladores.

5. Activa la depuración inalámbrica y anota la dirección IP y el puerto de conexión de su pantalla principal.

   ![Usa la dirección IP y el puerto de conexión que aparecen en IP address & Port para rellenar los datos de conexión.](../assets/tutorials/t5.webp)

   Usa la dirección IP y el puerto de conexión que aparecen en IP address & Port para rellenar los datos de conexión.


<a id="section-2"></a>

## Introducir los datos de emparejamiento y conectar


### Primer emparejamiento o emparejamiento anterior no válido

1. En el otro móvil o tableta, toca **Vincular dispositivo con código de vinculación**. Anota el puerto y el código de emparejamiento y deja la ventana abierta.

2. En tu móvil, abre adb toolbox, entra en **Dispositivos** y toca **Añadir nuevo dispositivo**.

3. Elige **Conexión remota** y **Método universal** y toca **Continuar**.

4. Activa **Código de emparejamiento** y desactiva **Habilitar TCP/IP 5555 (recomendado)**. Usa el puerto de conexión que acabas de consultar.

5. En adb toolbox de tu móvil, introduce la dirección IP y el **Puerto de conexión** de la pantalla **Depuración inalámbrica** del otro dispositivo. Introduce también el **Puerto de emparejamiento** y el código de seis dígitos de su pantalla de emparejamiento. Mantén esa pantalla abierta en el otro dispositivo mientras rellenas los datos en tu móvil.

   ![El puerto de conexión está en la pantalla principal de depuración inalámbrica; el puerto de emparejamiento está en la pantalla del código.](../assets/tutorials/t9.webp)

   El puerto de conexión está en la pantalla principal de depuración inalámbrica; el puerto de emparejamiento está en la pantalla del código.

6. En tu móvil, toca **Emparejar** y espera a que aparezca **Dispositivo emparejado. Ya puedes conectarte.** Después toca **Conectar** en la misma pantalla.

   Si falla el emparejamiento, [vuelve a abrir la pantalla para obtener un código nuevo](device-debugging-restrictions.md#pairing-code-fails).

7. Vuelve a **Dispositivos** y comprueba que el otro dispositivo aparezca como **Conectado**. Si solo aparece emparejado, consulta [qué hacer si está emparejado, pero no conecta](device-debugging-restrictions.md#adb-paired-no-connection).


<a id="already-paired"></a>

### Volver a conectar un dispositivo ya emparejado

1. En la pantalla principal de **Depuración inalámbrica** del otro dispositivo, consulta la dirección IP y el puerto de conexión actuales.

2. En adb toolbox, elige **Añadir nuevo dispositivo → Conexión remota → Método universal → Continuar**.

3. Mantén activado **Código de emparejamiento** y desactiva **Habilitar TCP/IP 5555 (recomendado)**. Introduce la dirección IP y el puerto de conexión. No necesitas volver a introducir el código de emparejamiento.

4. Toca **Conectar**. Si aparece `unauthorized`, sigue los [pasos de autorización ADB](FAQ.md#faq-unauthorized-device) y vuelve a emparejarlo después.


- Si alguno cambió de red Wi-Fi o el otro dispositivo se reinició, vuelve a conectarte con la [dirección y el puerto actuales](device-debugging-restrictions.md#adb-reconnect-after-network).
- Si aparece como no autorizado, consulta [cómo autorizar el dispositivo](FAQ.md#faq-unauthorized-device).

<a id="section-3"></a>

## Activar la depuración inalámbrica desde un ordenador (Android 5.0 o posterior)

1. Este método también sirve para móviles compatibles con ADB que tengan Android 11 o posterior. Prepara un cable USB de datos y sigue los [pasos para activar la depuración inalámbrica desde un ordenador](open-wireless-debugging.md): descarga la aplicación del ordenador, autoriza la conexión y activa la depuración. Después, vuelve a adb toolbox para conectarte. No necesitas instalar ADB por separado ni introducir comandos.


[Guías](open-wireless-debugging.md)


<a id="connection-check"></a>

## Comprobar la conexión

1. En **Dispositivos** de adb toolbox, busca el móvil o la tableta que acabas de conectar.
2. Toca el engranaje a la derecha del nombre del dispositivo y elige **Seleccionar este dispositivo**. Espera a ver **Dispositivo seleccionado** antes de abrir una herramienta.
3. Abre **Terminal**. En **Lista de dispositivos**, toca la tarjeta del terminal con el nombre de este dispositivo o cambia a su pestaña si ya está abierta. Introduce `pwd` y envíalo. Si muestra la ruta de una carpeta, aunque sea solo `/`, el terminal de ese dispositivo responde.
4. Si el comando no devuelve nada, consulta [qué hacer si no funcionan los comandos ADB](FAQ.md#faq-command-not-working).
5. Para ver un vídeo del otro dispositivo, [ábrelo desde Archivos del dispositivo y reprodúcelo en el navegador](FAQ.md#faq-photos-and-videos) sin descargarlo antes.

### Si no puedes conectar

#### El dispositivo no conecta después de volver a activar la depuración inalámbrica

1. Consulta de nuevo el puerto de conexión en la pantalla principal de **Depuración inalámbrica**. Puede haber cambiado.
2. Introduce el puerto de conexión actual en adb toolbox y toca **Conectar**. Si el emparejamiento sigue siendo válido, no necesitas repetirlo.

#### La conexión configurada con el ordenador deja de funcionar tras reiniciar el móvil

1. Vuelve a conectar el móvil al ordenador con un cable USB de datos.
2. En el ordenador, abre de nuevo [Open Wireless Debugging](open-wireless-debugging.md#run-tool). Autoriza la depuración en el móvil, selecciónalo en la aplicación del ordenador y haz clic en **Enable wireless debugging**.
