<h2>Midterm Overview</h2>

<p>For my Midterm Chip Interface Project, I interfaced the Arduino Zero Micro Controller with two Sparkfun Sensors, the Vibile Spectrum Luminosity Sensor and the Soil Moisture Sensor.  I applied these sensors in order to create a module that uses 3 LEDs to display the "Happiness" of a plant base on the metrics collected from the two sensors.</p>

<h3>Luminosity Sensor</h3>
<p>The Luminosity Sensor is a frame capture sensor that can measure the Luminous Flux per Square Meter (LUX) of ambient at one of 3 frame rates depending on the ambient lighting conditions.  This sensor uses serial communication in order to communicate with the Arduino Zero via SDA and SCL ports.</p>

<h4>Advantages</h4>
<p>This sensor has a library to aid developers.  The particular library that I was able to find allowed the developer to easily send a 16 bit word to the Arduino that evaluated to the Ambient LUX if converted into a decimal value.  This made it extremely easy for me to </p>