# STM32 DC Motor Control with Encoder Feedback

## Author: E.Borzouei

A complete embedded motor control project for a **DC gear motor with quadrature encoder**, implemented on **STM32F103C8T6** using **STM32CubeMX**, **HAL**, and **Keil uVision**.

This project is designed as a practical control platform for learning and developing:

- PWM-based motor driving
- Direction control
- Encoder feedback processing
- Closed-loop speed control
- Closed-loop position control
- Cascade control architecture

The final structure uses a **cascade controller**, where:

- the **inner loop** controls motor speed
- the **outer loop** controls motor position by generating a speed reference

---

## Features

- STM32F103C8T6-based motor control platform
- DC gear motor driven through **L298N**
- Quadrature encoder feedback for speed and position estimation
- **Bidirectional speed control**
- **Cascade position control**
- Independent timer-based control loops
- Low-speed behavior improvements through PWM tuning
- Structured firmware generated with STM32CubeMX and developed in Keil

---

## Hardware

- **Microcontroller:** STM32F103C8T6
- **Motor Driver:** L298N H-Bridge
- **Motor:** 65 RPM DC gear motor
- **Feedback Sensor:** Incremental quadrature encoder
- **Development Tools:**
  - STM32CubeMX
  - Keil uVision
  - STM32 HAL drivers

---

## Control Architecture

The control system is implemented in **two cascaded loops**:

### 1. Speed Loop (Inner Loop)
The speed controller compares:

- `target_rpm`
- `measured_rpm`

and generates a control command for the motor driver.

Controller type:

- **PI controller**

Output behavior:

- positive output -> forward rotation
- negative output -> reverse rotation
- zero output -> motor stop

---

### 2. Position Loop (Outer Loop)
The position controller compares:

- `target_position_deg`
- `current_position_deg`

and generates a **speed reference** for the inner loop.

Controller type:

- **P controller**

This makes the design simple, stable, and suitable for embedded implementation.

---

## Loop Timing

The project uses separate timers for each control loop:

- **Speed loop:** `20 ms`
- **Position loop:** `100 ms`

This is a standard and effective cascade-control structure because the speed loop runs faster than the position loop.

---

## Project Development Flow

The project was developed step by step:

1. PWM generation for motor actuation
2. Encoder reading for speed measurement
3. One-direction speed control
4. Bidirectional speed control
5. Position estimation from encoder counts
6. Cascade position control

This progression makes the repository useful not only as a final project, but also as a learning reference for motor control implementation on STM32.

---

## Speed Control

The speed loop is implemented using a **PI controller**.

### Speed Controller Logic

- If `target_rpm > 0` -> motor rotates forward
- If `target_rpm < 0` -> motor rotates reverse
- If `target_rpm == 0` -> motor stops and the integral term resets

### Notes

- The integral term is limited to reduce windup
- PWM duty is clamped to valid hardware limits
- Low-speed behavior is improved by carefully selecting minimum PWM duty

### Practical Tuning Result

A key improvement in low-speed response was achieved by reducing:

- `PWM_MIN_DUTY` from `250` to `50`

This significantly improved control quality at low RPM values and reduced unwanted oscillation and overshoot.

---

## Position Control

The position loop is implemented as a **P controller** that generates a speed command:
~~~text
position error -> target_rpm -> speed PI -> PWM + direction
~~~


### Position Controller Behavior

- Large position error -> higher speed command
- Small position error -> lower speed command
- Inside tolerance band -> command zero speed and stop motor

### Additional Logic

- Position tolerance is used to avoid chattering near the target
- The speed integrator is reset when the target position is reached
- Speed command is limited to a maximum safe RPM

---

## Encoder Feedback

The encoder is used for both:

- **speed estimation**
- **absolute relative position tracking**

### Speed Estimation
Motor speed is calculated from encoder count variation over the speed-loop sample period.

### Position Estimation
Motor position is calculated by accumulating encoder counts and converting them to degrees.

General form:

text
position_deg = (total_counts / counts_per_revolution) * 360

---

## Low-Speed Behavior

One of the important practical observations in this project is that low-speed control is inherently more difficult than medium-speed control.

This happens because of:

- static friction
- dead-zone behavior
- minimum PWM required for motion
- encoder quantization at low speed
- measurement ripple in short sampling windows

After tuning, the system behavior at low RPM improved substantially by reducing the minimum PWM clamp.

---

## Software Structure

The firmware is organized around timer interrupts and periodic control updates.

Typical responsibilities include:

- reading encoder counts
- handling encoder overflow/underflow
- estimating RPM
- updating motor position
- running the position controller
- running the speed PI controller
- applying PWM and direction outputs

The implementation is suitable for extension with:

- UART command interface
- telemetry logging
- live parameter tuning
- PC-based visualization

---

## Main Control Strategy

The final implemented strategy is:

