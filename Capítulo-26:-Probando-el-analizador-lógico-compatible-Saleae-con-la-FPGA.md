# VideoBlog 26

**VER VIDEO**:

[![Click to see the youtube video](http://img.youtube.com/vi/ZPh1Goh93lk/0.jpg)](https://www.youtube.com/watch?v=ZPh1Goh93lk&list=PLmnz0JqIMEzVo7w2pv6Q04QgRaBTkqR30&index=26)

* **Fecha**: 2017/Julio/3

## Descripción

Ejemplo de uso de un **analizador lógico compatible Saleae**, con el software libre **Pulseview**, que es parte del [proyecto Sigrok](https://sigrok.org/). El objetivo de este proyecto es crear un **software libre** que permita utilizar los **analizadores lógicos** del mercado. Utilizaremos circuitos sintetizados en la placa con **FPGA** [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki) para las pruebas. Se muestran dos ejemplos de captura. Uno a baja frecuencia, mostrándose el valor de un **pulsador externo**. En el segundo se capturan los datos transmitidos por el puerto serie de la FPGA, a **115200 baudios**.

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-01.jpg)

## Analizador lógico compatible Saleae

Los [analizadores lógicos Saleae](https://www.saleae.com/) funcionan por USB y son muy compactos. El más barato se puede comprar por unos $100. Sin embargo, existe una alternativa china extremadamente barata (menos de 10€) que se puede usar con el software libre **PulseView**

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-02.jpg)

* Frecuencia de funcionamiento: **24MHz**
* **8 Canales**
* Software: PulseView (Libre y multiplataforma). [Proyecto Sigrok](https://sigrok.org/)
* [Enlace para compra en AlienExpress](https://es.aliexpress.com/item/1set-New-Arrival-USB-Logic-Analyze-24M-8CH-MCU-ARM-FPGA-DSP-debug-tool/1971933314.html?spm=2114.13010608.0.0.mFIXDj)

## Ejemplo 1: Señal de un pulsador

Empezamos con un ejemplo hola mundo. Conectamos el **cable negro** a **GND**, tanto en el analizador como en la Icezum Alhambra. Luego conectamos el **cable blanco** al **canal 1** y por el otro extremo al **pin D0**.  Usamos un **pulsador externo** que conectamos al **pin D13**

Abrimos [Icestudio](https://github.com/FPGAwars/icestudio) y creamos el siguiente circuito:

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-03.png)

(El fichero se puede descargar de aquí: [Analizador-test1-pulsador.ice](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-test1-pulsador.ice))

El pulsador se conecta directamente al pin de salida **D0**, donde se ha conectado el analizador. Además se conecta también al **LED0** para comprobar que luce cuando se aprieta el pulsador

Cargamos el circuito en la Icezum Alhambra. Al apretar el pulsador veremos que el led se enciende, y al soltarlo se apaga

Abrimos el [PulseView](https://sigrok.org/wiki/PulseView). Pinchamos en el icono:

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Pulseview-icono-channels.png)

y configuramos los canales para que **sólo se visualice el 1**

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-04.png) 

Ahora configuramos la **frecuencia de muestreo** a **20Khz** y el **número de muestras** a **100K**

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-05.png)

Con estos valores se realizará un muestreo durante **5 segundos**. Pinchamos en el botón de **RUN** para comenzar. Apretamos el pulsador externo unas cuantas veces. Nos aparecerá el resultado:

![](https://github.com/Obijuan/videoblog/blob/master/Video-26-Analizador-Saleae/Analizador-06.png)

Pulsar en el icono:

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Pulseview-icono-zoom-fit.png)

para que las muestras de la señal ocupen toda la pantalla y se visualicen correctamente

Si no dispones del analizador, puedes cargar los datos desde este fichero que se abre con en PulseView: [Analizador-test1-pulsador.sr](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-test1-pulsador.sr)

## Ejemplo 2: Señal de un transmisor seria asíncrono a 115200 baudios

En este ejemplo muestrearemos una **señal del puerto** serie de la FPGA, y podremos ver el carácter transmitido a **115200 baudios**. El circuito en Icestudio es el siguiente [Analizador-test2-serie.ice](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-test2-serie.ice)

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-07.png)

Cuando aprieta el pulsador, este circuito comienza a transmitir el **carácter 0x55** (hexadecimal), que se corresponde con el **número binario 01010101**. Es un número que se usa mucho en hardware, ya que intercala bits a 1 con 0.

Lo cargamos. Hacemos una primera prueba lanzando el [ScriptCommunicator](https://github.com/szieke/ScriptCommunicator_serial-terminal). Es un programa de **comunicaciones serie**, que nos permite visualizar en pantalla todo lo que se envía por el transmisor serie metido en la FPGA. Lo arrancamos y nos situamos en la pestaña **HEX**

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-08.png)

Ahora pulsamos el botón externo, para que nuestro circuito empiece a transmitir. La pantalla se nos llenará con el **valor 55**:

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-09.png)

