# Problem Statement

- We will develop an embedded DC motor controller which is capable of maintaining the requested rotational speed of the DC motor under varying operational conditions and external disturbances.
- In the absence of a physical DC motor, we will develop a virtual plant model of a DC motor using MATLAB/Simulink.
- The controller will be implemented in Embedded C and deployed on an STM32 microcontroller.
- The controller will be validated through:
    - MIL (Model-in-the-Loop) simulation
    - SIL (Software-in-the-Loop) testing
    - PIL (Processor-in-the-Loop) testing
    - Low-cost HIL-style (Hardware-in-the-Loop) testing

## Background and Engineering Problem Motivation

- Embedded controllers are often developed before the complete physical system is available. Testing directly on physical systems can introduce additional costs, development delays and safety risks.
- Model-based development and simulation-based verification allow engineers to develop, integrate and validate embedded controllers independently of the physical system.

## Proposed Solution

We will follow a closed-loop PI controller-based approach.

- Suppose the requested DC motor speed is 1500 RPM.
- Simulink reports that the motor is currently stationary.
- STM32 calculates the difference between the current speed and target speed and, based on the error, adjusts the PWM duty cycle.
- Simulink calculates how the motor accelerates.
- The updated speed is sent back to the controller.
- The process continues periodically to achieve and maintain the desired speed, even when external disturbances occur.

**Important Points:**

- In the STM32F407G-DISC1 board, there is no direct physical connection between the ST-LINK virtual COM port and the target microcontroller UART.
- We plan to use USB OTG FS with USB CDC for communication with MATLAB.

## Project Objectives

- Develop a mathematical model of a DC motor.
- Design and implement a closed-loop PI motor speed controller.
- Implement portable and modular embedded software.
- Integrate STM32 peripherals for control and data acquisition.
- Develop simulation-based and hardware-based test scenarios.
- Establish requirements-to-test traceability.
- Apply Git-based software development practices.

## Constraints

- We are not purchasing any additional hardware.
- Hardware: STM32F407G-DISC1 development board, existing USB cables and jumper wires.
- Software: MATLAB/Simulink R2022b and STM32CubeIDE.
- We will follow a manual Embedded C implementation with simplified motor dynamics.
- We will not address formal functional safety requirements during this prototype phase.

## Scope Limitations

The project does not aim to implement the following (these can be considered for future development):

- Industrial-grade motor controller
- Deterministic real-time HIL platform
- AUTOSAR architecture
- Formal functional safety compliance

## Expected Outcome

By the end of this project, the following outcomes are expected:

- Development of a closed-loop DC motor speed controller in Embedded C and modelling of motor dynamics using MATLAB/Simulink.
- Integration of PWM, ADC, DAC, DMA, hardware timers, interrupts and USB communication for embedded control and data acquisition.
- Implementation of MIL, SIL and PIL validation workflows to verify controller behaviour across simulation, host software and target hardware.
- Development of a low-cost HIL-style test bench using physical peripheral loopback and PC-based plant simulation.
- Implementation of automated test scenarios for speed tracking, load disturbances, sensor faults and cross-platform numerical consistency.
- Application of requirements-driven development, modular software architecture, Git feature branching and requirements-to-test traceability.