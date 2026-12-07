# DC Motor Fundamentals

## Definition 
- Converts electrical energy into mechanical rotational energy
- When voltage is applied, current flows through motor winding produces torque and this causes motor to rotate
- More the voltage, motor steady-state speed increases under same load condition

## Technical context 
- Load: Something that motor has to drive, move or work against
- Torque: Turning effect of force around an axis
- Load Torque: Turning effect of force exerted by the load against the motor rotation
- How we control motor speed?
    - A microcontroller cannot directly supply variable power to the motor which changes its speed
    - Instead we can control using PWM (Pulse width modulation)
    - PWM Duty Cycle: How much percentage the signal is staying ON during a cycle (Ton/Total time period)*100
        - 0% Duty cycle: Output remains low continuously while that duty cycle is commanded.
        - 25% Duty cycle: For a given time period, output remains high for 25% of Time
        - 50% Duty cycle: For a given time period, output remains high for 50% of Time
        - 75% Duty cycle: For a given time period, output remains high for 75% of Time
        - 100% Duty cycle: Output remains high continuously while that duty cycle is commanded.
    - PWM frequency: How fast it switches the power supply on and off
    - For our project, we are considering
        - PWM frequency = 1kHz
        - supply voltage = 12V (illustrative example, we are not physically powering a motor)
        - Average voltage applied to the motor (Assuming ideal PWM motor driver) = D x supply voltage where D is normalised duty cycle (between 0 and 1)
        - Normalised Duty Cycle : PWM duty cycle expressed as a dimensionless value between 0 and 1 instead of a percentage between 0% and 100%. Normalization simplifies mathematical modelling and software implementation.
        - maximum speed of motor with no load = 3000 RPM i.e. 100% duty cycle
            - with speed = 1500 RPM, duty cycle = 50%
            - with speed = 2250 RPM, duty cycle = 75%
            - with speed = 750 RPM, duty cycle = 25%
            - with speed = 0 RPM, duty cycle = 0%
        NOTE: The linear relationship is a simplified modelling assumption and may not accurately represent real DC motor behaviour across all operating conditions.
        - In our simplified virtual dc motor model, we will assume linear relationship between steady state no-load motor speed and PWM Duty cycle i.e. steady state motor speed (ws) = K x D, where D is normalised duty cycle and K is motor model gain
        - For our project We have deliberately specified that our virtual motor reaches 3000 RPM at 100% duty cycle without external load. Assuming direct proportionality: Motor speed = 3000 x Duty cycle
    - So if we change duty cycle directly from 25% to 75%, does motor speed increases to 2250 RPM instantenously? 
        - No, mechanical inertia and other physical effects come into picture
        - mechanical inertia resist the change in rotational speed, hence the motor require finite time to accelerate and hence the speed doesn't increases instantly
        - other contributing factors would be winding inductance which opposes changes in current, back emf, mechanical friction
        - for our model, we won't be considering each of these factors individually, instead we would consider a single parameter - time constant
    - So what happens when external load is applied?
        - It reduces the speed of the running motor, if the applied voltage remains unchanged
        - Hence, we need a closed-loop controller that compares the actual motor speed with the desired motor speed and adjusts the PWM duty cycle accordingly to compensate for load disturbances.