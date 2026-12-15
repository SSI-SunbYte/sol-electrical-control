# 1 Controlling a Servo

For the SunbYte mission we need to use servo motors to make sure our telescope pionts at the sun.

A servo is a special motor that doesn't just spin continuously; it receives a signal telling it exactly what angle to point at (usually between 0 and 180 degrees) and holds that position.

## Building the Circuit
1. First use the jumper cables to connect the Arduino's 5V and GND to the 5V and GND rails on the breadboard.
![alt text](image.png)

2. Next we add the servo. Make sure the brown wire of the servo gets connected to ground, the red wire to 5Vs and the yellow control wire to the pin 2 on the Arduino.
![alt text](image-1.png)
3. Just like a thermistor a potentiometer is a potential divider. This means that 2 of its legs get connected to 5V and GND respectivly while the 3rd leg gets connected to pin A5 on the Arduino.
![alt text](image-2.png)

## Writing Raw PWM Code

Usually, people use a pre-built "Servo library" to move these motors. But to really understand how spacecraft hardware communicates, we are going to write the raw **Pulse Width Modulation (PWM)** signals ourselves!

Servos expect a pulse of electricity every 20 milliseconds (ms). The *length* of that pulse tells it where to go:
* A pulse of **2500 microseconds** (2.5ms) tells it to go to the far end (180 degrees).
* A pulse of **500 microseconds** (0.5ms) tells it to go to 0 degrees.

** Copy the following code into your Arduino IDE then once again press the arrow to upload it to you Arduino. **

```cpp
// 01: Raw PWM Servo Control

// Define the pin connected to the servo's signal wire
int servoPin = 2; 

void setup() {
  // Set the servo pin to send power OUT
  pinMode(servoPin, OUTPUT);
}

void loop() {
  
  // --- MOVE TO 90 DEGREES ---
  // We repeat this pulse 50 times to give the motor time to physically move there
  for(int i = 0; i < 50; i++) { 
    digitalWrite(servoPin, HIGH); // Start the pulse
    
    // A 2500 microsecond pulse means "Go to 180 degrees"
    delayMicroseconds(2500); 
    
    digitalWrite(servoPin, LOW); // End the pulse
    
    // Wait for the rest of the 20 millisecond cycle
    delay(20); 
  }

  // --- MOVE TO 0 DEGREES ---
  for(int i = 0; i < 50; i++) {
    digitalWrite(servoPin, HIGH);
    
    // A 1000 microsecond pulse means "Go to 0 degrees"
    delayMicroseconds(500);
    
    digitalWrite(servoPin, LOW);
    delay(20); // Wait 20 milliseconds
  }
}
```