# System Requirements

## Introduction

This document defines the preliminary system requirements for the Virtual Embedded Motor Controller project. The requirements will be refined throughout the development lifecycle.

![Technical Requirement Architecture](./picture/Technical_requirement_Architecture.png)

*Figure: Illustration for Technical Requirement*

## Virtual Plant Requirements

- **REQ-PLT-001:** The virtual DC motor plant shall calculate motor speed based on the supplied PWM duty cycle and external load disturbances.
- **REQ-PLT-002:** The virtual DC motor shall have a maximum no-load speed of 3000 RPM at 100% duty cycle.
- **REQ-PLT-003:** The virtual DC motor shall have a configurable time constant with an initial value of 0.5 seconds.

## Controller Requirements

- **REQ-CTL-001:** The embedded PI controller shall limit the PWM duty cycle to a range of 0 to 100%.
- **REQ-CTL-002:** The controller shall maintain a reference motor speed of 1500 RPM within a steady-state speed tolerance of ±5% under specified operating conditions.
- **REQ-CTL-003:** The embedded PI controller shall have an execution period of 20 ms.
- **REQ-CTL-004:** The controller shall compensate for specified external load disturbances.
- **REQ-CTL-005:** The controller shall set the output duty cycle to 0% when invalid speed feedback is detected.

## Software Requirements

- **REQ-SW-001:** The project shall use MATLAB/Simulink to model the virtual DC motor.
- **REQ-SW-002:** The PI controller shall be implemented in Embedded C.
- **REQ-SW-003:** The PI controller algorithm shall be independent of hardware-specific drivers to support portability and host-based testing.

## Hardware Requirements

- **REQ-HW-001:** The project shall use the STM32F407G-DISC1 development board to implement and execute the Embedded C PI controller.
- **REQ-HW-002:** The system shall generate a PWM signal with a frequency of 1 kHz.
- **REQ-HW-003:** The system shall use a DAC to generate an analog signal representing simulated motor speed.
- **REQ-HW-004:** The system shall use ADC and DMA for analog speed feedback acquisition.
- **REQ-HW-005:** The system shall use hardware timers and interrupts for periodic controller execution.
- **REQ-HW-006:** The system shall use a hardware timer to measure the generated PWM signal through physical loopback.

## Communication Requirements

- **REQ-COM-001:** The system shall use USB CDC to communicate between the embedded controller and the host environment.
- **REQ-COM-002:** The embedded target shall transmit the PWM duty cycle information to the host environment.
- **REQ-COM-003:** The host environment shall transmit the reference speed and simulated speed feedback to the embedded target.

## Verification Requirements

- **REQ-TST-001:** The difference between SIL and PIL duty cycle outputs shall not exceed 0.1 percentage points for equivalent test inputs and initial conditions.
- **REQ-TST-002:** The controller shall be verified through MIL, SIL and PIL testing.
- **REQ-TST-003:** The system shall support low-cost HIL-style testing using PC-based plant simulation and physical peripheral loopback.
- **REQ-TST-004:** The verification process shall include test scenarios for speed tracking, load disturbances and invalid sensor feedback.

## Development Requirements

- **REQ-DEV-001:** The project shall use Git for version control and GitHub milestones and issues to organize development activities.
- **REQ-DEV-002:** The project shall follow a simplified V-model-based development approach.
- **REQ-DEV-003:** The project shall maintain requirements-to-test traceability and document verification results.