# 3 Options:
1. IR
2. UltraSonic
3. Bluetooth RSSI

# IR
IR sensors typically use amplitude response to measure distance. This varies depending on the surface, however making accurate measurement of distance difficult. The characteristics of the sensors are also non-linear, further complicating distance measurement. IR is a better choice for object detection when distance doesn't matter. Use of IR is not recommended for our purposes unless we are confident that we will know for sure the material that will be surrounding the bots.

Paper on use of IR for distance measurement: https://pdfs.semanticscholar.org/79ce/8e7294c2125749da28c85cdfa28f5c802f02.pdf

# UltraSonic
UltraSonic sensors typically use travel time, or Time of Flight (ToF), to determine distance. This varies a lot less than IR among different reflecting materials. The problem for US sensors is that the most accurate measurements come from surfaces that are almost normal to the sensor/emitter. If they are too far from normal, the waves get reflected away from the sensor. This would work if the bots stay relatively parallel to each other. Distance measurement during turns would be difficult as the bots would not be parallel.

Paper describing use of US and IR sensors together for distance measurement: http://waset.org/publications/6833

# Bluetooth RSSI
Received Signal Strength Indicator (RSSI) uses the strength of the beacon's signal as seen by the receiver (such as a smartphone). This is dependent on the Broadcasting power of the signal (kinda like signal strength). It is also dependent on how often the signals are sent, or how often they 'blink'. Bluetooth doesn't work constantly and the more often they blink, the more power is used. A happy medium would need to be found to limit battery usage and maximize accuracy. Also, using bluetooth RSSI would require each bot (in this case I'll assume 3) to have 3 blueSMiRF modules, as they have to be connected to each other. This is assuming, however, that the modules will only handle 1 connection at a time.

https://iotandelectronics.wordpress.com/2016/10/07/how-to-calculate-distance-from-the-rssi-value-of-the-ble-beacon/