# VideoBlog 21

**VER VIDEO**:

[![Click to see the youtube video](http://img.youtube.com/vi/iXh9xx3vBBg/0.jpg)](https://www.youtube.com/watch?v=iXh9xx3vBBg&list=PLmnz0JqIMEzVo7w2pv6Q04QgRaBTkqR30&index=21)

# Descripción
Los modelos 3D hechos con [FreeCAD](http://www.freecadweb.org/) los podemos importar desde [Kicad](http://kicad-pcb.org/) para generar la representación 3D de nuestros circuitos.  Tanto FreeCAD como KiCAD son herramientas libres, que pertenecen al **patrimonio tecnológico de la humanidad**

# Importando un componente "hola mundo"

Partiremos de un **proyecto "hola mundo"** hecho con Kicad. Es una placa muy sencilla que sólo tiene un **led**, una **resistencia** y un **conector**. Esta placa nos podría servir para conectarse a una [Tarjeta Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki) y encender un led externo desde nuestros circuitos en la FPGA

## Abriendo el proyecto en Kicad

* Nos clonamos o bajamos [el repo de este vídeoblog](https://github.com/Obijuan/videoblog)
* Arrancamos el Kicad
* Abrimos el proyecto **test-led.pro** situado en el directorio: Video-21-Freecad-Kicad/test-led. Usamos la opción "File/Open Project"

![](https://github.com/Obijuan/videoblog/raw/master/Video-21-Freecad-Kicad/images/screenshot-01-kicad-main.png)

* Abrimos el esquemático, para curiosear un rato :-) Pinchamos en el fichero **test-led.sch**. Hacemos zoom para ver el circuito a pantalla completa

![](https://github.com/Obijuan/videoblog/raw/master/Video-21-Freecad-Kicad/images/screenshot-02-kicad-sch.png)

Es un circuito con sólo 3 componentes: el conector, el led y la resistencia

* **Abrimos el PCB**, pinchando en el fichero **test-led.kicad_pcb** desde la pantalla principal de Kicad. Hacemos zoom sobre la placa

![](https://github.com/Obijuan/videoblog/raw/master/Video-21-Freecad-Kicad/images/screenshot-03-kicad-pcb.png)

* Pichamos en la opción **View/3D viewer** para ver una representación en 3D de la placa actual:

![](https://github.com/Obijuan/videoblog/raw/master/Video-21-Freecad-Kicad/images/screenshot-04-3d-viewer.png)

Están las pistas y las serigrafías, pero NO los componentes

## Modelando el led en FreeCAD

Modelaremos el borrador del led, para luego colocarlo en la placa en Kicad. El componente lo vamos a **modelar de forma rápida**, sin entrar en detalles, mediante un cubo estirado con bordes redondeados

* Arrancamos **FreeCAD**
* Creamos un sketch con un **rectángulo centrado en el origen**, de dimensiones **1.65mm x 0.725mm**:

![](https://github.com/Obijuan/videoblog/raw/master/Video-21-Freecad-Kicad/images/screenshot-05-freecad-sketch.png)

* Lo extruimos una altura de **0.65mm**:

![](https://github.com/Obijuan/videoblog/raw/master/Video-21-Freecad-Kicad/images/screenshot-06-freecad-extrusion.png)

* Asignamos material metalizado y un color azulado:

![](https://github.com/Obijuan/videoblog/raw/master/Video-21-Freecad-Kicad/images/screenshot-07-freecad-materials.png)

Ya tenemos nuestro boceto del led modelado.

* Seleccionamos el componente y **lo exportamos a VRLM 2.0**. Usamos como nombre del fichero **myled.wrl**. Lo guardamos en la carpeta **packages3d** dentro del proyecto de kicad 

![](https://github.com/Obijuan/videoblog/raw/master/Video-21-Freecad-Kicad/images/screenshot-08-freecad-export-vrlm.png)

## Importando el modelo en Kicad

* Volvemos al PCB del Kicad
* Nos situamos encima del **componente D1** (el led) y pulsamos el botón derecho del ratón. Seleccionamos el **Footprint D1** y la opción **Edit Parameters**. Nos aparecerá esta ventana:

![](https://github.com/Obijuan/videoblog/raw/master/Video-21-Freecad-Kicad/images/screenshot-09-kicad-import-1.png)

* Pinchamos en "**ADD 3D shape**" y seleccionamos el archivo que exportamos de Freecad: myled.wrl
* Para que el proyecto de kicad sea **multiplataforma** y se encuentre el modelo 3D correctamente desde cualquier Sistema operativo, conviene editar el nombre pinchando en la opción: "**Edit Filename**" y cambiar el nombre por: **${KIPRJMOD}/packages3d/myled.wrl**

![](https://github.com/Obijuan/videoblog/raw/master/Video-21-Freecad-Kicad/images/screenshot-10-kicad-import-2.png)

* En la versión actual de **Kicad (4.0.2)**, los ficheros .wrl se interpretan en **décimas de pulgadas** ([1](http://roberthall.net/Wings3D_Tutorial_KiCad)), mientras que con el Freecad lo hemos expresado en milímetros. Por ello tenemos que aplicar un **factor de escala de 1/2.54 = 0.3937** en los 3 ejes: x, y ,z. Colocamos este valor en las coordenadas donde pone "Shape scale"

![](https://github.com/Obijuan/videoblog/raw/master/Video-21-Freecad-Kicad/images/screenshot-11-kicad-import-3.png)

En futuras versiones de Kicad se permitirá interpretar este fichero en mm, así como importar fichero .step, pero de momento hay que hacerlo así

* Por último, volvermos a visualizar la placa en 3D, desde Kicad y nos aparecerá el componentes que acabamos de modelar:

![](https://github.com/Obijuan/videoblog/raw/master/Video-21-Freecad-Kicad/images/screenshot-12-kicad-import-4.png)

## Biblioteca de componentes de Freecad

Muchos de los componentes 3D ya están modelados en Freecad. Se encuentra en [la biblioteca de piezas de Freecad](https://github.com/FreeCAD/FreeCAD-library). Podemos tomar cualquier de ellos, aprender cómo están hechos, modificarlos, cambiarles el color, etc... Luego simplemente lo exportamos a VRML 2.0, lo importamos en Kicad, lo escalamos y listo!

# Enlaces

* Referencia ([1](http://roberthall.net/Wings3D_Tutorial_KiCad))
* [Kicad](http://kicad-pcb.org/)
* [FreeCAD](http://www.freecadweb.org/)
* [Biblioteca de piezas de freecad](https://github.com/FreeCAD/FreeCAD-library)
* [Tarjeta Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki)







