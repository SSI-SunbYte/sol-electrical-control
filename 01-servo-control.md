# 01 Building the Circuit - Servo and Turning (0 to 180 Degrees)

For the SunbYte mission to generate enough power, its solar arrays must constantly physically rotate to face the sun. We are going to simulate this mechanical movement using a **Servo Motor**. 

A servo is a special motor that doesn't just spin continuously; it receives a signal telling it exactly what angle to point at (usually between 0 and 180 degrees) and holds that position.

## Building the Circuit

1. Connect a wire from the digital Pin 2, to the **orange coloured wire** in your servo.![STEP 1](STP1.jpeg)
2. Connect a wire from +5V pin to the top of the +sign rail right next to J1 and a wire from GND to the -sign rail in the same row as J1.![STEP 2](STP2.jpeg)
3. Connect a wire from the hole on the +sign rail, next to J13 to the red coloured wire in your servo.![step 3](STP3.jpeg)
4. Connect a wire from the hole on the -sign rail, next to J13 to the brown coloured wire in your servo.![STEP 4](STP4.jpeg)

## Writing Raw PWM Code

Usually, people use a pre-built "Servo library" to move these motors. But to really understand how spacecraft hardware communicates, we are going to write the raw **Pulse Width Modulation (PWM)** signals ourselves!

Servos expect a pulse of electricity every 20 milliseconds (ms). The *length* of that pulse tells it where to go:
* A pulse of **2500 microseconds** (2.5ms) tells it to go to the far end (180 degrees).
* A pulse of **500 microseconds** (0.5ms) tells it to go to 0 degrees.

**Copy this code into your Arduino IDE and click on upload to manually generate these pulses:**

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
