Welcome to the myAirSensor wiki!
The project aims to develop a network of plug-and-play IoT sensors for real-time air quality monitoring, detecting pollutants such as particulate matter (PM10, PM2.5) and harmful gases (NO2, CO, CO2, VOC) to provide accurate and timely data on ambient air quality.

# **IMPORTANT**

BEFORE CONNECTING PINS, MAKE SURE THAT YOU HAVE THE MANUAL OF YOUR ESP32 BOARD, IN ORDER TO CHECK THE NAME OF EACH PIN AND ITS FUNCTION

WHEN YOU CONNECT YOUR ARDUINO TO A USB PORT, ALWAYS REMEMBER TO CONNECT IT TO THE SAME PORT, BECAUSE YOU HAVE TO INSTALL A DRIVER (CH341SER.EXE, LOADED INTO THE DRIVE) IN ORDER TO LET YOUR PC SENDING DATAS TO ESP32 BOARD

PUT ALL THE .h FILE INTO THE SAME FILE FOLDER OF YOUR .ino FILE

IF YOU WANT TO CONNECT A LCD I2C, SEARCH ON THE INTERNET THIS LINK: https://randomnerdtutorials.com/esp32-esp8266-i2c-lcd-arduino-ide/ , IN ORDER TO GUIDE YOU FOR THE CONNECTIONS

INTO THE CODE, REMEMBER TO CHANGE THE NAME OF "SSID" AND "PASSWORD" WITH YOU INTERNET SSID AND PASSWORD

INTO THE CODE, REMEMBER TO CHANGE THE NAME OF "SERIALNUMBER", "MODEL", "CITY" AND "ADDRESS" WITH YOUR INFORMATION


# LIBRARIES

* ArduinoBLE by ARDUINO

* Adafruit BusIO by Adafruit

* Adafruit CCS811 Library by Adafruit

* Adafruit GFX Library

* Adafruit MPL3115A2 Library by Adafruit

* RTC by Manjunath CV

* ArduinoJson by Benoit

* DS3231 by Andrew Wickert

* HttpClient by Andrian McEwen

* Time by Michael Margolis

* esp32 by espressif

Each Library can be installed by searching the name into the "Library Manager" section onto the Arduino APP.

# *CONNECTIONS ESP32*
------------------

## RTC

GND -----> GND
VCC -----> 5V
SDA -----> SDA PIN
SCL -----> SCL PIN

--------------------

## MICRO SD READER

VCC -----> 5V
CS  -----> GPIO5
MOSI -----> GPIO23
SCK -----> GPIO18
MISO -----> GPIO19
GND -----> GND

---------------------

## MPL3115A2

V1N(VCC) -----> 5V
GND -----> GND
SCL -----> SCL
SDA -----> SDA

---------------------

## CCS811

VCC -----> 5V
GND -----> GND
SCL -----> SCL
SDA -----> SDA
WAK -----> GND

--------------------







