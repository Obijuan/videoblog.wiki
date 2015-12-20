# Introducción
Hola! Soy obijuan y este es el video blog del 20 de diciembre de 2015. Os voy a hacer una demostración del uso de las herramientas del proyecto icestorm para trabajar con FPGAs

En marzo del 2015 ocurrió un hecho histórico: es la primera vez que se tienen herramientas libres para hacer el ciclo completo de trabajo con FPGA. Sólo con herramientas libres. Esto es super importante porque ya no dependemos de ningún fabricante y todo el conocimiento lo tenemos disponible.

Esta es la web del proyecto

- Web del [proyecto icestorm](http://www.clifford.at/icestorm/)

y navegando podéis acceder a toda la documentación sobre el bitstream

- [documentación](http://www.clifford.at/icestorm/bitdocs-1k/)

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



