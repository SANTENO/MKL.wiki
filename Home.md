Welcome to the MKL wiki!

# Motorklappe – Control for a furniture door/lid to let household robots in and out of a hidden cabinet.

Its components are:
- an Arduino Nano compatible board
- a NEMA17 stepper motor
- a 40 cm linear slide control (you may use a gear instead)
- hx711 loadcell control – modified for 80Hz
- 2 Hall sensors – one for each Robot to detect parking
- 1 Hall sensor for homing switch of stepper motor.
- 1 SSD1306 OLED Display
- a 2 way push button for direction as output either up or down (taster)
- a single push button
- 2 relais – to switch on/off the motor power supply and a solenoid
- 20V 1.5A power supply
- 5V power supply

## Drive:
Motor is a NEMA17 stepper motor driven by a TI DRV8825 stepper motor driver. Its low end is controlled by a homing switch with a Hall sensor. The open end is programmed with maximum steps.
Arduino:
Basis is an Arduino NANO on a prototype board.

## Libraries:
2 libraries created for:
- stepper motor (there might be better options) to measure the steps count. 
- Robotracker  - any robot is observed by a hall sensor (hallsensor pin) and gets triggered by its park state comparison. This triggers the start, stop and calculation of the time it spent cleaning. Time is kept for actual time, last driven time and highest driven time below 10hours.

## Automatic vs. Manual mode
The door opens and closes automatically if no user interaction is done. This is the case when:
- one of the robots leaves its place for its own program trigger (by inner app/timer). OR
- the vacuum bot is triggered by red button „hold FIRE“ mode.
In case the start was done manually (button up pressed for 1/3 s), or the flow has been interrupted manually (6), the door won‘t close automatically itself. The display will show a small m behind the mode- like M4m. This should be handy when some manual work for cleaning or installation work has to be done behind the door/lid. The manual mode is left only after the door is closed manually again (button down pressed for 1/3s in mode 4, or hold down in mode 6). 

## control modes - the statemachine
The full control is managed via a statemachine. Details are in this page here.

## Stop mode – manual control (M6)
In manual mode (M6) the lid drives up /down as long as up/down button is pressed.

## Countdown
A countdown starts in automatic mode whenever both robots returned back in. After the countdown is over (indicated by a horizontal bargraph), the door closes itself. Each time a robot leaves or returns, the countdown starts again. So you should have enough time to get your fingers (and cats) out of the way.

## Display:
The display informs about the state of both robots simultanously  rectangle for wipe/clean robot and circle for vacuuum bot. 
Both element are empty if robot has left its position and get solid if the robot is in its place.
The display control is also to show the actual, last and hghest spent time of each robot.

## Power saving:
the power supply for the motor is only switched on when needed. A relais controls it and powers up before entering mode 3,5 or 6. It is then switched off in mode 2 or 4, honestly it will spent 99.999% of the time in this mode, so we save lots of energy. The arduino itself is always on -no power saving mode so far (maybe later).

## Solenoid: 
A 12 V solenoid is the „finger“ to switch on the vacuum robot. When the Fire Button has been used it pushes for one second after the door is opened. In mode4 you may also repeat this by the red button press. Its just for the lazy ones tat don‘t want to bend the knee for a robot!



