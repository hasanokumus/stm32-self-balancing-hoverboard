# STM32 Self-Balancing Hoverboard

A university control systems project: a two-wheeled robot designed to balance itself using an STM32 microcontroller, an MPU6050 sensor, and a PID controller.

## Project Overview

The robot measures its tilt angle with the MPU6050 and adjusts the motors using PWM signals to keep itself upright. We built the system as a team and tested P, PI, and PID controllers to compare their performance.

## Hardware

- STM32 Nucleo F767ZI
- MPU6050 accelerometer and gyroscope
- X-NUCLEO-IHM04A1 motor driver
- Two 6V TT DC gear motors
- 12V 3S 1200mAh Li-Po battery
- Custom chassis designed in Fusion 360 and 3D printed

## Control and System Identification

We applied step inputs to the motors and recorded the robot's tilt angle. Using this input-output data with the MATLAB System Identification Toolbox, we identified a second-order transfer function with a reported model fit of 81.6%.

```text
G(s) = 285.3 / (s² + 0.01178s + 5.765)
```

We used MATLAB Control System Designer to find initial PID values, then adjusted the controller on the physical robot. We also compared the P, PI, and PID responses using experimental data and Python simulations. The PID controller gave the most stable result in our tests.

## Challenges

During development, we worked through motor current issues, motor driver connections, and converting the MPU6050 readings into a usable tilt angle for the control loop.

## Tools

- Mbed Studio
- MATLAB System Identification Toolbox
- MATLAB Control System Designer
- Python
- Autodesk Fusion 360

## Project Note

This was a team project completed for a university Control Systems course. The prototype is a small-scale educational robot, not a passenger-carrying vehicle.
