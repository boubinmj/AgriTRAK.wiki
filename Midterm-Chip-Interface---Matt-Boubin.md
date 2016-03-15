<h2>Midterm Overview</h2>

<p>For my Midterm Chip Interface Project, I interfaced the Arduino Zero Micro Controller with two Sparkfun Sensors, the Vibile Spectrum Luminosity Sensor and the Soil Moisture Sensor.  I applied these sensors in order to create a module that uses 3 LEDs to display the "Happiness" of a plant base on the metrics collected from the two sensors.</p>

<h2>Luminosity Sensor</h2>
<p>The Luminosity Sensor is a frame capture sensor that can measure the Luminous Flux per Square Meter (LUX) of ambient at one of 3 frame rates depending on the ambient lighting conditions.  This sensor uses serial communication in order to communicate with the Arduino Zero via SDA and SCL ports.</p>

![Luminosity Sensor Image](https://cdn.sparkfun.com//assets/parts/8/6/4/4/12055-03.jpg)

<h4>Advantages</h4>
<p>This sensor has a library to aid developers.  The particular library that I was able to find allowed the developer to easily send a 16 bit word to the Arduino that evaluated to the Ambient LUX if converted into a decimal value.  This made it extremely easy for me to use the data to accurately determine how comfortable the plant is in a given setting of ambient light.</p>

<h4>Disadvantages</h4>
<p>The library that I used for this chip was originally written for an AVR board, and because I am using the Arduino Zero, I had to make a few minor changes to the library in order to allow it to interface with the board correctly.</p>

<h2>Soil Moisture Sensor</h2>
<p>The Soil Moisture Sensor is made by Sparkfun.  It uses the surface area of the two prongs to determine the level of moisture present when the prongs are covered with soil.</p>

![Soil Moisture](https://cdn.sparkfun.com/assets/learn_tutorials/3/9/0/soilmoiosture.jpg)

<h4>Advantages</h4>
<p>The Soil Moisture Sensor is easy to interface with a micro controller, because it only uses three pins: Power, Ground, and a variable analog voltage output that indicates the moisture level of the soil.</p>

<h4>Disadvantages</h4>
<p>This sensor returns an analog voltage signal when interfaced with a micro controller that is usually quantised to an 8 bit value.  This 8 bit value must be interpreted by the developer because it is not consistent with and standard unit of measurement</p>

<h2>Micro Controller: Arduino Zero</h2>
<p>This midterm project uses the new Arduino Zero.  This board is similar but different than the more commonly used Arduino Uno with which many developers are familiar</p>

![Arduino Zero](https://www.arduino.cc/en/uploads/Main/Zero_Usb_Ports.jpg)

<h4>Specs</h4>
<lu>
<li>32 Bit ARM Core</li>
<li>48MHz Clock Speed</li>
<li>256KB of Flash Memory</li>
<li>32KB of SRAM</li>
</lu>

<h4>Advantages</h4>
<p>The Arduino Zero uses two Micro USB ports to interface with a general purpose computer and power.  The Programming Port has access to an on-board debugger.  The serial port has the ability to access the SAM D21 Processor on the board directly without going through the depbugger.</p>

<h4>Disadvantages</h4>
<p>The Arduino Uno has an ARM Cortex Processor instead of an AVR Series processor, and this makes development outside of the arduino IDE and without the SAMD21 bootloader more difficult.</p>

<h2>Chip Interface</h2>
<p>I interface the Arduino Zero and the Two Chips to create an module that determines the "Happiness" of a plant.  The environment is meant to have software that can be configured to express the preferences of a variety of plants.  In the particular software state that I have uploaded to the Midterm repository, the software is configured to a plant that prefers a desert environment.</p>