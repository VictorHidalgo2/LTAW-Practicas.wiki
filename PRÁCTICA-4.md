![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/LTAW_Portada.jpg)

# ÍNDICE

* [Documentación técnica](#Documentacion-técnica)
  * [main.js: servidor y backend de Electron](#mainjs-servidor-y-backend-de-electron)
  * [renderer.js: interfaz de administración en Electron](#rendererjs-interfaz-de-administración-en-electron)
  * [renderer_UI.js: UI de chat y envío de mensajes](#renderer_uijs-ui-de-chat-y-envío-de-mensajes)
* [Manual de usuario](#Manual-de-usuario)

# DOCUMENTACIÓN TÉCNICA
La práctica consiste en convertir el servidor de Chat de la práctica 3 en una aplicación Electron nativa. Debe tener una interfaz gráfica que muestre la siguiente información:
* Versión de node
* Versión de Electron
* Versión de Chrome
* URL a la que se deben conectar los clientes para chatear
* Mostrar los mensajes que llegan al servidor, del resto de usuarios
* Botón de pruebas para enviar un mensaje a todos los clientes conectados
* La URL a la que se conectan los clientes deberá obtener la dirección IP de la máquina en la que se está ejecutando (no valdría dejar la url "cableada" en una cadena)

## main.js: servidor y backend de Electron

- Carga `userChat.html` y mantiene `clients`.  
- POST `/login` valida nombres y sirve el HTML de chat.  
- Socket.io maneja:
  - `connect_login`: registra clientes, notifica al chat general y actualiza la UI de Electron.  
  - `disconnect`: elimina clientes, avisa al resto y refresca la lista.  
  - `message`: reparte mensajes generales o privados y ejecuta comandos especiales.  
- Comandos especiales: `/help`, `/list`, `/hello`, `/date`.  
- Crea ventana Electron (1200×750) que, al cargarse, envía al renderer la lista de usuarios y la IP:PUERTO.  
- IPC `serverMess`: recibe mensajes desde el renderer y los emite a todos los clientes.

## renderer.js: interfaz de administración en Electron

- Al `DOMContentLoaded` muestra versiones de Node/Chrome/Electron y pide info de conexión.  
- Gestiona IPC entrantes:
  - `usersCon`: actualiza contador y lista de usuarios.  
  - `genChat`: añade mensajes al chat general.  
  - `conectionInformation`: muestra la URL `http://host:port`.  
- Permite al server enviar mensajes via `ipcRenderer.invoke('serverMess', msg)`.  
- Captura tecla Enter y botones `sendButton`/`testButton` para enviar texto.

## renderer_UI.js: UI de chat y envío de mensajes

Este script corre en el contexto de la ventana de chat y formatea los mensajes del server.

- getDate(): devuelve hora actual en `hh:mm`.

- sendMessage(message):  
  1. Genera un bloque HTML con autor server y hora (`getDate()`).  
  2. Añade el bloque a `smallChatDivDiv` y hace scroll al fondo.  
  3. Invoca `electron.ipcRenderer.invoke('serverMess', message)` para propagar el texto.

- sendComplexMessage():  
  - Lee y valida `inputTextServer`.  
  - Llama a `sendMessage()` y limpia el campo.

- Listeners de usuario:  
  - Tecla Enter  `sendComplexMessage()`  
  - `sendButton`  `sendComplexMessage()`  
  - `testButton`  `sendMessage('Este es un mensaje de prueba')`

# MANUAL DE USUARIO
1. Al igual que en la práctica anterior, debes instalar node
2. Abre un terminal y ve a la ubicación de la práctica
3. Debes descargarte las dependencias mediante el comando `npm install` 
4. Después ejecuta el comando `npm start`
Una vez ejecutado aparecerá la aplicación:
![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/cap1_practica%204.png)

Mediante la url del lateral, los usuarios se pueden conectar igual que en la práctica anterior y el servidor puede mandar mensajes mediante la barra inferior y el botón test sirve para mandar mensajes de prueba
![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/cap2_practica%204.png)

# AUTOR
Víctor Hidalgo Ortega

# LICENCIA
![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/P0/Logo-cc-by-sa.svg)