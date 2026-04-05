# Requirements
## ESP32 board
You're going to need an ESP32 board that supports WiFi or the RTL8201 LAN chipset.  The board also needs to support SPI and define the pins for that via a board definition file.  The board needs to provide 3.3v on the header (as well as ground).  You also need two free GPIO pins (so a total of five pins given the three you need for SPI).
## NRF24L01+ Wireless Transceiver Module
This is the transceiver that will eventually listen for commands from the remote.  I got mine from [Amazon](https://www.amazon.com/HiLetgo-NRF24L01-Wireless-Transceiver-Module/dp/B00LX47OCY/) (not an affiliate link), but I'm sure you can find them other places too.
# 