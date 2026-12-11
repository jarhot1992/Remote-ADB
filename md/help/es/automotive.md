<a id="tutorial-automotive"></a>

# Conectar una pantalla Android de coche

Conecta una pantalla Android de coche compatible con ADB por red a la zona Wi-Fi del móvil. Introduce su dirección IP y puerto en adb toolbox, selecciona la pantalla del coche y comprueba la conexión en Terminal.

[README](../../../README.md) · [Centro de ayuda](README.md) · [Preguntas frecuentes](FAQ.md) · [Guías](tutorials.md) · [Languages](../README.md)

## Índice de la guía

- [Antes de empezar](#preparation-title)
- [Conectar la pantalla del coche a la zona Wi-Fi del móvil](#section-1)
- [Activar la depuración y conectar](#section-2)
- [Comprobar la conexión](#connection-check)

Aparca antes de empezar. Si la pantalla Android del coche admite depuración por red, conéctala a la zona Wi-Fi del móvil. Conéctate desde adb toolbox y selecciona la pantalla del coche. Si en **Terminal** ves la ruta de una carpeta del dispositivo del coche, la conexión funciona.

<a id="preparation-title"></a>

## Antes de empezar

- Comprueba primero en las instrucciones del fabricante que la pantalla del coche admita depuración por red. Si solo tiene **Depuración USB**, pregunta al fabricante del vehículo si permite conectarse por red.
- Conecta primero la pantalla del coche a la zona Wi-Fi y después activa la depuración en la pantalla.
- Si muestra un código de emparejamiento, usa su dirección, puertos y código y sigue los [pasos de emparejamiento manual](remote-connection.md#section-2) desde el móvil. Si el fabricante admite conectar directamente por IP y puerto, sigue los pasos de esta guía.

Las pantallas de ajustes pueden variar según la versión del sistema. Usa la dirección IP, los puertos y el código de emparejamiento que aparecen en el dispositivo que quieres conectar.

<a id="section-1"></a>

## Conectar la pantalla del coche a la zona Wi-Fi del móvil

1. Activa la zona Wi-Fi del móvil.

2. En los ajustes de red de la pantalla del coche, selecciona la zona Wi-Fi, introduce la contraseña y conecta.


<a id="section-2"></a>

## Activar la depuración y conectar

1. Sigue las instrucciones del fabricante para activar la depuración por red con conexión directa.

2. Cuando la pantalla esté conectada a la zona Wi-Fi, consulta su IP en los ajustes de red. Usa el puerto indicado en sus ajustes o en las instrucciones del fabricante. Es habitual usar 5555.

3. En adb toolbox, abre **Dispositivos** y toca **Añadir nuevo dispositivo**. Elige **Conexión remota** y **Método universal** y toca **Continuar**.

4. En adb toolbox, desactiva **Código de emparejamiento**.

5. Introduce la dirección IP y el puerto de conexión de la pantalla del coche.

   ![Usa la dirección y el puerto de tu pantalla de coche.](../assets/tutorials/t20.webp)

   Usa la dirección y el puerto de tu pantalla de coche.

6. Toca **Conectar**.

7. Si la pantalla solicita autorización para depurar, elige **Permitir** en ella.

   Si sigue sin conectar, comprueba que la pantalla del coche siga conectada a la zona Wi-Fi del móvil. Revisa su IP actual y el puerto indicado por el fabricante. Si aparece un error de permisos insuficientes, consulta al fabricante o al administrador si ese modelo permite la depuración.


### No aparecen las opciones para desarrolladores en la pantalla del coche aunque toques varias veces el número de compilación

Algunos vehículos con Android Automotive OS requieren autorización del fabricante para acceder a las opciones para desarrolladores.

1. Consulta las instrucciones del fabricante para saber si tu modelo restringe las opciones para desarrolladores o ADB.
2. Si ese dispositivo solo permite depurar a personal autorizado, pide ayuda al fabricante o a un servicio técnico autorizado.

- [Documentación de Android Automotive sobre la depuración autorizada por el fabricante](https://source.android.com/docs/automotive/security/secure_dev_options)

<a id="connection-check"></a>

## Comprobar la conexión

1. Vuelve a **Dispositivos** en adb toolbox y comprueba que la pantalla del coche muestre **Conectado**.
2. Toca el engranaje a la derecha de la pantalla del coche y elige **Seleccionar este dispositivo**. Espera a que aparezca **Dispositivo seleccionado**.
3. Abre **Terminal**. En **Lista de dispositivos**, toca la tarjeta del terminal con el nombre de este dispositivo o cambia a su pestaña si ya está abierta. Introduce `pwd` y envíalo. Si muestra la ruta de una carpeta, aunque sea solo `/`, el terminal de ese dispositivo responde.
4. Si el comando no devuelve nada, consulta [qué hacer si no funcionan los comandos ADB](FAQ.md#faq-command-not-working).
