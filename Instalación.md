# Instrucciones de instalación de la ISO.

1. Descargar la imagen y grabarla con el programa [etcher](https://www.balena.io/etcher/).

2. Configurar la bios del dispositivo para que arranque desde el usb. (compatible con sistemas EFI)

3. Pulsar en la primera opción que aparece en el grub "EducaANDOS dre unofficial"

![](https://github.com/aosucas499/guadalinex/raw/main/im%C3%A1genes/educaandos_grub.png)

4. Cuando arranque el sistema, use el usuario "admin" y contraseña "root".

![](https://github.com/aosucas499/guadalinex/raw/main/im%C3%A1genes/educaandos_user.png)

5. Dirígase al menú aplicaciones, herramientas del sistema y pulse en "Instalación del sistema".

![](https://github.com/aosucas499/guadalinex/raw/main/im%C3%A1genes/educaandos_install.png)

6. Aparecerá una terminal que pedirá la contraseña del usuario "admin", introduzca la contraseña "root" y pulse la tecla "Enter".

![](https://github.com/aosucas499/guadalinex/raw/main/im%C3%A1genes/educaandos_terminal.png)

7. Aparecerá el instalador del sistema, configure su ubicación, el teclado y en las particiones del disco puede seleccionar la opción automática "borrar disco" para que el instalador borre su disco y configure las particiones necesarias o seleccionar la opción manual si dispone de los conocimientos necesarios sobre particionado e instalación en Linux. 

![](https://github.com/aosucas499/guadalinex/blob/main/im%C3%A1genes/educaandos_partition.png)

8. En el apartado "usuarios" cree su usuario con el nombre y contraseña que prefiera, al terminar la instalación el usuario "admin" será eliminado y el usuario creado en este apartado será el usuario único del sistema con privilegios de administrador.

**AVISO**

 Si usa como nombre de usuario "usuario", perderá los privilegios de administrador "root". No es posible usar como nuevo nombre de usuario "admin" ya que es el usuario predeterminado de la instalación.

![](https://github.com/aosucas499/guadalinex/blob/main/im%C3%A1genes/educaandos_users.png)

9. Por último en el apartado "resumen", compruebe que todo está como desea y pulse en instalar.

![](https://github.com/aosucas499/guadalinex/blob/main/im%C3%A1genes/educaandos_resumen.png)

10. Espere a que termine la instalación y reinicie o apague el sistema. 

11. Desconecte el usb del PC y enciéndalo, sino ha habido ningún fallo debería de tener el sistema EducaAndOS instalado en su sistema.

12. Cualquier error no dude en comunicarlo en el siguiente apartado [issues](https://github.com/aosucas499/guadalinex/issues)



