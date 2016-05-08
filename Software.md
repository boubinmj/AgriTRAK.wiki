#II Transmitter Node

![](https://github.com/boubinmj/AgriTRAK/blob/master/Images/AgriTrak%20Control%20Flow%20-%20High%20Level.png)


## Receiving Data from Sensors

Each sensor is interfaced with the ATMega328p using the Arduino Uno.  Each has a unique chip interface.

###Luminosity Sensor

The Luminosity Sensor uses a chip specific library to interface with the ATMega.  The library is simply named after the chip.  AgriTRAK creates a TSL256x object instantiated as tsl in the code.  In the code snippet below, you can see the setup of the tsl object.  The object requires the users to select a frame rate and an intensity level.  

In order to communicate metrics to the ATMega, the chip uses I2C communication, and it connected easily to the SCL and SDA Analog ports on the Arduino Uno board.

![](https://github.com/boubinmj/AgriTRAK/blob/master/Images/tsl.PNG)

###UV Sensor

The UV sensor contains an included library function that outputs a UV value to the user.  This function is called mapFloat.  However, in order to access the true UV Intensity with accuracy, the program must also compare the output of this function to a reference 3.3V value.  The readUv() function shown below implements this comparison.

![](https://github.com/boubinmj/AgriTRAK/blob/master/Images/readUv.PNG)

###Temperature Sensor

The temperature sensor uses the OneWire library to communicate with the ATMega.  Below is the getTemp() method that is used by AgriTRAK to calculate the temperature in Celcius.  This method is based on a method that was provided as sample code for the temperature sensor.

![](https://github.com/boubinmj/AgriTRAK/blob/master/Images/temp.PNG)

###Soil Moisture Sensor

The soil Moisture sensor acts as a simple variable resistor.  The sensor has a very high resistance when the amount of moisture is low, and the sensor has a higher resistance (and therefore a lower voltage output) when the soil moisture increases.

![](https://github.com/boubinmj/AgriTRAK/blob/master/Images/readSoil.PNG)

## Transmitting Data

Sensor Data is Transmitted from the RF Link transmitter using a protocol that looks like:

| 'x' |  '/' | soil moisture value |  '/' | temperature value |  '/' | UV Intensity Value |  '/' | Visible Spectrum Intensity |  '/' | Infrared Intensity |  '/' | '0' |

This data is all added to a string and the converted to a char* so that it can be transmitted using the VirtualWire Library.  This process of combining all data in to one message can be seen in the method called messageBlock(). 

The transmit() method then uses the VirtualWire Library to transmit the message using the default TX pin that is used by the library.  This code can be seen below. 

![](https://github.com/boubinmj/AgriTRAK/blob/master/Images/Transmission.PNG)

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

1. `if(uv < uvThreshold)` - this line checks to see if the UV reading is lower than the uvThreshold.
    * `countLightTime` is set to true to signal that lightTimeCounter should begin counting 
    * `growLightOn()` is called, turning the light on.
2. `else if (lightTimeCounter == lightOnTime)` - if the UV light is on and has been on for set "lightOnTime"
   * `growLightOff()` is called, turning the light off
   * `lightTimeCounter` is set to 0 for the next time the UV light will be turned on
   * `countLightTime` is set to false, signaling that the UV light is off and the lightTimeCounter should not be incremented

Lower down in `void loop()`, the following logic is also implemented:
`if(countLightTime){`
    `lightTimeCounter++;`
  `}`
This increases the lightTimeCounter only if countLightTime is true. The only way countLightTime is set to true is when the light is turned on.



***

# Receiver Node

![](https://github.com/boubinmj/AgriTRAK/blob/master/Images/Receiver%20Control%20Flow.png)

The Receiver Node is comprised of two completely independent programs: one on the Arduino Uno and one on the ESP8266 wifi microcontroller. The Arduino Uno is responsible for receiving the data wirelessly transmitted from the transmitter node and serially transmitting this data to the ESP8266. The ESP8266 is responsible for serially receiving the data and creating a web server with this data.

## Arduino Uno
### Receiving Data

Below the decode() method can be seen.  This method decodes the message that has been received by the RF receiver on the receiver node.  The receiver takes in the data in the form:

| 'x' |  '/' | soil moisture value |  '/' | temperature value |  '/' | UV Intensity Value |  '/' | Visible Spectrum Intensity |  '/' | Infrared Intensity |  '/' | '0' |

The decode method parses through the data which is deliver as a char*.  It uses the strtok method with '/' as the deliminator to separate each char of sensor data from the other.  The loop seen below stores each parsed char* into a cell of a char** so that each char* is stored independently.  Then the method uses the atoi function to cast the char values to their integer values (not ASCII).  The integers are then stored into global variables that do not need to be returned.

![](https://github.com/boubinmj/AgriTRAK/blob/master/Images/Decode1.PNG)
![](https://github.com/boubinmj/AgriTRAK/blob/master/Images/Decode2.PNG)

### Serially Transmitting Data

Serially transmitting data is a fairly straightforward process. By using the function `Serial.println("Message")`, whatever is inside of the quotation marks will be serially transmitted at a baud rate specified in the setup loop. In this case, we used a baud rate of 9600. 

In order to transmit data from four sensors in one message, we concatenated one string, called `String transmission` with all of the necessary data and broke it up with the symbol, $. 

We then used the following line: `Serial.println(transmission);`

## ESP8266
### Serially Receiving Data

In order to receive the data in the format it was sent, the baud rate of the ESP8266 must be the same as the Uno. We then created four strings called serialReading, serialReading2, etc. 

To break up the concatenated string that was sent, we used the function `Serial.readStringUntil('$')`. This function reads until it sees the character specified. This function after checking for incoming transmissions using the function `Serial.available()`. In order to save all four strings, the following code was used:
* ` int incoming = Serial.available();`
* ` if(incoming>0){`
   * `  serialReading = Serial.readStringUntil('$');`
   * `         serialReading2 = Serial.readStringUntil('$');`
   * `         serialReading3 = Serial.readStringUntil('$');`
   * `         serialReading4 = Serial.readStringUntil('$');`
* `     } `


### Creating Web Server and Displaying AgriTRAK data

In order to create a web server with the ESP8266, we made use of the `ESP8266WiFi`library. A few useful functions are as follows:
* `WiFiServer server()` - creates a wifi server object
* `WiFi.mode(WIFI_AP);` - sets WiFi mode as server
* `WiFi.softAP('Name', 'Password');` - creates server with specified name and password
* `server.begin();` - starts the WiFiServer object created 
* `WiFiClient client = server.available();` - creates WiFiClient object that attempts to connect to the server
* `client.print(String);` - prints String to the WiFiClient object. This is how you populate the web page with information

We used a page variable, called `String s`, that was repeatedly concatenated with all the information necessary for a webpage. This means that it was concatenated with HTML and CSS information to style the web page, as well as the `serialReading` String variables to display the necessary data.