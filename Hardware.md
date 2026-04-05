# Requirements
## Harmony Hub Remote
I know.  It feels like it should go without saying, but you need the Harmony Hub and remote if you're going to use the remote.  Amazingly, you can still [pick these things up](https://www.amazon.com/Logitech-915-000194-Harmony-Control-Smartphone/dp/B00ZYIFXSM/), and the remote is still one of the best ones I've ever used.  You'll only need the hub for the initial pairing.  After that, you can put it in the attic somewhere and thing fondly of what could have been.
## ESP32 board
You're going to need an ESP32 board that supports WiFi or the RTL8201 LAN chipset.  The board also needs to support SPI and define the pins for that via a board definition file.  The board needs to provide 3.3v on the header (as well as ground).  You also need two free GPIO pins (so a total of five pins given the three you need for SPI).
## NRF24L01+ Wireless Transceiver Module
This is the transceiver that will eventually listen for commands from the remote.  I got mine from [Amazon](https://www.amazon.com/HiLetgo-NRF24L01-Wireless-Transceiver-Module/dp/B00LX47OCY/), but I'm sure you can find them other places too.
# Wiring Things Up
You need to wire the NRF24L01+ to your ESP32 by connecting the three SPI pins (MISO, MOSI, and SCK), the two radio pins for CE and CSN (pins 14 and 8 respectively are the default, but you can change that in the software configuration before compiling), 3.3v (do **NOT** use a 5v pin - you will fry the transceiver), and GND.  The only documentation I've found for the NRF24L01+ pins is in a forum post on the internet, so I'm including it here.

<img width="230" height="241" alt="b421482fb2f9c697f6eecdac9b9c871046985499" src="https://github.com/user-attachments/assets/2df56fb9-d8f5-4fd0-9a7f-657b9e291c21" /> <img width="266" height="200" alt="9ce3c2dce2da225fb15184ba52acf1474598d193" src="https://github.com/user-attachments/assets/cb200802-0bfe-4e6e-983a-29c4f8006dd1" />
## Adafruit Feather Example
My first try with this was using an Adafruit ESP32-S3 Feather.  The default pins for CE and CSN will work fine, so there's a minimum amount of configuration you have to do to get everything working with this board.

## Parts
Here are the parts you need:
- [Adafruit ESP32-S3 Feather](https://www.adafruit.com/product/5323) (any feather will probably work - although you might have to double check the default pins)
- [NRF24L01+](https://www.amazon.com/HiLetgo-NRF24L01-Wireless-Transceiver-Module/dp/B00LX47OCY)
- [Seven 3" female to female jumper wires](https://www.adafruit.com/product/794)
- [Two M2.5x5mm screws](https://www.amazon.com/dp/B0DLKG6JK6) (if you are printing the case provided in this package)

Here's what it looks like with all the pins connected.

![IMG_0060](https://github.com/user-attachments/assets/42680960-2f34-4356-9c60-4442360d968b)
