### Circuit Diagram 
The final circuit connected to the lamp looks something like this

<img src="https://github.com/dakshsrivastava/HomeAutomation/blob/master/Resources/Final%20Circuit.png" alt="Final circuit">

Arduino  | ESP8266 | Relay
---      |      ---|   ---
GND      |      GND|   GND
3.3v     |      VCC|     -
3.3v     |    CH_PD|     -
5v       |        -|   VCC
7 Digital|        -|    In
Tx       |       Rx|     -
Rx       |       Tx|     -