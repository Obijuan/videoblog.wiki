# VideoBlog 20

**VER VIDEO**:

[![Click to see the youtube video](http://img.youtube.com/vi/W0TgQ3Z_05g/0.jpg)](https://www.youtube.com/watch?v=W0TgQ3Z_05g&list=PLmnz0JqIMEzVo7w2pv6Q04QgRaBTkqR30&index=20)

# Descripción
Los esquemáticos de la placa [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki) se han migrado a [Kicad](http://kicad-pcb.org/), una herramienta de diseño electrónico que pertenece al **patrimonio tecnológico de la humanidad**

# Icezum Alhambra y hardware libre
La placa [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki) es una entrenadora para trabajar con **FPGAs libres**. A fecha de este videoblog, ya hemos conseguido la financiación para sacar una **tirada de 100 placas**, a través de un *mini-crowdfunding* por el grupo de [FPGAwars](http://fpgawars.github.io/). ¡Muchas gracias a todos los que nos habéis ayudado!

![](https://github.com/Obijuan/videoblog/raw/master/Video-20-icezum-schematic-kicad/icezum-rev1-1607-img5.png)

La placa la estamos migrando a [Kicad](http://kicad-pcb.org/), una **herramienta libre de diseño electrónico**. El esquemático ya está completamente migrado.

La icezum Alhambra es **hardware libre**: todos los esquemas y ficheros de fabricación están liberados, y se conceden permisos explícitos para que cualquiera la pueda modificar, fabricar, distribuir, etc.  Sin embargo, ha sido diseñada con Altium, que NO pertenece al patrimonio tecnológico de la humanidad. Hay mucho hardware libre diseñado con herramientas privativas. Aunque es hardware libre, es necesario usar herramientas privativas para poder ejercer las libertades que se nos conceden. Y esto dificulta la compartición de los diseños. Para poder ejecer las libertades que el autor nos ha dado, tienes que usar el software privativo con las condiciones impuestas por el fabricante. Y, en realidad, estás cautivo.

![](https://github.com/Obijuan/videoblog/raw/master/Video-20-icezum-schematic-kicad/kicad-logo.png)

Por eso, estamos migrando la placa a **Kicad**. ¿Por qué se diseñan placas usando software privativo? Por costumbre y comodidad. Lleva tiempo aprender a usar estas herramientas, y los diseñadores electrónicos, una vez acostumbradas a ellas, no se plantean cambiar. Son muy productivos usando esas herramientas, y continúan haciéndolo.  Esto no es malo. Para eso estamos los miembros de la comunidad que podemos ir migrando los diseños a herramientas de nuestro patrimonio tecnológico.  Cuando un diseño hardware se ha hecho con software libre, decimos que es "**hardware libre al cuadrado**"

![](https://github.com/Obijuan/videoblog/raw/master/Video-20-icezum-schematic-kicad/oshw-2.png)

# Esquemas de la Icezum migrados a Kicad

[Kicad](http://kicad-pcb.org/) es una herramienta libre para diseño electrónico, que está muy madura. Es libre y multplataforma (linux, mac, win). La está utilizando el [CERN](http://home.cern/), para que sus diseños estén disponibles en formatos abiertos, y está fomentando su uso. 

Arrancar Kicad y abrir el proyecto icezum, dándole a **File/Open project** y seleccionando el fichero **icezum/src-kicad/icezum.pro**

![](https://github.com/Obijuan/videoblog/raw/master/Video-20-icezum-schematic-kicad/kicad-1.png)

Pinchamos en **icezum.sch** para abrir el esquemático. Nos aparece la hoja superior (root):

![](https://github.com/Obijuan/videoblog/raw/master/Video-20-icezum-schematic-kicad/kicad-2.png)

Para **navegar por el esquemático** utilizamos la **rueda del ratón** para acercarnos o alejarnos.  El acercamiento se produce hacia la posición del cursor, de manera que sólo con la rueda y los movimientos del ratón podemos ir a cualquier parte del esquema. También nos podemos desplazar pinchando en la rueda del ratón y moviendo el ratón.

![](https://github.com/Obijuan/videoblog/raw/master/Video-20-icezum-schematic-kicad/kicad-3.png)

Pinchando en este icono de la barra superior

![](https://github.com/Obijuan/videoblog/raw/master/Video-20-icezum-schematic-kicad/kicad-4.png)

centramos el esquema

Pinchando en cualquiera de los **bloques** alrededor de la foto de la icezum Alhambra nos metemos en el correspondiente esquema (NOTA: No pinchar en el texto, que es un objeto diferente del esquema, no un hiperenlace :-) ). Pinchamos por ejempo en el bloque donde pone "FPGA". Se nos abre el esquema que contiene toda la parte de la FPGA

![](https://github.com/Obijuan/videoblog/raw/master/Video-20-icezum-schematic-kicad/kicad-5.png)

Para ir a otro esquema pinchamos en el icono de la barra superior:

![](https://github.com/Obijuan/videoblog/raw/master/Video-20-icezum-schematic-kicad/kicad-6.png)

donde podemos seleccionar a qué hoja nos queremos mover. Si pinchamos en **Root** nos vamos a la principal. Vamos a pinchar por ejemplo en **Arduino sockets**

![](https://github.com/Obijuan/videoblog/raw/master/Video-20-icezum-schematic-kicad/kicad-7.png)

# Exportando a formato SVG

Una característica muy buena de Kicad es que **permite exportar los esquemáticos al formato libre y vectorial SVG**. Esto permite que lo podamos abrir desde el [Inkscape](https://inkscape.org/es/), para así poder incluir partes del esquema en nuestras documentaciones

![](https://github.com/Obijuan/videoblog/raw/master/Video-20-icezum-schematic-kicad/inkscape-1.png)



# Pinout de Alberto Piganti en SVG

La disposición de los pines de la Icezum (Pinout) se obtiene del esquemática. Así podemos saber qué pin exterior se corresponde con qué pin de la FPGA. Sin embargo, [Alberto Piganti](http://www.pighixxx.com/test/), ha creado uno de sus caracteríticos [pinouts](http://www.pighixxx.com/test/2016/05/icezum-pinout/), mucho más bonito y útil para los usuarios.

Este pinout [lo hemos portado a formato SVG](https://github.com/FPGAwars/icezum/tree/master/doc/pinout) para que también sea editable con el Inkscape y que se pueda reutilizar para usar en otros pinouts

![](https://github.com/Obijuan/videoblog/raw/master/Video-20-icezum-schematic-kicad/inkscape-2.png)

# Conclusiones

Instálate Kicad. Bájate el repo de la Icezum y navega por su esquema, desde cualquier sistema operativo

# Enlaces

* [Kicad](http://kicad-pcb.org/)
* [Tarjeta Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki)
* [Esquemas en Kicad, en el repo](https://github.com/FPGAwars/icezum/tree/master/src-kicad)





