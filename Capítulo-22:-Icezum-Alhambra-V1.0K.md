# VideoBlog 22

**VER VIDEO**:

[![Click to see the youtube video](http://img.youtube.com/vi/d-9dIAo4FVw/0.jpg)](https://www.youtube.com/watch?v=d-9dIAo4FVw&index=22&list=PLmnz0JqIMEzVo7w2pv6Q04QgRaBTkqR30)


* **Fecha**: 2016/Julio/29

## Descripción
La placa [Icezum Alahmbra V1.0K](https://github.com/FPGAwars/icezum/releases/tag/v1.0k) está lista. Tiene la misma funcioalidad que la V1.0 pero se ha creado desde cero **utilizando sólo herramientas libres**, de nuestro *patrimonio tecnológico*. Esto garantiza que cualquier persona pueda acceder a todo el conocimiento de la placa para estudiarla, modificarla o reproducirla, usando las mismas herramientas con las que se ha diseñado

* **Kicad 4.0.2**: Esquemático y PCB
* **Freecad 0.16**: Modelos 3D de los componentes
* **Inkscape 0.91**: Diagrama del Pinout
* **LibreOffice 5.1.4.2**: Listado de materiales

## Bajando la versión del github

La página oficial de la icezum es la [wiki del proyecto en github](https://github.com/FPGAwars/icezum/wiki):

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/01-wiki-icezum-alhambra.png)

Para bajaros la **versión V1.0K,** ir a la Code/Releases y pinchad en [V1.0K: Technological Heritage Edition](https://github.com/FPGAwars/icezum/releases/tag/v1.0k):

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/02-github-v1.0k-release.png)

Bajaros el [archivo comprimido](https://github.com/FPGAwars/icezum/archive/v1.0k.zip) del proyecto y descomprimidlo en vuestro directorio de trabajo

## Esquemático de la placa

Abrimos el **Kicad** y pinchamos en **icezum.sch**

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/03-kicad-main.png)

 Se nos abrirá la página principal del **esquema de la placa**. Aunque esto ya lo habíamos hecho en el [videoblog 20](https://github.com/Obijuan/videoblog/wiki/Cap%C3%ADtulo-20:-Esquema-de-la-Icezum-Alhambra-migrado-a-Kicad).

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/04-kicad-schematics-1.png)

## PCB

Ahora vamos a echar un vistazo al PCB. Desde el menú principal pinchamos en el archivo **icezum.kicad_pcb** y veremos el diseño de la placa de circuito impreso

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/05-kicad-pcb-1.png)

La Icezum Alhambra tiene **4 capas** de cobre. En la parte de la derecha aparece un menú que nos permite seleccionar la capa actual y las que queremos visualizar. No sólo las de cobre, sino todas las demás: serigrafías, máscaras de soldaduras, contorno, etc.  Vamos a desactivar todas salvo la superior y la de los bordes (**F.cu** y **Edge.cuts**)

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/06-kicad-pcb-layers.png)

Ahora sólo vemos la **cara superior**, además de los **pads**, **vías** y **taladros**

![](https://github.com/Obijuan/videoblog/raw/d6d639a6c6eeef3c82a12713d802e5798b6405c1/Video-22-Icezum-alhambra-v1.0K/07-kicad-pcb-top-1.png)

Para ver mejor las pistas vamos a hacer que **no se visualicen las zonas de cobre**. En el menú de la derecha, pinchamos en la opción marcada:

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/08-kicad-pcb-top-2.png)

Ahora podremos ver claramente **las pistas** que conectan las patas de los circuitos integrados:

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/09-kicad-pcb-top-3.png)

Hacemos zoom y **pinchamos** con el botón izquierdo del ratón en **alguna de las pistas**. En la parte inferior de la ventana podemos ver su **información**: anchura, nombre del nodo, longitud, cara en la que está...

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/10-kicad-pcb-top-4.png)

Si **activamos la cara inferior**, nos aparecerán las **pistas en verde**. También podemos pinchar en un componente y obtendremos su información: nombre, en qué biblioteca está, cuál es su fichero con el modelo en 3D, etc

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/11-kicad-pcb-top-bottom.png)

## Modelos en 3D

Todos los componentes de la Icezum Alhambra están modelados en **FreeCAD**, y sus **fuentes están disponibles** para podamos ver cómo están hechos, o para que los podamos modificar

Desde el PCB, le damos a la opción **View/3D Viewer** y nos aparecerá un renderizado 3D de la placa:

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/12-kicad-3D-viewer-1.png)

La calidad y las cosas que aparezcan dependerán de lo que tengamos activado en las **opciones del visualizador**. Para ver las **serigrafías** pinchamos en **Preferences/Show Layers/Show Silkscreen Layers**:

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/13-kicad-3D-viewer-2.png)

Pinchando con el **botón izquierdo y arrastrando** podemos **mover** el modelo en 3D. En la parte trasera también veremos las serigrafías:

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/14-kicad-3D-viewer-3.png)

