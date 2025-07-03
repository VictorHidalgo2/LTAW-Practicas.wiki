![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/LTAW_Portada.jpg)

# ÍNDICE

* [Documentación técnica](#Documentacion-técnica)
  * [1. login()](#1.-login())
  * [2. server.js](#2.-server.js)
  * [3. userChat.js](3.-userChat.js)
* [Manual de usuario](#Manual-de-usuario)
* [Mejoras](#Mejoras)

# DOCUMENTACIÓN TÉCNICA
La práctica consiste  en hacer una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador. La aplicación consiste en un programa servidor hecho en nodejs, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le enviará un mensaje de bienvenida, que sólo él verá, y aunciará al resto de participantes que se ha conectado alguien nuevo

## 1. login()

Cuando un usuario escribe su nombre y pulsa “Entrar”, la función `login()` recoge ese nombre y se lo envía al servidor para comprobar si está disponible. Si el servidor responde que todo va bien, la función carga la nueva página de chat: inserta el código JavaScript y el estilo CSS que necesita, y reemplaza el contenido de la pantalla por el chat, poniendo el nombre del usuario donde corresponde. Si el nombre no sirve (porque ya existe o está vacío), muestra un mensaje de error bajo el formulario para que el usuario lo vea y elija otro.

## 2. server.js

El servidor es el programa que recibe y envía información entre los navegadores. Primero expone la página de login y, cuando alguien pide entrar, revisa que el nombre sea único y válido. Si el nombre pasa la prueba, envía la página de chat al usuario.  
Una vez en el chat, cada navegador abre una “conexión viva” con el servidor. Cuando un usuario se conecta, el servidor guarda su nombre y avisos para todos los demás: “Se ha conectado X” y le envía un mensaje privado de bienvenida. Cada vez que alguien escribe algo, el servidor lo recibe y lo reenvía al canal general o, si es privado, solo al destinatario. Cuando un usuario se desconecta, el servidor avisa a los demás y actualiza la lista de personas conectadas.

## 3. userChat.js

Este código controla lo que el usuario ve y hace en la pantalla de chat. Mantiene en memoria los mensajes de cada conversación (el “canal general” y los privados). Cuando cambias de conversación, carga los mensajes guardados y actualiza el título y los contadores. Si escribes un mensaje y pulsas Enter o clicas el botón, el programa añade tu texto a la pantalla, envía el mensaje al servidor y baja el scroll para que siempre veas lo más reciente. Al mismo tiempo, escucha mensajes que llegan del servidor: si son avisos del sistema, los muestra con un estilo distinto; si son de otro usuario, los coloca en la conversación adecuada y marca cuántos mensajes nuevos no has leído en cada pestaña. 

# MANUAL DE USUARIO
1. Debes instalar Node.js en tu SO. Puedes instalarlo [aquí](https://nodejs.org/en)
2. Descarga la carpeta P3 y abre un terminal en la misma ubicación de P3.
3. Ejecuta en el terminal `node server.js` y abre el navegador en [https://localhost:8080/](https://localhost:8080/)

Para comenzar con el chat debes registrarte con un nombre de usuario. Si es un nombre ya usado, no t dejará avanzar.
![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/cap1_practica%203.png)
Una vez introducido el nombre, debemos pulsar en "LOGIN".

![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/cap2_practica%203.png)
Esta es la página principal del chat. Aquí se mostrarán todos los mensajes de los usuarios conectados y el servidor indicando conexiones y desconexiones. Se pueden enviar, como se mostrará más adelante, mensajes al servidor del tipo comando para mostrar ciertas funciones. Estos mensajes sólo serán visualizados por el usuario que lo ejecute.

![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/cap3_practica%203.png)
Aquí se pueden observar los comandos del servidor y su función. (Aunque el comando diga que no hay usuarios pero se observen dos es porque se han conectado posteriormente al envío del comando).

![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/cap4_practica%203.png)
Ahora se pueden observar los usuarios conectados en ese momento

![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/cap5_practica%203.png)

# MEJORAS
Se han añadido las siguientes mejoras: 
* Se muestran los usuarios conectados
* Se pueden enviar mensajes privados a otros usuarios pulsando sobre sus nombres en la barra lateral de usuarios conectados.
* Esos mismos mensajes no leídos quedan indicados mediante un pequeño índice sobre el nombre del usuario que te ha enviado un mensaje.

# AUTOR
Víctor Hidalgo Ortega

# LICENCIA
![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/P0/Logo-cc-by-sa.svg)