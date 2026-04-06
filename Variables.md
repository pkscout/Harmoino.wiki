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