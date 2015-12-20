![](https://github.com/Obijuan/videoblog/raw/master/Video-12-icetorm-fpga/images/tutorial-fpga-logo.png)

# Descripción

Por primera vez en la historia, disponemos de **herramientas libres** para cerrar el ciclo de trabajo con **FPGAs** usando **sólo** software libre. En este vídeo se muestra un ejemplo del uso de las herramientas del [proyecto icestorm](http://www.clifford.at/icestorm/). Se muestra el proceso completo: desde el **código Verilog** hasta la **generación del bitstream** y su descarga en la [Tarjeta icestick](http://www.latticesemi.com/icestick). Como ejemplo se usa un contador de 26 bits

# Proyecto Icestorm
A finales de **Mayo del 2015** ocurrió un hecho histórico: es la primera vez que se tienen herramientas libres para **realizar el ciclo completo de trabajo con FPGA usando únicamente herramientas libres**. Esto es super importante porque ya no dependemos de ningún fabricante y todo el conocimiento lo tenemos disponible. A partir de estas herramientas podemos crear cualquier interfaz, o cualquier aplicación que no haya sido prevista por el fabricante

El proyecto se denomina: [proyecto icestorm](http://www.clifford.at/icestorm/), creado por **Clifford Wolf**. El objetivo fue hacer ingeniería inversa de las **FPGAs de Lattice** para descifrar el **formato del bitstream** y poder crear herramientas libres. Y lo más importante: [documentarlo todo](http://www.clifford.at/icestorm/bitdocs-1k/)

![](https://github.com/Obijuan/videoblog/raw/master/Video-12-icetorm-fpga/images/icestick-1.png)

De momento estas herramientas sólo nos permiten trabajar con FPGAs de lattice: los modelos xxx y xxxx. Pero al ser libre, entre toda la comunidad iremos aumentándolo a más FPGAs



# Ejemplo completo: un contador

Os voy a hacer un ejemplo completo. Utilizaremos la placa icestick que tiene la FPGA modelo xxx y 5 leds: 4 rojos y 1 verde. Sintetizaremos y cargaremos un contador hardware, mostrando la cuenta por los leds.

El código Verilog es este. No voy a entrar en detalles. Es la manera en la que describimos el hardware.

Para hacer la simulación usamos las herramientas icarus verilog y gtkwave. Yo tengo aquí creado un fichero Makefile que me ejecuta todos los comandos. Así, para simular haríamos:

$ make sim

Lo interesante es lo sintetizar el circuito:

$ make sint

Fijaros lo rápido que lo ha hecho.

Ahora ya sólo queda configurar la FPGA:

$ make prog

Tarda 3 segundos y ya tenemos nuestro contador aquí.

Lo vamos a modificar, pasando de 26 a 28 bits para que vaya más lento.  Como es un diseño paramétrico, sólo cambiamos el parámetro N. Grabamos. Hacemos make prog... y listo!

# Aprender verilog

-Tutorial verilog

-Lista de FPGA-wars



