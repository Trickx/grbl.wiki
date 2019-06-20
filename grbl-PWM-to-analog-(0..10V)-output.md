# Initial situation
In order to prepare my CNC setup for a mill motor (AMB 1050 FME-1 DI), which comes with an analog input to control the speed of rotation, I tested a chinese PWM to analog converter board in conjunction with grbl.
Especially I was interested in its output behavior, such as linearity and voltage range and calibration options.
The initial situation is shown in the following image. It shows the mill's spindle speed over the analog input voltage. Basically this is the goal to achieve.
[[images/amb_spindle_speed.png]]
In my test setup, I configured my Arduino running grbl to
* $30=255 Max spindle speed, RPM
* $31=0   Min spindle speed, RPM
to have a direct match between spindle speed setting via g-code (e.g. "S127") and the PWM register value.
Note: You may need to enable the spindle/PWM output via "M3" command.
# Block Diagram
I decided to test a chinese PWM converter board, which is shown below.
It provides an PWM input, which was configured (yellow jumper) for 5V input.
Furthermore a DC supply between 14-30V is required.
Yes, **14V** is the minimum supply voltage at least for my device. Otherwise 10V output voltage can't be calibrated.
In my setup a supply voltage of 24V was used, since my CNC setup provide this voltage already.
To measure the output voltage a Fluke meter was attached to the converter.
[[images/converter_diagram.png]]
# Linearity
2 calibrations were evaluated. The blue curve shows the output voltage over PWN register setting with the maximum putput voltage calibrated to 10V. For the orange one, the max voltage was calibrated to 9V.
As clearly visible there are non-linear effects on both ends of the range, while the center range shows good linearity.
[[images/converter_linearity.png]]
# GRBL Arduino PWM Duty Cycle Measurement
To check the non-linearity is not caused by the duty cycle of the PWM signal, a scope was attached to mesasure the duty cycle for some RPM register values. The following image shows exemplarily the PWM signal for "S127", which should lead to a 50% duty cycle. While the duty cycle matched quiet well, the overall PWM frequency is below specification of the converter board. The frequency of the PWM signal should be in the range betwee 1-3kHz. Measurements show ~980kHz.
Linearity is fine within the range of 5..240.
[[images/scope_pwm_signal.png]]
# Conclusion
* A minimum input voltage of 14V is required to reach 10V output voltage.
* Linearity is fine within PWM range of "5..240".
* Non-linearity at the lower end fits well to the need of my mill motor input, in order to get it started for low RPM values.
* Calibration to match 9V at S255 to match the spindle's max RPM of 25000RPM needs to be investigated...
# Workbench Impression
My workbench ;-)
[[images/workbench.jpg]]