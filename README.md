# Dollhouse Circuits

A cardboard dollhouse with working lights and a fan, built to demonstrate electric current and resistance for an electromagnetism final project.

## Demo Video

[Watch the demo video here](https://youtu.be/5RdiFoPki1c)

## Overview

The goal of this project was to show real-life applications of **Chapter 25: Electric Current and Resistance**. The dollhouse uses those concepts to power working lights and a fan, and it mimics the basics of the electrical system in a real house.

The house has two floors, each on its own battery-powered circuit with its own on/off switch:

| Circuit | Components | Resistor | Notes |
|---|---|---|---|
| First floor lights | 2 red LEDs in series, 9V battery, switch | 270 Ω | ~2 V drop per LED |
| Second floor light | 1 blue LED, 9V battery, switch | 330 Ω | ~3 V drop |
| Second floor fan | 9V DC motor with propeller, 9V battery, switch | None | Motor voltage matches the battery |

## Physics Concepts

- Batteries transform chemical energy into electrical energy
- Using **R = V / I** to calculate the resistor values the circuits need
- Why resistors matter in a circuit
- DC motors
- Power (watts)
- Series and parallel circuits

## Circuit Calculations

LEDs need a resistor to limit current. We targeted **20 mA** through each LED and solved for the resistance using the battery voltage minus the total LED voltage drop:

```
R = (V_battery − ΣV_LED) / I
```

**First floor (two red LEDs in series, ~2 V each):**

```
R = (9 V − 4 V) / 0.020 A = 250 Ω   →  used a 270 Ω resistor
```

**Second floor (one blue LED, ~3 V):**

```
R = (9 V − 3 V) / 0.020 A = 300 Ω   →  used a 330 Ω resistor
```

**Fan (9 V DC motor):** no resistor needed, since the motor's rated voltage matches the battery.

The calculated values were rounded up to the nearest available resistor, which keeps the current at or just below the 20 mA target.

## Materials

- Cardboard boxes of various sizes
- Hot glue gun
- Scissors
- Popsicle sticks (small and medium)
- Wrapping paper
- 5 mm LEDs
- 9V batteries (2)
- AA batteries (2)
- 24 AWG red/black wire
- On/off switches
- Battery caps (2)
- 9V DC motor
- Toy fan
- 270–330 Ω resistors

## Slides

The full presentation is in this repo: [View the slides (PDF)](/Electromagenetism_Final.pdf)

## What We Learned

- Resistors are essential for limiting voltage and current. We burned out fuses in three different trials before getting the values right.
- Equations like R = V / I let us choose the right specs for each circuit.
- The dollhouse works as a DIY toy for a kid who wants an "advanced" playset, and it could also help architects show off blueprints with working lighting to demonstrate ambiance.

## Credits

Built by Anali Bailey, Jonathan Rojas, and Santos Ruiz

PHYS 2326: Electromagnetism, Fall 2024
