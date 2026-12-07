# DC Motor Transfer Function

## Transfer Function
- Mathematical representation of a linear time-invariant dynamic system that explains the relationship between input and output in the Laplace domain, assuming zero initial conditions.
- In our case, the DC motor is the dynamic system having:
    - Input: Normalized PWM duty cycle D(s)
    - Output: Motor speed W(s)
- Transfer function is represented as:

$$
G(s) = \frac{W(s)}{D(s)}
$$

- Previously, we established the mathematical equation of our DC motor without external load:

$$
\tau \frac{dw}{dt} + w = KD
$$

- Applying Laplace transformation to the above equation, assuming zero initial motor speed:

$$
\tau sW(s) + W(s) = KD(s)
$$

- Taking W(s) as a common factor:

$$
W(s)(\tau s+1) = KD(s)
$$

- After rearranging, we get:

$$
G(s) = \frac{W(s)}{D(s)} = \frac{K}{\tau s+1}
$$

- For our project:
    - K = 3000 RPM per unit duty cycle
    - Time constant = 0.5 seconds

$$
G(s) = \frac{3000}{0.5s+1}
$$

- For Simulink, the Transfer Fcn block parameters are:
    - Numerator coefficients: [3000]
    - Denominator coefficients: [0.5 1], representing 0.5s + 1

## Transfer Function with External Load Disturbance

- Our mathematical motor model with external load is:

$$
\tau \frac{dw}{dt} + w = KD-d
$$

- To incorporate external load (d), we will use:
    - Gain block (K): Multiplies the normalized PWM duty cycle by the motor model gain.
    - Sum block: Subtracts the equivalent load disturbance from the gain block output.
    - Transfer Fcn block: Represents the first-order motor dynamics.

- The resulting signal (KD-d) is passed through the transfer function representing the motor dynamics:

$$
H(s) = \frac{1}{0.5s+1}
$$

- For Simulink, the Transfer Fcn block parameters are:
    - Numerator coefficients: [1]
    - Denominator coefficients: [0.5 1]

- The motor gain is implemented separately using the Gain block.
- The resulting output represents the simulated motor speed in RPM.
