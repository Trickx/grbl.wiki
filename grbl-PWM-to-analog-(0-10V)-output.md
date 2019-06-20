# Introduction
In order to prepare my CNC setup for an AMB mill motor (FME 1050 DI), which comes with a analog input for speed of rotation, I tested a chinese PWM to analog converter.
Especially I was interested in its out behavior, such as linearity and voltage range and calibration.

So I configured my Arduino runnign grbl to
* $31=255
* $30=0
to have a direct match between spindle speed setting via g-code and the PWM register value.

# Block Diagram
[[images/converter_diagram.png]]
# Linearity
[[images/converter_linearity.png]]
# GRBL Arduino PWM Duty Cycle Measurement
[[images/scope_pwm_signal.png]]
# Workbench Impression
[[images/workbench.jpg]]

