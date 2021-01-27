# INSTALACIÓN MOODLE EN LOCAL A TRAVÉS DE WORDPRESS
## **Pasos Previos a la Instalación:**
**Requisitos máquina física**
- 200 MB de disco duro.
- Un procesador de 2Ghz
- Como mínimo 512 MB de almacenamiento. 1 GB es lo más recomendado, y 8 GB para un servidor.

**Como vamos a instalarlo a través de Wordpress necesitamos una base de datos, lo haremos con PhpMyAdmin a través de XAMPP, a continuación dejo el enlace de la Wiki anterior sobre la instalación de XAMPP**

https://github.com/NolePlay/UF3_A4_wordpress/wiki

## **Preparación Moodle**
Lo primero es ir a la página oficial de descarga del Moodle --> (Enlace) https://download.moodle.org/

Si estamos en Windows nos descargamos la versión más reciente que sea estable en formato **.zip**

Si estamos en Linux hacemos lo mismo pero con la versión del formato **.tgz**

![](https://github.com/NolePlay/UF4_A01_Moodle_NoelDeTena/blob/main/Descargar%20Moodle.PNG)

Una vez esté descargado y descomprimido metemos esa carpeta en **C:/xampp/htdocs** (Le podemos cambiar el nombre a la carpeta, es opcional) La mía se llama **moodle_noel**

![](https://github.com/NolePlay/UF4_A01_Moodle_NoelDeTena/blob/main/htdocs-moodle.PNG)

## **Configuración PhpMyAdmin (base de datos)**
Lo primero es ejecutar los servicios **Apache** y **MySQL** del XAMPP para poder acceder a la base de datos.

Luego escribimos en el navegador favorito **localhost/**, le damos enter y nos saldrá la página principal de PhpMyAdmin.

![](https://github.com/NolePlay/UF4_A01_Moodle_NoelDeTena/blob/main/PhpMyAdmin-localhost.PNG)

A continuación lo único que hay que hacer es crear la base de datos. Para eso vamos a PhpMyAdmin y una vez dentro vamos a **Bases de datos** y creamos la nuestra, a poder ser con el mismo nombre que a carpeta que hemos movido a **htdocs**.

![](https://github.com/NolePlay/UF4_A01_Moodle_NoelDeTena/blob/main/PhpMyAdmin-crear%20base%20de%20datos.PNG)

## **Instalación Moodle**
Para entrar en la instalación de Moodle, habiendo completado todos los pasos anteriores, vamos al navegador y buscamos **localhost/moodle_noel/install.php**. A continuación seleccionamos el idioma en el que queremos que esté el Moodle.

![](https://github.com/NolePlay/UF4_A01_Moodle_NoelDeTena/blob/main/Moodle-1.PNG)

________________________________________________________________________________________________________________________________________________
Aquí seleccionamos la ruta de instalación del Moodle, tanto la URL como la ruta en local.

![](https://github.com/NolePlay/UF4_A01_Moodle_NoelDeTena/blob/main/Moodle-2.PNG)
________________________________________________________________________________________________________________________________________________

El siguiente paso sería seleccionar el tipo de base de datos, nosotros al usar XAMPP con PhpMyAdmin seleccionamos MariaDB, aunque se puede seleccionar cualquiera de las que hay disponibles.

![](https://github.com/NolePlay/UF4_A01_Moodle_NoelDeTena/blob/main/Moodle-3.PNG)
________________________________________________________________________________________________________________________________________________


________________________________________________________________________________________________________________________________________________
![](https://github.com/NolePlay/UF4_A01_Moodle_NoelDeTena/blob/main/Moodle-4.PNG)
________________________________________________________________________________________________________________________________________________
![](https://github.com/NolePlay/UF4_A01_Moodle_NoelDeTena/blob/main/Moodle-5.PNG)
________________________________________________________________________________________________________________________________________________
![](https://github.com/NolePlay/UF4_A01_Moodle_NoelDeTena/blob/main/Moodle-6.PNG)
________________________________________________________________________________________________________________________________________________
![](https://github.com/NolePlay/UF4_A01_Moodle_NoelDeTena/blob/main/Moodle-7.PNG)
________________________________________________________________________________________________________________________________________________
![](https://github.com/NolePlay/UF4_A01_Moodle_NoelDeTena/blob/main/Moodle-8.PNG)
________________________________________________________________________________________________________________________________________________
![](https://github.com/NolePlay/UF4_A01_Moodle_NoelDeTena/blob/main/Moodle-9.PNG)
________________________________________________________________________________________________________________________________________________
## **Errores comunes**






