## Modelos en Freecad

Absolutamente todos los componentes 3D de la Icezum tienen sus **fuentes en Freecad**, por lo que podemos ver cómo están hechos y modificarlos según nuestas necesidades. Para **localizar** los ficheros fuente, nos vamos a [esta tabla índice con los componentes 3D](https://github.com/FPGAwars/icezum/wiki#footprints-and-3d-models):

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/15-Freecad-tabla-indice-3D.png)

Vamos a editar en Freecad **el conector micro-USB** para ver cómo está hecho. Lo buscamos en la tabla:

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/16-Freecad-tabla-indice-3D-conector-USB-micro.png)

**Descargamos** el archivo [USB-micro-B.fcstd](https://github.com/FreeCAD/FreeCAD-library/raw/master/Electrical%20Parts/electronic-components/USB-connectors/smd/USB-micro-B.fcstd)  y lo abrimos con FreeCAD:

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/17-Freecad-USB-micro.png)

Si desplegamos los menús de la izquierda, podemos ver todas las **operaciones realizadas** para generar el conector

La icezum completa se ha exportado a FreeCAD usando el script [KicadStepup](https://sourceforge.net/projects/kicadstepup/). El modelo 3D se encuentra en la carpeta **icezum/3D**:

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/17-bis-Freecad-icezum.png)


## Ficheros de fabricación (Gerbers)

Los ficheros de fabricación de la Icezum Alhambra V1.0K se encuentran en el directorio **icezum/Manufacturing-GERBERs/from-kicad**. Para verlos desde Kicad arrancamos la herramienta Gerbview desde la pantalla principal de Kicad pinchando en este icono:

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/18-Gerberv-1.png)

Nos vamos a **File/Load Gerber File** y cargamos por ejemplo la capa superior (Fichero [icezum-F.Cu.gbr](https://github.com/FPGAwars/icezum/raw/master/Manufacturing-GERBERs/from-kicad/icezum-F.Cu.gbr))

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/19-Gerberv-2.png)

Podemos cargar varias capas para verlas superpuestas

## Esquemas, PCB y pinout en SVG

Tanto los esquemas de la icezum, como el PCB se pueden **exportar** desde Kicad al **formato vectorial libre SVG**. De esta forma los podemos abrir desde la aplicación libre **Inkscape** para editarlos e incluirlos en nuestras documentaciones

Los SVGs de los esquemas se encuentra en la carpeta **icezum/doc/schematics/SVG**. Abrimos con el Inkscape por ejemplo el fichero [icezum-Peripherals.svg](https://github.com/FPGAwars/icezum/raw/master/doc/schematics/SVG/icezum-Peripherals.svg)

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/20-Inkscape-schematics-1.png)

Los SVGs del PCB están en la carpeta **icezum/doc/PCB/svg**. Vamos a abrir la cara inferior: Fichero [icezum-B.Cu.svg](https://github.com/FPGAwars/icezum/raw/master/doc/PCB/SVG/icezum-B.Cu.svg)

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/21-Inkscape-pcb-1.png)

La documentación del pinout la ha hecho *Alberto Piganti*, y la hemos migrado a SVG para **disponer de las fuentes** y poder editarlo o reutilizar los componentes. Se encuentra en la carpeta *icezum/doc/pinout*. El fichero es [Icezum-alhambra-pinout.svg](https://github.com/FPGAwars/icezum/raw/master/doc/pinout/Icezum-alhambra-pinout.svg)

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/22-Inkscape-pintout-1.png)

## Listado de Componentes (BOM)

Todos los componentes necesarios para la fabricación de la Icezum se encuentran en el fichero [icezum-bom.ods](https://github.com/FPGAwars/icezum/raw/master/doc/BOM/icezum-bom.ods), en la carpeta **icezum/doc/BOM**. Se abre con **LibreOffice** (pero también está la versión PDF):

![](https://github.com/Obijuan/videoblog/raw/master/Video-22-Icezum-alhambra-v1.0K/23-LibreOffice-BOM.png)

Se ha obtenido exportando desde Kicad el BOM a formato **.CSV**, y luego importándolo en LibreOffice para darle formato, añadir información y dejarlo bonito

## Conclusiones

La tarjeta **Icezum Alhambra V1.0K** pertenece al **Patrimonio tecnológico de la Humanidad**. Pero no sólo eso, sino que **todos los programas necesarios para estudiarla y modificarla son libres y también pertenecen al Patrimonio tecnológico**. Descárgate todas estas herramientas libres. Estudia la Icezum. Aprende. Modifícala. Saca tus propias placas derivadas o usa sus partes en tus propios diseños. La icezum es de todos nosotros

## Enlaces
* [Repositorio de la Icezum Alhambra](https://github.com/FPGAwars/icezum)
* [Wiki de la Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki)
* [Kicad](http://kicad-pcb.org/)
* [Freecad](http://www.freecadweb.org/)
* [Inkscape](https://inkscape.org)
* [LibreOffice](https://es.libreoffice.org/)








