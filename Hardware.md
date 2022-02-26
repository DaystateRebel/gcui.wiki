To communicate with the Daystate GCU v5 you will need a "1 wire" UART with a 5V TTL interface. 

To build the hardware you will require the following components
* 1 x 4k7 resistor
* 1 x 1N4148 Diode
* 1 x JST SH 1.0 5 pole plug with tails
* 1 x 5V USB-UART interface

![1wire_schematic](https://user-images.githubusercontent.com/100051760/155856369-4399efac-ef32-4252-bdcb-869a4cf28c21.png)

The PROG connector on the GCU PCB is shown below

![pgming_header](https://user-images.githubusercontent.com/100051760/155856647-ee646e1f-5f60-41a3-a3ef-cdcf6df6ea51.png)

Depending on the USB-UART hardware selected it may be possible to add the diode and resistor directly to the hardware's PCB

![small_1wire](https://user-images.githubusercontent.com/100051760/155856398-14a77e92-560c-4288-9770-840fc2c7d11c.jpg)



