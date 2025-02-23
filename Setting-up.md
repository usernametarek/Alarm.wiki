<h2>Setting up</h2>
<h3>GPIO Pin Configuration</h3>

1. **Ultrasonic Sensor (HC-SR04)**
   - TRIG: GPIO 16 
   - ECHO: GPIO 20
   - VCC : 5V
   - GNG : GROUND

2. **Buzzer**
   - S: GPIO 26 
   - V: 3.3V
   - G: Ground

3. **LED**
   - R: GPIO 21 
   - V: 3.3V
   - G: Ground

4. **LCD Display**
   - RS: GPIO 6 (D6)
   - E: GPIO 10 (D10)
   - DB4: GPIO 22 (D22)
   - DB5: GPIO 27 (D27)
   - DB6: GPIO 17 (D17)
   - DB7: GPIO 4 (D4)
   - RW: Ground
   - VSS: Ground
   - VDD: 5V
   - V0: Connect to the second potentiometer S pin
  
    ![lcd_gpio](https://github.com/user-attachments/assets/e38ac850-0ef9-4add-9664-122225a9e3f3)


5. **ADS1115 Module**
     - SDA: GPIO 2 
     - SCL: GPIO 3
     - VDD: 3.3V
     - GND: Ground
     - A0: Connect to the first potentiometer S pin

6. **Potentiometer 1**
   - S: Connect to the ADS1115's analog input (A0).
   - V: 3.3V
   - G: Ground

7. **Potentiometer 2**
   - S: Connect to the LCD Display V0 Pin
   - V: 5V
   - G: Ground
  
<h3>Software Requierements</h3>
<ol>
    <li>Python 3</li>
</ol>
    
<h4>Required libraries</h4>
<ol>
    <li><strong>sys</strong>: Provides functions and variables for manipulating the runtime environment.</li>
    <li><strong>busio</strong>: Used for I2C communication.</li>
    <li><strong>board</strong>: Defines pin names for the LCD screen.</li>
    <li><strong>time</strong>: Provides functions for manipulating time.</li>
    <li><strong>pigpio</strong>: Used to control GPIO on a Raspberry Pi.</li>
    <li><strong>digitalio</strong>: Allows working with digital pins (reading and writing).</li>
    <li><strong>threading</strong>: Provides tools for creating and managing threads.</li>
    <li><strong>adafruit_ads1x15</strong>: Library for interacting with analog-to-digital converters.</li>
    <li><strong>ADS1115</strong>: Specific class for the ADS1115 model.</li>
    <li><strong>AnalogIn</strong>: Used to read analog inputs.</li>
    <li><strong>adafruit_character_lcd</strong>: Library for controlling a character LCD.</li>
</ol>


