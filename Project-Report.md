# Heart Rate Monitor System

### Video Demo Link: https://www.youtube.com/watch?v=H7mhuFZY_C8&t=14s

### Main Ideas:
Under normal situations, people's heartbeat is between 60 and 100 beats per minute, when people exercise their heartbeat will grow to between 110 and 140 beats per minute. But many people can't know their physical condition well when they are exercising, so this design allows people to know their heart rate directly during exercise, and then to reduce the risk of too fast heart rate by LED flashes and buzzer ring. Besides, these heart rate data and temperature data will be transmitted to the mobile phone for family or friends to monitor at any time, that friendly for people who exercise alone. 

### How it Works:
This heart rate monitor system mainly obtained analog data from a pulse sensor and a temperature sensor, then converted to digitally displayed on the LCD screen, also I add an OLED screen here to display cardiogram monitored in real time. The rest, I used two LEDs and a buzzer, when the whole system starts to monitor people's heartbeat, the buzzer will ring with the heartbeat frequency of people. And then the LED will flashes with people heartbeat frequency, since the heart rate during exercise is between 110 and 140 beats per minute, and the heart rate during quiet between 60 and 100 beats per minute, so I set the red LED flashes only when this number higher than 140 or lower than 60, and the green LED flashes only in the remaining cases. Finally, I used a button to control the beginning of the whole system, the entire system can only start working after the button is pressed. For the Web page part, I used an ESP8266 WiFi module connects to Arduino UNO board, and then transmit pulse sensor data and temperature sensor data to the network, then design a web page showing people's real-time heart rate and body temperature.

### Circuit Diagram:
![](https://github.com/hexin1207/ECE-387-Final--Embedded-System/blob/master/image.PNG)

### Cost and Time Estimates: 
* Arduino UNO:$15
* Pulse sensor:$24.89
* LCD screen:$5.99
* 0.96 Inch OLED: $6.99
* TMP36 temperature sensor: $1.5
* ESP8266 WiFi module: $8.39
* Buzzer/LEDs/Button/Wires: $5

Total costs: $67.76

Total time spent: 20 hours

### Future Improvement:
First, this heart rate monitoring system can be more portable, so that people can wear it on the wrist during exercise. Then remove the LCD screen and add all functions to OLED screen, and put this OLED on the wrist to see real-time heart rate and the cardiogram. Also, I need to replace a higher precision human body temperature sensor to the system, since the data I have monitored by the TMP36 temperature sensor is very inaccurate. At last, optimize the web design and add APP function to make the whole system look more human.

### References:

https://pulsesensor.com/ 

https://randomnerdtutorials.com/guide-for-oled-display-with-arduino/ 

https://learn.adafruit.com/adafruit-bme280-humidity-barometric-pressure-temperature-sensor-breakout/arduino-test 

https://www.instructables.com/id/ESP8266-WiFi-Module-for-Dummies/ 
