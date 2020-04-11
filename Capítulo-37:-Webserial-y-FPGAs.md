![]()

# Vídeo

* **Fecha**: 2020/Abril/11

Haz click en la imagen para ver el **vídeo en Youtube**

[![Click to see the youtube video](http://img.youtube.com/vi//0.jpg)]()

## Contenido

* [Ejemplo 1: Abriendo y cerrando una pinza](https://github.com/Obijuan/videoblog/wiki/Cap%C3%ADtulo-37:-Webserial-y-FPGAs#ejemplo-1-abriendo-y-cerrando-una-pinza)
  * [Primer acceso al panel web](#primer-acceso-al-panel-web)
  * [Control de la pinza desde el panel WEB](#control-de-la-pinza-desde-el-panel-web)  
* [Ejemplo 2: Terminal serie Web](#ejemplo-2-terminal-serie-web)  
* TODO
* [Autor](#autor)
* [Licencia](#licencia)
* [Créditos y agradecimientos](#cr%C3%A9ditos-y-agradecimientos)
* [Enlaces](#enlaces)

## Acceso al mundo físico desde el navegador

TODO

## Ejemplo 1: Abriendo y cerrando una pinza

Tenemos el siguiente **escenario** montado: La placa con FPGA [Alhambra II](https://github.com/FPGAwars/Alhambra-II-FPGA) conectada directamente a una [pinza robótica](http://www.iearobotics.com/wiki/index.php?title=Freecad:_Pinza_mecanica) accionada por un **servo**

![](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/pinza-01.png)

Le cargamos un **circuito** para **abrir** y **cerrar** la pinza cuando se **aprieta el pulsador** SW1 de la placa. En el [ejemplo 5 del tutorial 18](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-18:-Bloques-con-par%C3%A1metros#ejemplo-5-pinza-mec%C3%A1nica) están los detalles de este circuito

Ahora queremos controlar la pinza desde el ordenador, a través del puerto serie, además de a través del pulsador. Añadimos al circuito un **switch virtual**. Es un bloque recibe un **comando** por el **puerto serie** y saca un cero o uno, como si fuese un pulsador cualquiera

![](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/pinza-03.png)

El circuito está en este fichero: [01-Ejemplo-1-Pinza.ice](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/01-Ejemplo-1-Pinza.ice)

Desde un **terminal serie** podemos accionar ahora la pinza, sin más que enviar el comando "a" más el estado del bit ("0","1")  más un carácter de final de línea "\n". Así, los dos comandos posibles son "a1\n" y "a0\n

![](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/pinza-02.png)

### Primer acceso al PANEL WEB

Ahora lo probamos desde una **aplicación Javascript** que están en **una web**. Nos conectamos a esta URL: [PANEL DE PRUEBAS](https://fpgawars.github.io/LOVE-FPGA/Web-panels/One-Switch/panel.html) 

La **API del Webserial** de momento está en **fase experimental** y no está soportada todavía en todos los navegadores. Yo lo estoy usando con [Chromium](https://www.chromium.org/Home), que es libre y multiplataforma. Tambien funciona en Chrome, Edge y Ópera 

Al ser **experimental** NO está activado por defecto. Será lo primero que hagamos. Al conectarnos la primera vez nos aparecerá un mensaje de aviso diciendo que nuestro navegador NO soporta WEB Serial:

![](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/pinza-04.png)

Activarlo es muy sencillo, sólo hay que poner en la **barra de navegación** esta URL:

```
chrome://flags/#enable-experimental-web-platform-features
```

Nos fijamos en la primera opción: **Experimental Web Platform Features**, que por defecto estará desabilitada (Disabled)

![](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/pinza-05.png)

La **activamos** (Enabled). En la parte inferior nos aparecerá una nueva opción indicando que **relancemos** el navegador para que se active la nueva opción 

![](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/pinza-06.png)

Se nos abrirá de nuevo el navegador, en la misma página de configuración. Ahora nos volvemos a conectar a la [URL del PANEL](https://fpgawars.github.io/LOVE-FPGA/Web-panels/One-Switch/panel.html). Y nos aparecerá este panel, sin el mensaje en rojo anterior:

![](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/pinza-07.png)

### Control de la pinza desde el panel WEB

Para acceder al **puerto serie**, primero tenemos que **abrirlo** pinchando en **Connect**. Esto es obligatorio siempre, porque por motivos de seguridad, el navegador no deja acceder al puerto serie a los programas en javascript, sin nuestro consentimiento

![](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/pinza-08.png)

Se nos abre una ventana con los nombres de los dispositivos serie que podemos abrir. Estos nombres cambiarán de un sistema operativo a otro. En **Linux**, si lo que tienes es conectada una placa **Alhambra II**, debemos abrir el dispositivo **TTYUSB1**. Lo seleccionamos y pinchamos en **Connect**

![](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/pinza-09.png)

Ya estamos conectados. Si apretamos el **switch rojo** con el ratón, veremos cómo la pinza se cierra y se abre

![](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/panel-01.png)

Una vez que hayamos termiando de probarlo, es IMPORTANTE **desconetarse del puerto serie**, para poder usarlo desde otra aplicación. Para ello sólo hay que pinchar en **Disconnect** y el panel vuelve al estado inicial

## Ejemplo 2: Terminal serie web

Además de crear nuestros paneles para acceder al hardware, también podemos usar un **terminal WEB** desde el navegador, cuyo funcionamiento es similar a los terminales serie clásicos

Para probarlo vamos a cargar primero en la Alhambra II un circuito que tiene el **procesador J1** ejecutando un intérprete del **lenguaje FORTH**. El fichero a cargar es este: [j1a-cpu-dev.ice](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/j1a-cpu-dev.ice)

Podéis encontrar **más información** sobre este proyecto en este enlace: [Proyecto J1a-Icestudio](https://github.com/Obijuan/j1a-icestudio)

Ahora abrimos el **terminal WEB**, desde esta URL: [Terminal WEB](https://obijuan.github.io/FPGA-WEB-Serial/WebTerm/index.html)

![](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/webterm-01.png)

Para usarlo tenemos que conectarnos primero, pinchando en **Conectar** y seleccionando el puerto serie. Una vez hecho esto ya podemos escribir comandos en el terminal. Por ejemplo pulsamos ENTER varias veces. El intérprete de FORTH nos devolverá el mensaje "OK"

![](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/webterm-02.png)

Podemos probar unos cuandos comandos sencillos de Forth, como por ejemplo realizar una suma:

```
1 2 + .
```

o mostrar todas las palabras implementadas en este Forth:

```
words
```

o encender todos los LEDs, con este comando:

```
$ff leds
```

![](https://github.com/Obijuan/videoblog/raw/master/Videoblog-37-WebSerial/wiki/webterm-03.png)

## Conclusiones

La API webserial es muy prometedora. Va a permitir hacer aplicaciones WEB que tengan acceso al mundo físico: microprocesadores, FPGAs, impresoras 3D, robots, etc... Todo de una forma muy sencilla para el usuario, sin tener que instalar nada. Simplemente conectándose a una URL



* Estado del webserial

https://bugs.chromium.org/p/chromium/issues/detail?id=884928


## Instrucciones

Para hacer los **ejemplos** mostrados en este videoblog necesitarás:

* [Jedi collection 1.8.0](https://github.com/FPGAwars/Collection-Jedi). Colección Jedi de bloques para Icestudio (1.8.0 ó superior)
* [Icestudio 0.5-dev nightly](https://icestudio.io/#lk-download). Versión de icestudio 0.5-dev Nightly o superior

![](https://github.com/Obijuan/videoblog/raw/master/Videoblog-36-edicion-icestudio/wiki/icestudio-01.png)


# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/raw/master/wiki/CT6-spi-maestro/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos y agradecimientos

* **Carlos Venegas**. Ha implementando las nuevas mejoras de icestudio 0.5-dev: edición de módulos, etiquetas y cantidad de errores corregidos. ¡Muchas gracias!
* **Jesús Arroyo**. Creador de Icestudio. Gracias a esta herramienta podemos acercar la electrónica digital práctica a mucha más gente. ¡Muchas gracias!
* **Clifford Wolf** y la comunidad de **FPGAs libres**: Gracias a ellos disponemos de herramientas libres para adaptarlas a nuestros propósitos. Muchísimas gracias

## Enlaces

* [sssss](https://codelabs.developers.google.com/codelabs/web-serial/index.html?index=..%2F..index#0)
* [Tutorial 18: Bloques con parámetros](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-18:-Bloques-con-par%C3%A1metros). Ejemplo 5: Pinza mecánica
* [Tutorial 10: Servobit](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-10:-ServoBit). Manejo de servos (dos posiciones) desde la FPGA
* [Icestudio, Nigthly builds](https://icestudio.io/)
* [Tutorial de Electrónica digital para makers con FPGAs libres](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki)
* [Cuadernos técnicos sobre FPGAs Libres](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki)

