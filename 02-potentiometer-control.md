# 2: Controlling with Potentiometer

Our solar array needs to track the sun smoothly, not just jump back and forth between two positions. To manually control the exact angle of our servo, we are going to add a **Potentiometer** (an analog dial). 

A potentiometer is simply a resistor that can change its resistance when you turn the knob. By reading the voltage that makes it through, our Arduino can tell exactly how far the dial has been turned.

## Building the ciruit

Leave your servo wired exactly as it is (powered by the rails, signal to Pin 2), then add the potentiometer.

Just like a thermistor a potentiometer is a potential divider. This means that 2 of its legs get connected to 5V and GND respectively while the 3rd leg gets connected to pin A5 on the Arduino.  
<img src="image-2.png" alt="alt text" width="60%" />

## Writing the Control Code

We need to read the dial (which gives us a number from 0 to 1023) and convert it into a pulse width for our servo (ranging from 500 microseconds for 0 degrees, up to 2500 microseconds for 180 degrees). 

To do this, we will use a handy Arduino maths function called `map()`. It automatically scales a number from one range into another!

**Copy the following code into your Arduino IDE then once again press the arrow to upload it to your Arduino. As you move the dial on the potentiometer, your servo should turn accordingly.**:

```cpp
// 2: Potentiometer Servo Control

int servoPin = 2;
// Define the analog pin for our dial
int potPin = A5; 

void setup() {
  pinMode(servoPin, OUTPUT);
}

void loop() {
  // 1. Read the dial's position (gives a value from 0 to 1023)
  int potValue = analogRead(potPin);

  // 2. Convert the dial reading into a pulse width!
  // We map the 0-1023 dial range to a 500-2500 microsecond pulse range.
  int pulseWidth = map(potValue, 0, 1023, 500,2500);

  // 3. Send the custom pulse to the servo
  digitalWrite(servoPin, HIGH);
  
  // Keep the power on for the exact number of microseconds we just calculated
  delayMicroseconds(pulseWidth); 
  
  digitalWrite(servoPin, LOW);

  // 4. Finish the 20-millisecond PWM cycle before looping again
  delay(20); 
}

```
