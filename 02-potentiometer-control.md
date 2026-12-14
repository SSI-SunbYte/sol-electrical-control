# 02 Building the Circuit - Adding the Potentiometer & Controlling the Servo

Our solar array needs to track the sun smoothly, not just jump back and forth between two positions. To manually control the exact angle of our servo, we are going to add a **Potentiometer** (an analog dial). 

A potentiometer is simply a resistor that can change its resistance when you turn the knob. By reading the voltage that makes it through, our Arduino can tell exactly how far the dial has been turned.

## Wiring the Potentiometer

Leave your servo wired exactly as it is (powered by the rails, signal to Pin 2). Now let's add the dial:

1. Place the potentiometer - the white dial with three pins, the two pins in the front should go in F20 & F22, and the one pin in the back goes to D21![STEP 1](STP01.jpeg)
2. Connect a wire from the hole of -sign rail, next to J20, to I20.![STEP 2](STP02.jpeg)
3. Connect a wire from the hole of +sign rail, next to J22, to I22.![step 3](STP03.jpeg)
4. Connect a wire from Analog pin 5,A5, to A21 on bradboard.![STEP 4](STP04.jpeg)

*(Refer to your `ACTIVITY-2-TASK-3.png` diagram to ensure your wiring is perfectly aligned!)*
![Activity A Task 2 Circuit](ACTIVITY-2-TASK-3.png)
## Writing the Control Code

We need to read the dial (which gives us a number from 0 to 1023) and convert it into a pulse width for our servo (ranging from 500 microseconds for 0 degrees, up to 2500 microseconds for 180 degrees). 

To do this, we will use a handy Arduino math function called `map()`. It automatically scales a number from one range into another!

**Copy this code and click upload. As you move the dial on the potentiometer, your servo should turn accordingly.**:

```cpp
// 02: Potentiometer Servo Control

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
  // map(value, fromLow, fromHigh, toLow, toHigh)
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

