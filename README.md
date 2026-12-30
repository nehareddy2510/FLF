# Fastest Line Follower (FLF)

A high-speed autonomous line-following robot developed
for competitive robotics using STM32-based closed-loop
PID control and real-time sensor feedback.

## Features

- High-speed autonomous line following
- PID-based trajectory tracking
- UART-based line position acquisition
- PWM-based motor speed control
- Wireless PID gain tuning using ESP32 Bluetooth
- Experimental optimization of stability and cornering

## Hardware

| Component | Function |
|-----------|----------|
| STM32 | Main controller |
| ESP32 | Wireless PID tuning |
| LSA08 | Line position sensing |
| Motor Driver | Motor actuation |

## Working Principle

The LSA08 sensor array communicates line position
to the STM32 over UART. The controller computes
the tracking error and applies PID corrections
to adjust motor speeds through PWM.

ESP32-based Bluetooth communication enables
real-time PID gain adjustment without reflashing
the firmware.

## Achievements

- 🥈 2nd Place — IIIT Nagpur
- 🥉 3rd Place — IIIT Delhi
- 🥉 3rd Place — BITS Goa

## Technologies

STM32 | ESP32 | PID Control | UART | PWM |
Bluetooth | Embedded Systems | Autonomous Robotics
