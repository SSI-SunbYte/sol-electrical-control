# 3: Using Serial Monitor & Finishing Up

It is great to see the motor moving, but as engineers, we often need to see the actual maths happening behind the scenes to make sure our system is working perfectly. 

We are going to use the **Serial Monitor** to watch our Arduino translate the raw dial readings into the exact microsecond pulses being sent to the servo in real-time.

## Updating the Code for Telemetry

We need to add a few lines to our existing code to open up a communication line with the laptop and print our variables.

**Copying in this new version of the code**:

```cpp
// 03: Serial Monitor & Finishing Up

int servoPin = 2;
int potPin = A5; 

void setup() {
  pinMode(servoPin, OUTPUT);
  
  // Start the serial connection at 9600 baud
  Serial.begin(9600); 
}

void loop() {
  // Read the dial and calculate the pulse
  int potValue = analogRead(potPin);
  int pulseWidth = map(potValue, 0, 1023, 500, 2500);

  // Send the pulse to the servo
  digitalWrite(servoPin, HIGH);
  delayMicroseconds(pulseWidth); 
  digitalWrite(servoPin, LOW);
  delay(20); 

  // --- PRINT DATA TO THE COMPUTER ---
  Serial.print("Dial Reading: ");
  // Print the raw 0-1023 value
  Serial.print(potValue); 
  
  Serial.print("  |  Pulse Width (us): ");
  // Print the calculated 500-2500 value
  Serial.println(pulseWidth); 
}

``` 
Once again press the arrow to **upload** it to you Arduino. Clicking on this symbol in the top right should open open the **Serial Monitor:**

![alt text](image-3.png)

You should now see a live feed of timings from the potentiometer. Can you make it output the servos angle instead?
