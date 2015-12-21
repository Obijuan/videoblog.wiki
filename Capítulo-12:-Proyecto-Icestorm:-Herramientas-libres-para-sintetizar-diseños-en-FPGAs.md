![](https://github.com/Obijuan/videoblog/raw/master/Video-12-icetorm-fpga/images/tutorial-fpga-logo.png)

[Acceso al repositorio](https://github.com/Obijuan/videoblog/tree/master/Video-12-icetorm-fpga)

# Descripción

Por primera vez en la historia, disponemos de **herramientas libres** para cerrar el ciclo de trabajo con **FPGAs** usando **sólo** software libre. En este vídeo se muestra un ejemplo del uso de las herramientas del [proyecto icestorm](http://www.clifford.at/icestorm/). Se muestra el proceso completo: desde el **código Verilog** hasta la **generación del bitstream** y su descarga en la [Tarjeta icestick](http://www.latticesemi.com/icestick). Como ejemplo se usa un contador de 26 bits

# Proyecto Icestorm
A finales de **Mayo del 2015** ocurrió un hecho histórico: es la primera vez que se tienen herramientas libres para **realizar el ciclo completo de trabajo con FPGA usando únicamente herramientas libres**. Esto es super importante porque ya no dependemos de ningún fabricante y todo el conocimiento lo tenemos disponible. A partir de estas herramientas podemos crear cualquier interfaz, o cualquier aplicación que no haya sido prevista por el fabricante

El proyecto se denomina: [proyecto icestorm](http://www.clifford.at/icestorm/), creado por **Clifford Wolf**. El objetivo fue hacer ingeniería inversa de las **FPGAs de Lattice** para descifrar el **formato del bitstream** y poder crear herramientas libres. Y lo más importante: [documentarlo todo](http://www.clifford.at/icestorm/bitdocs-1k/)

![](https://github.com/Obijuan/videoblog/raw/master/Video-12-icetorm-fpga/images/icestick-1.png)

De momento estas herramientas sólo nos permiten trabajar con las **FPGAs de Lattice iCE40**: los modelos **HX1K-TQ144** y **HX8K-CT256**. Al ser un proyecto libre, la comunidad lo irá aumentando poco a poco. Ahora depende de nosotros.

Estas FPGAs pasan a formar parte del **Patrimonio Tecnologico de la humanidad**.

# Ejemplo completo: un contador

Como ejemplo de funcionamiento de las herramientas, simularemos y sintentizaremos un **contador de 26 bits** en la tarjeta Icestick, que muestra el valor de los 5 bits más significativos por los leds. 

El primer paso es tener diseñado del circuito digital (en este caso el contador) usando un **lenguaje de descripción hardware**. Las herramientas libres de icestorm utilizan **Verilog**. El código del contador es el siguiente:

```verilog
module contador #(
        parameter N = 26  //-- Numero de bits del contador
  )(
        input wire clk,
        output wire [4:0] leds);

reg [N-1:0] cont;
reg rstn = 0;

//-- Inicializador
always @(posedge clk)
  rstn <= 1;

//-- Contador
always @(posedge clk)
  if (!rstn)
    cont <= 0;
  else
    cont <= cont + 1;

//-- Conectar los 5 bits más significativos a los leds
assign leds = cont[N-1: N-6];

endmodule
```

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



