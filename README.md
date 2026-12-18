# Simple-Arduino-Traffic-Light-System

Arduino Traffic Light System using Green, Yellow, and Red LEDs. Demonstrates for loops and if-else conditional statements using Arduino Uno.

## Project Description
This project demonstrates a simple traffic light system using three LEDs connected to an Arduino Uno.

The LEDs glow in a specific sequence to simulate a real-world traffic signal. The project uses `for` loop, `if`, `else if`, and `else` control statements.

## Components Required
- Arduino Uno
- 1 Green LED
- 1 Yellow LED
- 1 Red LED
- 3 × 220Ω Resistors
- Breadboard
- Jumper Wires

## Pin Configuration

| LED Colour | Arduino Digital Pin |
|------------|---------------------|
| Green LED  | Pin 5               |
| Yellow LED | Pin 6               |
| Red LED    | Pin 7               |

## Working Principle

**First Signal – Green:**
- Green LED connected to pin 5 turns ON.
- Yellow and Red LEDs remain OFF.
- The Green LED glows for 5 seconds.

**Second Signal – Yellow:**
- Yellow LED connected to pin 6 turns ON.
- Green and Red LEDs remain OFF.
- The Yellow LED glows for 2 seconds.

**Third Signal – Red:**
- Red LED connected to pin 7 turns ON.
- Green and Yellow LEDs remain OFF.
- The Red LED glows for 5 seconds.

The process repeats continuously to simulate a traffic signal.

## Arduino Code

```cpp
void setup() {
  pinMode(5, OUTPUT); // Green
  pinMode(6, OUTPUT); // Yellow
  pinMode(7, OUTPUT); // Red
}

void loop() {
  int signal = 1;

  for (signal; signal <= 3; signal++) {
    if (signal == 1) {
      digitalWrite(5, HIGH);
      digitalWrite(6, LOW);
      digitalWrite(7, LOW);
      delay(5000);
    }

    else if (signal == 2) {
      digitalWrite(5, LOW);
      digitalWrite(6, HIGH);
      digitalWrite(7, LOW);
      delay(2000);
    }

    else {
      digitalWrite(5, LOW);
      digitalWrite(6, LOW);
      digitalWrite(7, HIGH);
      delay(5000);
    }
  }
}
```

## Timing

- Green LED ON Duration: 5000 milliseconds (5 seconds)
- Yellow LED ON Duration: 2000 milliseconds (2 seconds)
- Red LED ON Duration: 5000 milliseconds (5 seconds)

## Learning Outcomes

- Understanding Arduino digital output pins.
- Learning LED interfacing.
- Understanding HIGH and LOW signals.
- Learning conditional control statements (`if`, `else if`, and `else`).
- Understanding `for` loops.
- Learning basic Arduino functions such as `pinMode()`, `digitalWrite()`, and `delay()`.

## Objective

To understand the use of looping and conditional statements in Arduino programming by creating a simple traffic light simulation.