Vamos a capturar los datos con el analizador lógico. Lanzamos el **PulseVie**. Configuramos la velocidad de muestreo a **12Mhz**, con **5k muestras**, sólo activamos el canal 1 y fijamos el **10%** en el parámetro **Pre-trigger capture ratio**, para que nos capture muestras antes de que se dispare la señal

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-10.png)

Hacemos doble click sobre el canal D1. Cambiamos el nombre a **TX** y configuramos el **disparador** para que empiece a tomar muestra en cuanto llegue el primer **flanco de bajada** (La señal tx del puerto serie están a 1 y cuando llega un carácter baja a 0, debido al bit de start)

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-11.png)

Pulsamos en el botón de **RUN** para empezar a capturar. Se queda esperando hasta que se cumpla la condición de que llegue un flanco de bajada. **Apretamos el pulsador** para empezar el envío y lograr la captura. Le damos al icono 

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Pulseview-icono-zoom-fit.png)

para ver correctamente las muestras:

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-12.png)

Para **decodificar** el puerto serie y comprobar si la información que se envía es correcta, apretamos el icono verde del +:

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Pulseview-icono-add-protocol.png)

y seleccionamos la **opción UART**

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-13.png)

Ahora lo veremos todo mucho mejor: el valor de los bits individuales, el **bit de start** (S), el de **stop** (T) y el **valor recibido** (55) en hexadecimal

Probamos a cambiar el valor enviado a otro: **0xAA**. Editamos el circuito en Icestudio ([Analizador-test3-serie.ice](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-test3-serie.ice))

![Analizador-14.png](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-14.png)

**Cargamos** en la Icezum Alhambra y volvemos a **capturar** desde PulseView:

![Analizador-15.png](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-15.png)

Ahora recibimos el valor AA, en vez del 55

## Descargas

| Fichero  | Descripción |
|----------|-------------|
| [Analizador-test1-pulsador.ice](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-test1-pulsador.ice) | Ejemplo 1 de Circuito de prueba, para **Icestudio**: Pulsador |
|   [Analizador-test2-serie.ice](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-test2-serie.ice)      |  Ejemplo 2 de Circuito de prueba, para **Icestudio**: Transmisor serie. Valor 0x55  |
| [Analizador-test3-serie.ice](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-test3-serie.ice)    |  Ejemplo 3 de Circuito de prueba, para **Icestudio**: Transmisor serie. Valor 0xAA      |
| [Analizador-test1-pulsador.sr](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-test1-pulsador.sr)   | Datos capturados del ejemplo 1, para **PulseView**   |
| [Analizador-test2-serie.sr](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-test2-serie.sr)   | Datos capturados del ejemplo 2, para **PulseView**   |
|  [Analizador-test3-serie.sr](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/Analizador-test3-serie.sr)  | Datos capturados del ejemplo 3, para **PulseView**   |

## Enlaces

* [Proyecto sigrok](https://sigrok.org/)
* [PulseView](https://sigrok.org/wiki/PulseView)
* [Analizador compatible Salease, en AlienExpress](https://es.aliexpress.com/item/1set-New-Arrival-USB-Logic-Analyze-24M-8CH-MCU-ARM-FPGA-DSP-debug-tool/1971933314.html?spm=2114.13010608.0.0.mFIXDj)
* [Placa con FPGA, Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki)
* [Icestudio](https://github.com/FPGAwars/icestudio)

## Autor

* [Juan Gonzalez-Gomez](https://github.com/Obijuan) (Obijuan)

## Licencia

![](https://github.com/Obijuan/videoblog/raw/master/Video-26-Analizador-Saleae/attribution-share-alike-creative-commons-license.png)


