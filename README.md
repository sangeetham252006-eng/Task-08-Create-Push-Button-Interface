# Task 08 - Push Button Interface

## Objective
To understand how to interface a push button with Arduino and control an LED using digital input.

---

## Components Used

- Arduino UNO
- Push Button
- LED
- 220Ω Resistor
- Jumper Wires

---


## Tools Used

- Arduino IDE
- Wokwi Simulator

---

## Arduino Code

```cpp
int buttonPin = 2;
int ledPin = 13;

void setup() {
  pinMode(buttonPin, INPUT_PULLUP);
  pinMode(ledPin, OUTPUT);
}

void loop() {

  if (digitalRead(buttonPin) == LOW) {
    digitalWrite(ledPin, HIGH);
  } 
  else {
    digitalWrite(ledPin, LOW);
  }

}
```

---

## Output / Result

- LED glows when the push button is pressed
- LED turns OFF when the push button is released
- Successful push button interfacing achieved using Arduino UNO in Wokwi simulation

---

## Learning Outcome

- Learned push button interfacing
- Understood digital input handling
- Controlled LED using button input
- Practiced Arduino programming basics

---

