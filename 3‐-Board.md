## RC Input Protocols in OBAL  

### Initial OBAL (PWM/PPM)  
The initial version of OBAL used **PWM** and **PPM** as the default receiver protocols:  

- **PWM** is an analog protocol that requires multiple pins, consuming valuable Raspberry Pi GPIO resources and increasing processing overhead.  
- **PPM** is also an analog signal, making it susceptible to electrical noise, which can affect measurement accuracy.  

### OBAL_V2 (IBUS/SBUS)  
**OBAL_V2** improves upon the initial design by utilizing **IBUS** and **SBUS**, both of which are digital protocols that operate over a **UART interface**.  

There are two signal paths for RC input:  

1. **SBUS Path** → Connected to a simple **inverter (transistor)**.  
2. **IBUS Path** → Connected to a **voltage divider** to step down the 5V RC receiver signal to 3.3V, making it compatible with the Raspberry Pi 4.  

![RCInput](https://github.com/akhodeir/OBAL_V2/blob/main/photo/RC_Input.png)  

### Selecting IBUS or SBUS  
Use a **header jumper** to connect the **middle pin** with either **IBUS** or **SBUS**.  

<img src="https://github.com/akhodeir/OBAL_V2/blob/main/photo/header_jumper.jpg" width="250" >  

### Testing & Recommendations  
- **SBUS** has been tested and performs **very well**—it is highly responsive. **Use SBUS whenever possible.**  
- **IBUS** appears to be less responsive than SBUS and requires further investigation.  



![power supply](https://github.com/akhodeir/OBAL_V2/blob/main/photo/power_zone.png)

<img src="https://github.com/akhodeir/OBAL_V2/blob/main/photo/power_module.jpg" width="250" >  


![I2C bus](https://github.com/akhodeir/OBAL_V2/blob/main/photo/i2c_bus.png)

### Powering LEDs and Buzzer  
I used **ULN2003A** since it is available in most electronics shops and provides enough power for the LEDs and the buzzer.![Buzzer and Leds](https://github.com/akhodeir/OBAL_V2/blob/main/photo/led_buzzer.png)

### GPS Voltage Conversion  
The **GPS (HGLRC M100-5883 GPS)** operates at **5V only**. To interface it with the Raspberry Pi, I used a simple **voltage divider** to step down the signal from **5V to 3.3V**.
![Logic Level Shifter](https://github.com/akhodeir/OBAL_V2/blob/main/photo/logic_level_shifter.png)

### PCA9685 OE Pin Control  
The **PCA9685** has an **OE (Output Enable) pin**, which is **active low**. It is internally connected to a **10 KΩ resistor to ground**, so I can directly connect it to an **RPI pin** for control. There is **no need** for any additional pull-up resistors or extra components, unlike the initial OBAL design.

![safety switch](https://github.com/akhodeir/OBAL_V2/blob/main/photo/safety_switch.png)