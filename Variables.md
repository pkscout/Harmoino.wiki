Harmoino has variables you can set.  What is included below is the default.  If you put the `#define` in `arduino_secrets.h`, whatever you put there will override the default at compile time.
# Network Related
## Network Setup
```
#define SECRET_SSID ""
#define SECRET_PASS ""
```
If you are using a board with WiFi, the SSID and password for the wireless network.
```
#define USE_WIRED false
```
If you are using board with a supported Ethernet support, set this to `true`.
## MQTT Setup
```
#define BROKER_ADDR IPAddress(172,16,1,5)
```
This is required.  Without it the sketch won't even compile.
```
#define BROKER_PORT 1883
#define BROKER_USER "mqtt user"
#define BROKER_PASS "mqtt password"
```
You only need to change the port if you're using MQTT broker on a non-standard port.  The USER and PASS are only needed if your MQTT broker requires authentication.
# Hardware Related
## Transceiver Related
```
#define REMOTE_ADR 0
#define CE_PIN 14
#define CSN_PIN 8
#define RADIO_CH 5
```
Use REMOTE_ADR if you are going to migrate an existing, known remote address manually.  The RADIO_CH can be any value of 5, 8, 14, 17, 32, 35, 41, 44, 62, 65, 71 or 74.  CE_PIN and CSN_PIN should match the two GPIOs you are using for the transceiver.
## Ethernet Related
```
#define PHY_ADR 0
#define PHY_RESET -1
#define SMI_MDC 16
#define SMI_MDIO 17
#define ETH_PHY_SET ETH_PHY_RTL8201
#define ETH_GPIO_CLK_SET ETH_CLOCK_GPIO0_IN
```
These are all the settings included when you call `ETH.begin()`.  If your RTL8201 needs a different configuration, you can change these to what you need.
# Device Related
## Global Options
```
#define DEVICE_NAME "Harmoino OpenHub"
#define CLICK_DURATION 500
#define WAIT_DURATION 200
#define SECOND_REPEAT_DURATION 1000
#define FURTHER_REPEAT_DURATION 250
```
CLICK_DURATION is the maximal duration of a click in ms, and minimal duration for a long press.  WAIT_DURATION is the time in ms to wait after a click to register additional clicks.  SECOND_REPEAT_DURATION is the time in ms to start repeating inputs for type 1 command.  FURTHER_REPEAT_DURATION is time in ms between subsequent repeated inputs for type 1 commands.
## Per Button Options
Every button is defined as one of three types.  You change the type by changing the number for the button.
- Type 0 : Only accept single clicks separated nu button releases (most responsive)
- Type 1 : Generated repeated clicks when button is held 
- Type 2 : Registers single clicks, double clicks, multiple clicks (three or more), or long presses
```
#define CMD_OK 0
#define CMD_UP 1
#define CMD_DOWN 1
#define CMD_LEFT 1
#define CMD_RIGHT 1
#define CMD_VOL_UP 1
#define CMD_VOL_DOWN 1
#define CMD_CH_UP 1
#define CMD_CH_DOWN 1
#define CMD_MUTE 0
#define CMD_RETURN 0
#define CMD_EXIT 0
#define CMD_MENU 0
#define CMD_DVR 0
#define CMD_GUIDE 0
#define CMD_INFO 0
#define CMD_RED 0
#define CMD_GREEN 0
#define CMD_YELLOW 0
#define CMD_BLUE 0
#define CMD_BACKWARD 1
#define CMD_FORWARD 1
#define CMD_PLAY 0
#define CMD_PAUSE 0
#define CMD_STOP 0
#define CMD_REC 0
#define CMD_MUSIC 2
#define CMD_TV 2
#define CMD_MOVIE 2
#define CMD_OFF 0
#define CMD_NUM0 0
#define CMD_NUM1 0
#define CMD_NUM2 0
#define CMD_NUM3 0
#define CMD_NUM4 0
#define CMD_NUM5 0
#define CMD_NUM6 0
#define CMD_NUM7 0
#define CMD_NUM8 0
#define CMD_NUM9 0
#define CMD_DOTDOT 0
#define CMD_DOTE 0
#define CMD_LIGHT1 0
#define CMD_LIGHT2 0
#define CMD_SOCKET1 0
#define CMD_SOCKET2 0
#define CMD_PLUS 0
#define CMD_MINUS 0
```

