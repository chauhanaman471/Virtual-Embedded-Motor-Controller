# Development Roadmap

## Development Approach

The project will follow a simplified V-model-based development approach along with incremental development. The system will be developed and verified through multiple milestones, starting with requirements definition and progressing towards embedded software implementation, hardware integration and system validation.

Each milestone will be associated with GitHub issues, feature branches, implementation activities and verification results.

## Development Milestones

### M00 – Project Initialization

- Define the problem statement and project scope.
- Define preliminary system architecture and requirements.
- Establish Git-based development workflow.

**Deliverable:** Initial project documentation.

### M01 – Virtual Motor Plant

- Understand simplified DC motor dynamics.
- Develop a mathematical model of the DC motor in MATLAB/Simulink.
- Verify the open-loop motor response.

**Deliverable:** Verified virtual DC motor plant model.

### M02 – Controller Design and MIL

- Understand closed-loop PI control.
- Design and tune the PI controller in Simulink.
- Verify speed tracking and load disturbance rejection through MIL simulation.

**Deliverable:** Closed-loop Simulink model and MIL test results.

### M03 – Embedded C and SIL

- Implement a portable PI controller in Embedded C.
- Develop a host-based testing environment.
- Compare the C controller behaviour against the Simulink reference model.

**Deliverable:** Portable C controller and SIL test results.

### M04 – STM32 Platform Integration

- Configure the STM32 development environment.
- Integrate PWM, hardware timers and interrupts.
- Implement periodic controller execution.

**Deliverable:** Initial STM32 firmware.

### M05 – Communication and PIL

- Establish USB CDC communication between MATLAB and STM32.
- Execute the PI controller on the STM32 microcontroller.
- Compare target controller results against host-based results.

**Deliverable:** Host-target communication and PIL test results.

### M06 – HIL-Style Integration

- Integrate ADC, DAC and DMA.
- Implement physical peripheral loopback.
- Establish closed-loop interaction between the virtual plant and embedded controller.
- Perform load disturbance and sensor fault testing.

**Deliverable:** Low-cost HIL-style test bench and verification results.

### M07 – System Validation and Release

- Perform final system verification.
- Consolidate test results.
- Update requirements-to-test traceability.
- Prepare project documentation and demonstration.

**Deliverable:** Final project release and validation report.

## Development Workflow

For each milestone, the following development workflow will be followed:

1. Define and refine requirements.
2. Create GitHub issues.
3. Create a feature branch.
4. Implement the functionality.
5. Verify the implementation.
6. Document test results.
7. Review and merge through a pull request.
8. Close the corresponding issues and milestone.

The roadmap will be updated throughout the development lifecycle based on technical feasibility and learning outcomes.