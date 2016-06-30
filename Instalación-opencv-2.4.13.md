# Instalación en linux.

## Actualice el sistema 
`sudo apt-get update`
`sudo apt-get upgrade`


sudo apt-get upgrade
## Paquetes que deben ir instalados antes empezar con el proceso de OpenCV.
* GCC 4.4.x or later
* CMake 2.6 or higher
* Git
* GTK+2.x or higher, including headers (libgtk2.0-dev)
* pkg-config
* Python 2.6 or later and Numpy 1.5 or later with developer packages (python-dev, python-numpy)
* ffmpeg or libav development packages: libavcodec-dev, libavformat-dev, libswscale-dev
* [opcional] libtbb2 libtbb-dev
* [opcional] libdc1394 2.x
* [opcional] libjpeg-dev, libpng-dev, libtiff-dev, libjasper-dev, libdc1394-22-dev

## Paquetes que deben ser instalados por la terminal.
* [compilar] sudo apt-get install build-essential
* [requerido] sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
* [opcional] sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
*[opcional] sudo apt-get install build-essential libgtk2.0-dev libjpeg-dev libtiff4-dev libjasper-dev libopenexr-dev cmake python-dev python-numpy python-tk libtbb-dev libeigen3-dev yasm libfaac-dev libopencore-amrnb-dev libopencore-amrwb-dev libtheora-dev libvorbis-dev libxvidcore-dev libx264-dev libqt4-dev libqt4-opengl-dev sphinx-common texlive-latex-extra libv4l-dev libdc1394-22-dev libavcodec-dev libavformat-dev libswscale-dev default-jdk ant libvtk5-qt4-dev

## Descargar repositorio de OpenCV.

[Repositorio OpenCV](https://github.com/itseez/opencv)

### Ejecutar el siguiente comando en la terminal 
`cd ~/<mi_directorio _deTrabajo>`

`git clone https://github.com/Itseez/opencv.git`

## Construya OpenCV desde la fuente usando CMAKE, con el siguiente comando:
`cd ~/opencv`

`mkdir release`

`cd release`

`cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local ..`

###  Entrar a la carpeta temporal release y  haga lo siguiente:

`make -gui ..`
`sudo make install`

### Ahora que ya tiene configurado OpenCV,primero abra el siguiente archivo: 
`sudo gedit /etc/ld.so.conf.d/opencv.conf`

### Adicione esta linea al final del archivo.
`/usr/local/lib`

### Corra el códigoo de la librería configurada.
`sudo ldconfig`

### Ahora abra el siguiente archivo y adicione:
* Abrir siguiente archivo: `sudo gedit /etc/bash.bashrc`
* Agregue las siguientes líneas al final del archivo.

`PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/usr/local/lib/pkgconfig`

`export PKG_CONFIG_PATH`






