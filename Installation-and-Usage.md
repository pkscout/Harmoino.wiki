# Prerequisites 
You must have a MQTT broker running already.  If you don't have one, you can [install the official Mosquitto Broker Home Assistant App](https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md).

# Installing
## Get the Arduino IDE
Yup, you're going to have to install an IDE to get this running.  I tried to make things as easy as I can, but this is the one thing I can't get around.  This isn't meant to be a complete tutorial on using the IDE, so you're going to get broad strokes here.You can get the [IDE from the Arduino web site](https://www.arduino.cc/en/software/#ide).
## Board Definition Packages
Once you have the Arduino IDE installed, you need to add an additional source for board definition packages.
1. Open the IDE.
1. Find the SETTINGS menu to open the settings (it's in slightly different places depending on your platform)
1. At the bottom of the settings page, there is an option called ADDITIONAL BOARD MANGER URLS.  Paste `https://espressif.github.io/arduino-esp32/package_esp32_index.json` into that field and click OK to save the settings.
## Download the Needed Arduino Sketch
Go to [the releases page for this repo](https://github.com/pkscout/Harmoino/releases) and download the current release.  Then unzip it and open the sketch in the HomeAssistantHub folder in the IDE.
## Custom Library for Home Assistant Integration
There is a really good library for Home Assistant integration, but the one thing it didn't do was let me set an entity category for device entities (so that things show up in the Sensors, Configuration, and Diagnostic areas in the Home Assistant device.  I've waited two years for the maintainer to merge my changes to allow that, but they haven't.  So you'll have to grab my fork and install it.  To do that:
1. Go to [the releases for my fork of the arduino-home-assistant package](https://github.com/pkscout/arduino-home-assistant/releases/) and download the release as a .zip file.
2. In the IDE go to SKETCH > INCLUDE LIBRARY > ADD .ZIP LIBRARY
3. Pick the .zip of arduino-home-assistant

Ta da!  The library is now installed.
## Configure the Software
In the IDE in the upper right corner there are three dots.  Click on that to get a menu and select NEW TAB.  Name the file `arduino_secrets.h`.  If you're using the Adafruit Feather board I mentioned, you can add the following:
```
#define BROKER_ADDR IPAddress(172,16,1,5)
#define BROKER_USER "mqtt user"
#define BROKER_PASS "mqtt password"
#define SECRET_SSID "Your wireless network name"
#define SECRET_PASS "Your wireless network password"
```
The BROKER_ADDR is the IP address of your MQTT broker.  If you're using the Mosquitto Broker Home Assistant App, that's the IP of your Home Assistant device.  If you're MQTT broker doesn't require a username/password, you can omit those from the file.

If you're using something other than GPIO8 and GPIO14 for the CSN and CE pins of the transceiver, you can add them to the file as well. 
```
#define CE_PIN 2
#define CSN_PIN 4
```
If you are using the wEPS32 board I mentioned, you can use this in the file instead.
```
#define BROKER_ADDR IPAddress(172,16,1,5)
#define BROKER_USER "mqtt user"
#define BROKER_PASS "mqtt password"
#define CE_PIN  2
#define CSN_PIN 4
#define USE_WIRED true
```
The USE_WIRED option is what tells the sketch to compile for a board that has an Ethernet port instead of WiFi.

If you need to do more configuration, look at [the Variables page](https://github.com/pkscout/Harmoino/wiki/Variables).
## Install Everything on the ESP32
You are almost there, I swear.  Plug your board into a USB port on your computer.  Once the board powers up, there is a menu to the right of the three blueish buttons where you can select the option SELECT OTHER BOARD AND PORT.  Find your board in the right hand list, then pick the USB port on the right (it will almost certainly have USB in the name).  After that, click the middle button (the one with the arrow pointing to the left), and that should compile the sketch and upload it to the board.  Once it's done, the board will reboot.

# Usage
If everything went right, you should be able to go into Home Assistant and find the new device.  It should be in SETTINGS > DEVICES & SERVICES > MQTT.  If you didn't change the name, it will be called Harmoino OpenHub.
## Pairing
You should see a bunch of sensors.  For right now focus on the Diagnostics section.  If RADIO STATUS says `On` and REMOTE ADDRESS says `ready for pairing` then you are good to go.  If the radio isn't on, you'll have to check the hardware setup and make sure you used the right SPI pins and that you either used the default CE/CSN pins or defined new ones during configuration.

Plug in your Harmony Hub and wait for it to finish booting.  Then press the Pair/Reset button on the back.  The Harmony Hub should start blinking red.  Relatively soon after that, you should briefly see a remote address appear in the REMOTE ADDRESS field and the Harmony Hub should stop blinking. The ESP32 will then reboot.  Once it's rebooted, you should see all the sensors become available again within a minute of boot.  If you see an address like `0xF305984508` in the REMOTE ADDRESS field and the RADIO STATUS says `On`, then you have succeeded.  If you click a button on the remote, you should see it in the Key Press sensor.
# About the Configuration Buttons
There are three buttons in the Configuration area.
- Reboot - this will do a soft reboot of the ESP32.
- Reset - this will erase the remote address from the ESP32 and reboot it.  It will come up in pairing mode again.
- Migrate - If you have a remote address for your remote but your hub doesn't work anymore, you can add it to the ESP32 manually.  You need to put `#define REMOTE_ADR 0xF305984508` (or whatever your remote address is) in your `arduino_secrets.h` file and then recompile the sketch and upload it to the board.  After the ESP32 reboots, push the MIGRATE button.  This will move the remote address to the ESP32 and reboot it. 