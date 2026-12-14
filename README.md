
# Easy .Deb Creator v1.09

![icono](/icon/icon.png)

El programa crea una estructura válida de paquete Debian (DEBIAN/control), 
copia los archivos o directorios seleccionados a la ruta de instalación 
que elijas dentro del sistema (por defecto /usr/local/bin/) y ejecuta 
dpkg-deb --build para generar el archivo .deb final.

## Requisitos previos

Antes de compilar, asegúrate de tener instaladas las herramientas de 
desarrollo de GTK3 y dpkg-deb (viene por defecto en Debian, Ubuntu, Linux Mint, etc.):

## Bash

sudo apt update
sudo apt install build-essential libgtk-3-dev dpkg-dev


## Compilacion y Ejecucion

Abre una terminal en el directorio donde guardaste el archivo y ejecuta:

## Bash

gcc easy_deb_creator.c -o easy_deb_creator `pkg-config --cflags --libs gtk+-3.0`

Luego inicia el programa con:

## Bash

./easy_deb_creator

![img](/img/img1.png)

## Notas de uso rápido

Nombre del paquete: Debian exige que el nombre del paquete esté en minúsculas, sin espacios y solo use letras, números o guiones (-).

Archivo a incluir y Ruta de destino: Si seleccionas un binario compilado (por ejemplo, mi_app) y dejas la ruta de destino en /usr/local/bin, al instalar el .deb generado el usuario podrá ejecutar mi_app desde cualquier terminal.

Instalación de prueba: Puedes probar el paquete resultante ejecutando sudo dpkg -i nombre_del_paquete.deb o abriéndolo con tu instalador gráfico de software.

## Nueva funcion añadida

Selector de ícono: Copia el ícono seleccionado (recomendado PNG de 256x256 px) a /usr/share/icons/hicolor/256x256/apps/<nombre_paquete>.png.

Opción "Crear lanzador (.desktop)": Genera automáticamente <nombre_paquete>.desktop en /usr/share/applications/ apuntando al ejecutable en <ruta_destino>/<nombre_archivo> y al ícono instalado.

Permisos correctos para .deb: Asigna 755 a directorios y 644 a archivos .desktop e íconos, evitando advertencias de dpkg-deb.


## Compilación y ejecución

## Bash

gcc easy_deb_creator.c -o easy_deb_creator `pkg-config --cflags --libs gtk+-3.0`
./easy_deb_creator

