### Software development environment
The software for this project is setup as a Platformio project for Visual Studio Code.
Therefore the needed external libraries are automatically installed.

In the project .\src subdirectory is an example config_example.h 
That needs to be copied to config.h and edited.

### Edit src\config.h
The following changes need to be made to reflect your installation's situation:
```
const char* ssid     = "<Your SSID>"; // ESP32 and ESP8266 uses 2.4GHZ wifi only
const char* password = "<Your Wifi password>"; 
```
With the editor the Wifi credentials need to be entered at the appropriate lines.

```
const char* devicename = "ESP32D0WDQ6";
#define mqtt_server "192.168.1.15"
```
The IP address of the MQTT server above is available to enable monitoring of the sensordata. It is not mandatory to edit this in case you do not need it to be sent to a MQTT broker

```
//Your Domain name with URL path or IP address with path
const char* serverName = "http://192.168.1.21:8080/sensor_data";
```
Data from the sensor will be send to the IOTA Tangle by means of the HTTP Streams gateway. An on-site gateway can be configured using a Raspberry Pi. The IP address and portnumber need to be entered above.



Also the parameters for the rainwater-barrel need to be adjusted. The dimensions are metric, also in centimeters.
```
const double Pi = 3.1415926535897932384626433;

// Metrics of the rainbarrel, in this case a cut off conical bucket
//   Radius at the maximum waterlevel
const float TopRadius = 45.75;
```
The topradius of the barrel will be wider in case of a regular cone shaped barrel. In case of a cylindrical container the topradius will be equal to the bottomradius. 
```
//   Radius at the bottom
const float BottomRadius = 35.001;
```

```
//   Height when water is at maximum waterlevel
const float Height = 98.5;
```
The height must be the distance measured straight down, not slanted along the barrel wall.

### Compilation
The software than can be compiled and flashed into the ESP32 processor