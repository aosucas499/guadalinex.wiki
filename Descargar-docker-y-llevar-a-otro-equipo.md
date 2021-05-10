Si tienes problemas en el equipo conectado a la pizarra para descargar el docker (paquete que contiene los drivers y programas smartboard) puedes descargarlo en otro dispositivo con una conexión a Internet mejor y llevarlo al centro. Los pasos a seguir son los siguientes:

1. Ejecuta la aplicación [apps-guadalinex-20](https://github.com/aosucas499/guadalinex/wiki/Apps-guadalinex20) y selecciona la opción "Instalar Docker". Cuando la instalación finalice no olvides reiniciar el sistema.

![](https://github.com/aosucas499/guadalinex/blob/main/im%C3%A1genes/VirtualBox_guadalinex%2020.png)

2. El primer paso es descargar la imagen docker en el equipo con buena conexión. Para ello lanzaremos una terminal e introduciremos el siguiente comando:

`docker pull aosucas499/smartdre`

![](https://github.com/aosucas499/guadalinex/blob/main/im%C3%A1genes/docker%20pull.png)

3. Cuando finalice la descarga, vamos a copiar la imagen docker en un archivo que puedas llevarte en un usb o subirlo a la nube y descargarlo en el equipo de la pizarra.
Para ello lanzaremos una terminal e introduciremos el siguiente comando:

`docker save aosucas499/smartdre:latest > smartdre.tar`

4. El anterior archivo "smartdre.tar" que encontraremos en la carpeta personal del sistema, (Lugares/Carpeta personal) lo guardaremos en un pendrive o lo subiremos a la nube. 

5. En este paso ya estaremos en el PC del centro que está conectado a la pizarra "SMARTBoard". Descargaremos el archivo "smartdre.tar" si lo subimos a la nube o lo copiaremos en la carpeta personal del PC si lo hemos traído en un pendrive.

6. Volvemos en este PC a realizar el paso 1.  Ejecuta la aplicación [apps-guadalinex-20](https://github.com/aosucas499/guadalinex/wiki/Apps-guadalinex20) y selecciona la opción "Instalar Docker". Cuando la instalación finalice no olvides reiniciar el sistema.

![](https://github.com/aosucas499/guadalinex/blob/main/im%C3%A1genes/VirtualBox_guadalinex%2020.png)

7. Vamos a restaurar la imagen docker con el archivo que hemos depositado en este sistema. Para ello lanzaremos una terminal e introduciremos el siguiente comando:

`docker load -i smartdre.tar`

![](https://github.com/aosucas499/guadalinex/blob/main/im%C3%A1genes/docker%20load.png)

8. Ya tendremos la imagen en el sistema, solo nos queda lanzar otra vez la aplicación [apps-guadalinex-20](https://github.com/aosucas499/guadalinex/wiki/Apps-guadalinex20) y seleccionar la opción "Instalar drivers pizarras Smartboard-incluída SB480". Cuando la instalación finalice no olvide reiniciar el sistema.

![](https://github.com/aosucas499/guadalinex/blob/main/im%C3%A1genes/install%20smartdre.png)




