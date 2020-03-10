# Welcome to the DomotzLight wiki!

With this project you can create a smart light based on Ws2811/WS2812/SK6812 or other similar led strips with a NodeMCU or Wemos D1 Mini (or other Esp8266 based boards) that provides also manual control through a rotary encoder.

With the rotary encoder you can
* switch ON/OFF 
* dimming
* change color

The NodeMCU is flashed with the EspHome script [espHome_DomotzLight.yaml](https://github.com/MrDomotz/DomotzLight/blob/master/espHome_DomotzLight.yaml)


[![Domotz Light](http://i3.ytimg.com/vi/VUFVaLq-ehk/maxresdefault.jpg)](https://www.youtube.com/watch?v=VUFVaLq-ehk "Domotz Light")

# For this project you need
* Led Strip WS2811/2812/SK6812
* Rotary Encoder
* NodeMcu / Wemos D1 Mini

# Connections based on the EspHome script (you can modify the pin assignment)

NodeMCU D1 –> Rotary Encoder A (CLK)

NodeMCU D2 –> Rotary Encoder B (DT)

NodeMCU D5 –> Rotary Encoder Push Button (SW)

NodeMCU 5V –> Rotary Encoder Vcc (+)

NodeMCU GND –> Rotary Encoder Gnd (GND)


NodeMCU RX (GPIO3) –> Led Strip Data

NodeMCU GND –> Led Strip Ground

NodeMCU 5V –> Led Strip +5V (Max 10/20 led)

# Create EspHome binaries
Use the script linked below to get the EspHome script needed to create the binaries for the NodeMcu.
https://github.com/MrDomotz/DomotzLight/blob/master/espHome_DomotzLight.yaml



