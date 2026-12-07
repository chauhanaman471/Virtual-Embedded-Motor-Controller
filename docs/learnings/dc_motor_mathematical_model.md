# DC Motor Mathematical Model

## Mathematical Model and Plant
- Mathematical model represents the behaviour of our system/plant in the form of mathematical equations.
- In our case, the system which we want to control i.e. plant is a DC motor.
- Our mathematical model should represent the following:
    - Motor speed should change when PWM duty cycle is changed.
    - Motor speed should change gradually rather than instantaneously.
    - Motor speed should decrease when a resisting external load is applied at constant duty cycle.

## Static vs Dynamic Model
- Static model
    - From [DC motor fundamentals](dc_motor_fundamentals.md), we learnt that steady-state motor speed is represented by:

    $$
    w_{ss} = KD
    $$

    - Where K is the motor model gain and D is the normalized duty cycle.
    - Static model tells us the final motor speed but not how much time the motor takes to reach that speed.

- Dynamic model
    - Due to mechanical inertia and other physical effects like back EMF, mechanical friction and winding inductance, the motor speed does not change instantaneously but rather gradually when we change the PWM duty cycle.
    - Dynamic model represents how the motor speed changes over time.
    - Hence, we need a dynamic model for our project.

## First-Order Motor Model
- How motor speed changes over time is represented by dw/dt i.e. rate of change of motor speed with respect to time.
- For our simplified model, we assume that the motor accelerates faster when it is far from its final steady-state speed and accelerates more slowly as it approaches its final steady-state speed.
- This behaviour can be represented by a first-order differential equation for a DC motor without external load.

$$
\tau \frac{dw}{dt} + w = KD
$$

where:
* $w$: Current motor speed (RPM)
* $\frac{dw}{dt}$: Rate of change of motor speed with respect to time (RPM/s)
* $\tau$: Time constant (seconds)
* $K$: Motor model gain
* $D$: Normalized duty cycle 

- It is called a first-order model because the highest derivative in the equation is the first derivative.

## Motor Gain and Time Constant

### Motor Gain (K)
- Determines the steady-state motor speed for a given PWM duty cycle under no-load conditions.
- For our project, we have selected K = 3000 RPM per unit duty cycle.
- Increasing the motor gain increases the steady-state motor speed for the same duty cycle.

### Time Constant
- Determines how quickly the motor responds to a change in input.
- For our project, we have selected a time constant of 0.5 seconds.
    - Higher time constant - slower response.
    - Lower time constant - faster response.
- Changing the time constant does not change the final steady-state motor speed for the same input and load conditions.

### Time Constant and Motor Speed Response
- For a first-order system starting from rest, with constant duty cycle and no external load, the motor speed at any given time can be calculated using:

$$
w(t) = KD(1-e^{-t/\tau})
$$

- The percentage of total speed change completed after a step change in input can be calculated using:

$$
P = (1-e^{-t/\tau}) \times 100
$$

- After one time constant, the motor completes approximately 63.2% of its total speed change.
- After five time constants, the motor completes approximately 99.3% of its total speed change.

For our project, with a time constant of 0.5 seconds:

| Time Constants | Time (seconds) | Speed Change Completed |
|---|---|---|
| 1 | 0.5 | 63.2% |
| 2 | 1.0 | 86.5% |
| 3 | 1.5 | 95.0% |
| 4 | 2.0 | 98.2% |
| 5 | 2.5 | 99.3% |

- These theoretical values can be used as expected results when verifying our Simulink motor model.

## External Load Disturbance
- Up until now, we have considered a motor without external mechanical load.
- When a resisting external load is applied, the motor speed decreases if the PWM duty cycle remains constant.
- To represent this behaviour, we introduce a disturbance variable d.
- Instead of modelling the actual mechanical load torque in Nm, we model its effect on the motor speed as an equivalent speed disturbance in RPM.

## Final Mathematical Model

The revised mathematical model including external load disturbance is:

$$
\tau \frac{dw}{dt} + w = KD - d
$$

where:
* $w$: Current motor speed (RPM)
* $\frac{dw}{dt}$: Rate of change of motor speed with respect to time (RPM/s)
* $\tau$: Time constant (seconds)
* $K$: Motor model gain
* $D$: Normalized duty cycle
* $d$: Equivalent load disturbance (RPM)

### Steady-State Motor Speed
- When the motor reaches steady state, its speed remains constant.
- Hence, the rate of change of motor speed becomes zero.

$$
\frac{dw}{dt} = 0
$$

- Therefore, the steady-state motor speed with external load can be calculated using:

$$
w_{ss} = KD - d
$$

- For example, at 50% duty cycle with an equivalent load disturbance of 600 RPM:

$$
w_{ss} = 3000 \times 0.5 - 600
$$

$$
w_{ss} = 900 \text{ RPM}
$$

## Model Parameters

| Parameter | Value |
|---|---|
| Motor model gain (K) | 3000 RPM/unit duty cycle |
| Time constant | 0.5 seconds |
| Normalized duty cycle (D) | 0 to 1 |
| Proposed load disturbance (d) | 600 RPM |
| Initial motor speed | 0 RPM |

## Modelling Assumptions and Limitations
- Simplified first-order DC motor dynamics.
- Linear relationship between steady-state no-load motor speed and PWM duty cycle.
- PWM is represented using normalized duty cycle rather than individual switching pulses.
- External mechanical load is represented as an equivalent speed disturbance in RPM.
- Individual electrical and mechanical motor characteristics are not modelled.
- Motor stalling and reverse rotation are outside the scope of our project.
- Model parameters are deliberately selected for simulation and are not derived from an actual motor or its datasheet.