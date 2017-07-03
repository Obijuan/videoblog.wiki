# VideoBlog 26

**VER VIDEO**:

[![Click to see the youtube video](http://img.youtube.com/vi/Gp6bjjnI1Oo/0.jpg)](https://www.youtube.com/watch?v=Gp6bjjnI1Oo&list=PLmnz0JqIMEzVo7w2pv6Q04QgRaBTkqR30&index=25)

* **Fecha**: 2017/Julio/3

## Descripción

Ejemplo de uso de un **analizador lógico compatible Saleae**, con el software libre **Pulseview**, que es parte del [proyecto Sigrok](https://sigrok.org/). El objetivo de este proyecto es crear un **software libre** que permita utilizar los **analizadores lógicos** del mercado. Utilizaremos circuitos sintetizados en la placa con **FPGA** [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki) para las pruebas. Se muestran dos ejemplos de captura. Uno a baja frecuencia, mostrándose el valor de un **pulsador externo**. En el segundo se capturan los datos transmitidos por el puerto serie de la FPGA, a **115200 baudios**.

## Analizador lógico compatible Saleae

Los [analizadores lógicos Saleae](https://www.saleae.com/) funcionan por USB y son muy compactos. El más barato se puede comprar por unos $100. Sin embargo, existe una alternativa china extremadamente barata (menos de 10€) que se puede usar con el software libre **PulseView**.

* Frecuencia de funcionamiento: **24MHz**
* **8 Canales**
* Software: PulseView (Libre y multiplataforma). [Proyecto Sigrok](https://sigrok.org/)
* [Enlace para compra en AlienExpress](https://es.aliexpress.com/item/1set-New-Arrival-USB-Logic-Analyze-24M-8CH-MCU-ARM-FPGA-DSP-debug-tool/1971933314.html?spm=2114.13010608.0.0.mFIXDj)

## Ejemplo 1: Señal de un pulsador

## Ejemplo 2: Señal de un transmisor seria asíncrono a 115200 baudios

## Guion

-Mostrar el analizador. Datos: 24Mhz. 8 canales. USB. Software libre
-ejemplo 1: Conexion pulsador. Lectura por canal 8
  * Circuito en icestudio 0.3.  Pulsador externo que entra por D13 y sale por D0
  * PUlse view: Configuracion canal 0
-Ejemplo 2: Transmisor serie
  * Envío de un caracter cada vez que se aprieta pulsador externo
  * Mostrar su recepción en el ScriptCommunicator
  * Mostrar cómo se captura con Pulse view
  * Configuracion con trigger
  * Protocolo serie


## Enlaces


