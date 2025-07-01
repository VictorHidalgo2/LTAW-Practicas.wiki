![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/LTAW_Portada.jpg)

# ÍNDICE

* [Documentación técnica](#Documentacion-técnica)
* [Manual de usuario](#Manual-de-usuario)
* [Mejoras](#Mejoras)

# DOCUMENTACIÓN TÉCNICA
La práctica consiste  en hacer una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador. La aplicación consiste en un programa servidor hecho en nodejs, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le enviará un mensaje de bienvenida, que sólo él verá, y aunciará al resto de participantes que se ha conectado alguien nuevo

Para el intercambio de datos entre los clientes y el servidor se utilizará la biblioteca socket.io. Además, la aplicación web se desarrollará utilizando el paquete express de Node

Cada mensaje enviado por uno de los participantes será visible para el resto. El servidor se encargará de esta tarea. Además, el servidor responderá a estos comandos especiales. La respuesta sólo la verá el cliente que haya enviado el comando (El resto NO lo verán)

/help: Mostrará una lista con todos los comandos soportados
/list: Devolverá el número de usuarios conectados
/hello: El servidor nos devolverá el saludo
/date: Nos devolverá la fecha
Cuando el servidor detecta que llega un mensaje que empieza por el carácter '/', lo interpretará como un comando y lo procesará (pero no lo enviará al resto de usuarios del chat). El resto de mensjaes que no sean comandos sí los re-enviará a los participantes del chat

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