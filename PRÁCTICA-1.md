![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/LTAW_Portada.jpg)

# ÍNDICE

* [Documentación técnica](#Documentacion-técnica)
  * [Servidor (Back-end)](#Servidor-(Back-end))
  * [Front-end](#Front-end)
* [Manual de usuario](#Manual-de-usuario)
* [Mejoras](#Mejoras)

# DOCUMENTACIÓN TÉCNICA

La práctica consiste en crear una **tienda online** que sea lanzada al navegador mediante un servidor. He decidido crear la tienda en base a lo que sería una tienda de venta de figuras funko. A continuación se describe cómo se ha realizado cada una de las partes (**servidor** y **front-end**). 

## Servidor (Back-end)
Para la construcción del servidor hemos utilizado **Nodejs** con los módulos **http**, **fs** y **path**. El servidor se encuentra en el archivo *tienda.js*. El servidor escucha en el puerto 8001 de la máquina y espera peticiones para servir los recursos que se soliciten. En caso de no estar disponible alguno de los recursos, este lanzará la página de error (*error.html*). 
Después de declarar los módulos y el puerto, una función se encarga de imprimir en la pantalla del terminal el tipo de recurso que se solicita en función de la extensión del recurso. Luego se crea el servidor y se queda escuchando en el puerto a que le lleguen más peticiones.

## Front-end
El **front-end** es la parte vistosa y creativa de la pŕactica. Como se ha descrito anteriormente, el front-end es una tienda online de venta de funko llamada **SUPERFUNKO** que puede verse en el archivo *front-end.html*. Una vez se carga a la página, visualizando su contenido, se puede acceder a los tres productos que se presentan en la página principal. Cada uno tiene su propia página (*producto1.html*, *producto2.html* y *producto3.html*) que tiene una descripción del producto, su precio y un enlace de vuelta a la página principal. Tanto el estilo de la página principal como el de cada una de las páginas de los productos viene dado por el archivo *front-end.css*.

# MANUAL DE USUARIO
Para comenzar con la ejecución del servidor (back-end) lo primero es ejecutar *tienda.js*. Debemos escribir en el terminal, en la ubicación donde se encuentre el servidor, lo siguiente:

`node tienda.js`

Al ejecutar la orden, nuestro servidor quedará escuchando las peticiones en el puerto 8001.

![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/captura_server.png)

Al introducir la url dada por la orden en el navegador:
1. En el terminal aparecerán los recursos solicitados por el navegador y dados por el servidor
2. En el navegador podremos ver, si no hay errores, la página principal (front-end).
En el caso de haber algún error en la solicitud de algún recurso, el servidor lanzará la página *error.html* donde aparecerá un mensaje de error, indicando que algo no ha ido bien y el recurso que falta. Una vez implementado el recurso de nuevo, la página principal podrá verse correctamente

| ![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/captura_solicitudes.png) | <img src="https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/captura_front-end.png" width = "800px"/> |
|-----------|-----------|

Si se hace click sobre la imagen de cualquiera de los productos, se le solicitará al servidor una nueva página que te lleve a la pagina *productoX.html* siendo *X* el número del producto, en función del producto seleccionado. Si no falta ningún recurso, la solicitud se verá así:

<img src="https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/captura_producto.png" width = "700px"/>

También, las páginas de los productos tienen un enlace de vuelta a la página principal.

# MEJORAS

# AUTOR
Víctor Hidalgo Ortega

# LICENCIA
![](https://github.com/VictorHidalgo2/LTAW-Practicas/blob/main/P0/Logo-cc-by-sa.svg)