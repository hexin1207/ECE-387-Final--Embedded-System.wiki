# Heartrate Monitor System

### Video Demo Link:

### Main Ideas:
Under normal situations, people's heartbeat is between 60 and 100 times per minutes, when people exercise their heart rate will grow to between 110 and 140 times per minutes. But many people can't know their physical condition well when they are exercising, so this design is to let people know their heart rate directly during exercise and reduce the situation of heart rate too fast. Besides, these heart rate data will be transmitted to the mobile phone for family or friends to monitor at any time. 

### How it Works:


### Circuit Diagram:



### Cost and Time Estimates: 
* Arduino UNO:$15
* Pulse sensor:$24.89
* LCD screen:$5.99
* 0.96 Inch OLED: $6.99
* LM35 temperature sensor: $1.5
* ESP8266 WiFi module: $8.39
* Buzzer/LEDs/Button/Wires: $5

Total costs: $67.76

Total time spent: 20 hours

### Future Improvement:
First, this heart rate monitoring system can be more portable, so that people can wear it on the wrist during exercise. Then remove the LCD screen and add all functions to OLED screen, and put this OLED on the wrist to see real-time heart rate. Also, replace a higher precision human body temperature sensor to the system, since the data I have monitored by the LM35 temperature sensor is very inaccurate. At last, optimize the web design and add APP function to make the whole system look more human.

### References:

https://pulsesensor.com/ 

https://randomnerdtutorials.com/guide-for-oled-display-with-arduino/ 

https://learn.adafruit.com/adafruit-bme280-humidity-barometric-pressure-temperature-sensor-breakout/arduino-test 

https://www.instructables.com/id/ESP8266-WiFi-Module-for-Dummies/ 
