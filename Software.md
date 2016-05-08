# Transmitter Node

![](https://github.com/boubinmj/AgriTRAK/blob/master/Images/AgriTrak%20Control%20Flow%20-%20High%20Level.png)



## Actuator Logic

![](https://github.com/boubinmj/AgriTRAK/blob/master/Images/AgriTrak%20Actuator%20Logic.png)

AgriTRAK is comprised of two actuators: a water pump that waters the plant if soil moisture level is below a set threshold value and a UV grow light that turns on if UV light is below a set threshold value.

The logic for both of these functions was written so that there is no blocking occurring if an actuator is activated. A simple blocking function would be one that turns an actuator on, delays for a set amount of time, and then turns the actuator off. The problem with this is that the whole system is at a standstill while the actuator is on, not allowing the system to transmit data or take sensor readings.

The way our code is written, actuators will turn on and off while not interfering with reading or transmitting sensor data.

The functions for the UV light and water pump are written the same way, but we will look at the UV light logic from start to finish:

There are four variables associated with the UV light logic: 
* `int uvThreshold` - the UV threshold for which, if the sensor reading falls below this value, the UV light will turn on
* `int lightOnTime` - how many cycles of `void loop()` the light will stay on for. Each cycle is approximately 2 seconds.
* `int lightTimeCounter = 0;` - used to count what number cycle the light has been on for
* `bool countLightTime = false;` - set to false to begin. Will be set to true if the light turns on. Signals that lightTimeCounter should begin increasing

Within the `void loop()`, the following happens:
1. `if(uv < uvThreshold)` - this line checks to see if the UV reading is lower than the uvThreshold. If it is, `countLightTime` is set to true to signal that lightTimeCounter should begin counting and `growLightOn()` is called, turning the light on.

***

# Receiver Node