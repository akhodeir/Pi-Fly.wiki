Initial OBAL use PWM/PPM as default receiver protocol. 

PWM is an analog protocol that uses multiple pins. This waste the RPI pins and add a lot of processing power for each pin to measure the PWM.
PPM is analog signal and electrical noise can affect its measurements.
 
OBAL_V2 uses IBUS and SBUS which are digital protocol based on UART interface.

There is two paths for the RCInput signal. one path (SBUS) that is connected to simple inverter ( transistor ). The other path (IBUS) is connected to simple voltage divider to convert the 5v of the RC receiver to 3.3v to be used with the RPI4.

![RCInput](https://github.com/akhodeir/OBAL_V2/blob/main/photo/RC_Input.png)

please use a header jumper to connect the middle pin with IBUS or SBUS.

<img src="https://github.com/akhodeir/OBAL_V2/blob/main/photo/header_jumper.jpg" width="250" >

I tested SBUS and it is very responsive and works very well. please use it.
IBUS seems sluggish and needs more investigation. 


![power supply](https://github.com/akhodeir/OBAL_V2/blob/main/photo/power_zone.png)

![I2C bus](https://github.com/akhodeir/OBAL_V2/blob/main/photo/i2c_bus.png)

![Buzzer and Leds](https://github.com/akhodeir/OBAL_V2/blob/main/photo/led_buzzer.png)

![Logic Level Shifter](https://github.com/akhodeir/OBAL_V2/blob/main/photo/logic_level_shifter.png)

![safety switch](https://github.com/akhodeir/OBAL_V2/blob/main/photo/safety_switch.png)