### Speed Loop
- PI controller
- bidirectional
- timer-based execution
- anti-windup limit on integral term

### Position Loop
- P-only outer loop
- generates `target_rpm`
- uses tolerance band for settling
- designed to work on top of the tuned speed controller

This is a robust and common industrial-style control structure for embedded motor systems.

---

## Typical Parameters

The project was tuned experimentally.

### Speed Loop
- `Kp = 10`
- `Ki = 5`

### Timing
- Speed loop period: `0.02 s`
- Position loop period: `0.1 s`

### Low-Speed Improvement
- `PWM_MIN_DUTY = 50`

These values worked well for the tested motor and driver, but they may require retuning for different hardware, load conditions, or supply voltages.

---

## Why Cascade Control?

Using a cascade controller provides several advantages:

- cleaner separation between speed and position dynamics
- easier tuning process
- better response compared to direct position-to-PWM control
- improved modularity for future extension

Instead of directly driving the motor from position error, the outer loop generates a speed target and the inner loop handles the real actuator dynamics.

This leads to a more structured and scalable design.

---

## Tuning Strategy

The recommended tuning sequence for this project is:

1. Tune the **speed loop** first
2. Start with `Ki = 0`
3. Increase `Kp` until the response becomes sufficiently fast
4. Add `Ki` gradually to reduce steady-state error
5. After speed loop stabilization, enable the **position loop**
6. Tune `Kp_position` for acceptable motion and settling

This method was chosen because it is more practical than full analytical modeling for a small DC motor system with:

- friction
- dead zone
- driver voltage drop
- mechanical nonlinearities

---

## Practical Notes

- The **L298N** introduces noticeable voltage drop, especially at lower voltages
- Low-speed performance strongly depends on friction and driver losses
- Encoder resolution and sampling time affect RPM smoothness
- A filtered RPM estimate can improve low-speed behavior if needed
- For small position errors, the system naturally commands small RPM values, so low-speed speed-loop quality is very important

---

## Possible Improvements

Future enhancements for this project may include:

- filtered RPM estimation
- separate `PWM_START_MIN` and `PWM_RUN_MIN`
- UART-based runtime setpoint control
- serial telemetry and plotting
- derivative or feedforward enhancements if needed
- migration from L298N to a more efficient MOSFET-based driver
- homing logic and limit switch support
- better low-speed estimation methods

---

## Repository Contents

Typical project files include:

- `Core/Inc/`
- `Core/Src/`
- `Drivers/`
- `MDK-ARM/`
- `.ioc` project file
- Keil project files

The codebase is structured as a standard STM32CubeMX-generated HAL project.

---

## Build Environment

- **IDE:** Keil uVision
- **Configuration Tool:** STM32CubeMX
- **Firmware Library:** STM32 HAL
- **Target MCU:** STM32F103C8T6

---

## How to Use

1. Open the Keil project
2. Build the firmware
3. Flash the STM32 board
4. Power the motor driver and motor properly
5. Set a target speed or target position in code
6. Observe the closed-loop response

Suggested initial position tests:

- `90 deg`
- `180 deg`
- `0 deg`
- `-90 deg`
- `360 deg`

Suggested speed tests:

- `+5 RPM`
- `+10 RPM`
- `+15 RPM`
- `+20 RPM`
- `-5 RPM`
- `-10 RPM`
- `-15 RPM`
- `-20 RPM`

---

## Safety Notes

- Use a proper external motor power supply
- Make sure STM32 and L298N share a common ground
- Do not power the motor directly from the STM32 board
- Check driver and motor current ratings before long tests
- Be careful with mechanical load and sudden direction changes

---

## Educational Value

This project is a good hands-on reference for students and embedded developers who want to learn:

- control implementation on microcontrollers
- timer-based real-time firmware design
- encoder processing
- DC motor speed regulation
- practical PID/PI tuning
- cascade control in embedded systems

---

## Limitations

- Performance at very low speed is limited by motor friction, encoder resolution, and L298N losses
- Parameters are tuned for one hardware setup and may need adjustment for other systems
- The position loop currently uses a simple P controller, not a full PID design
- No advanced observer or motion profile is included yet

---

## Future Work

- add motion profiling
- add serial command interface
- add live parameter tuning
- improve low-speed estimation
- add data logging
- replace L298N with a more efficient motor driver
- add homing and end-stop support


Developed as an STM32-based embedded motor control project for DC motor speed and position control using encoder feedback.

If you want, you can replace this section with your name, university/lab, and GitHub profile.

---

## Summary

This repository demonstrates a complete embedded implementation of:

- DC motor driving with PWM and direction control
- quadrature encoder feedback
- closed-loop speed control with PI
- closed-loop position control with cascade architecture
- practical low-speed tuning on STM32

It is both a working control project and a useful educational reference for embedded motor-control development.
