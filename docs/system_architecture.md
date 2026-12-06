# System Architecture

## Architecture Overview
![Proposed Architecture](./picture/Architecture.png)

*Figure: Proposed High-Level System Architecture*

As shown in the diagram, the main component of the architecture involves
- Host Environment: It models a virtual DC motor plant running on MATLAB/Simulink 
- Communication Interface: We are using USB CDC for communicating duty cycle and speed feedback
- Embedded Target: We will develop an Embedded C based PI controller running over STM32 development board along with hardware peripherals used for control and data acquisition