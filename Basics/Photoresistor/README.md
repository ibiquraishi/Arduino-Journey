## Overview

- Date Completed: 12/18/26
- Built a circuit where a photoresistor detects surrounding light and automatically turns an LED on when it gets dark and off when it gets brighter.

## Components

- Arduino Uno
- Photoresistor (LDR)
- LED
- Resistors
- Breadboard and jumper wires

## How It Works

The Arduino reads the light level through the photoresistor. When the reading drops below 750, the LED turns ON. When the reading reaches 750 or higher, the LED turns OFF. This allows the LED to respond automatically to changes in surrounding light.

## Skills

- Analog inputs and outputs
- `analogRead()` and `digitalWrite()`
- Photoresistors (LDR)
- Threshold values
- Conditional statements

## Challenges

Setting the correct threshold was important because it determines how much light is needed to turn the LED on or off. I used the Serial Monitor to observe the photoresistor readings and adjust the threshold accordingly.
