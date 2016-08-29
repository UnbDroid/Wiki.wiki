# OpenCV 2.3.1 
* Instalando as depedências do OpenCV 

1. Essentials: `sudo apt-get install build-essential checkinstall cmake pkg-config yasm`
2. Image I/O: `sudo apt-get install libtiff4-dev libjpeg-dev libjasper-dev`
3. Video I/O: `sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libdc1394-22-dev libxine-dev libgstreamer0.10-dev libgstreamer-plugins-base0.10-dev libv4l-dev`

4. Python: `sudo apt-get install python-dev python-numpy`
5. Other third-party libraries: `sudo apt-get install libtbb-dev`
6. GTK: `sudo apt-get install libqt4-dev libgtk2.0-dev`

* Instalando o OpenCV 2.3.1 
 * Terminal: `sudo apt-get install libopencv-dev`

* Configure OpenCV
 - Terminal: `sudo gedit /etc/ld.so.conf.d/opencv.conf`
 - Adicione a seguinte linha e salve o documento: **/usr/local/lib** 
 - Terminal: `sudo ldconfig` 
 - Terminal: `sudo gedit /etc/bash.bashrc` 
 - Adicione as próximas duas linhas no final do arquivo e salve:
   `PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/usr/local/lib/pkgconfig
 export PKG_CONFIG_PATH`
 - Reinicie o seu computador

