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


## Powering the System  
There are **three ways** to power the system:  

1. **Power Module** – Provides **+5V**.  
2. **UBEC (Universal Battery Eliminator Circuit)** – Provides **5V**.  
3. **USB-C** – Powers the Raspberry Pi, which in turn powers the board.  

⚠️ **Warning:** Never use more than **one power source** at a time, as this can **damage the Raspberry Pi or the board**.  

![power supply](https://github.com/akhodeir/OBAL_V2/blob/main/photo/power_zone.png)  

**Note:** The measured **idle current** is **450 mA**.

I added a **MOSFET (IRLML6344)** for **reverse polarity protection**.  
- **IRLML6344 Specs:**  
  - **RDS(on) max** = **29 mΩ**  
  - **Id** = **5A**

IRLML6344 is recommended if you are going to use UBEC. you can easily bypass it by connecting the drain to the source.

you can use a voltage regulator module 3.3v (based on ADS1117 - 3.3v) if you have special requirement or simply bypass the regulator by connecting VIN with VOUT on the board.

<img src="https://github.com/akhodeir/OBAL_V2/blob/main/photo/AMS1117.jpg" width="250" >  

power module (6 Pins female socket 1.25mm grid) : 

<img src="https://github.com/akhodeir/OBAL_V2/blob/main/photo/power_module.jpg" width="250" >  

## I2C Sensors and Bus Speed  
All sensors, including:  
- **Compass (from GPS)**  
- **IMU and Baro**  
- **PCA9685**  
- **Display**  
- **ADS1115**  

are connected to the **I2C bus** of the Raspberry Pi 4. The **I2C bus speed is 400KHz**, so there is **no concern** about delays from each component.

![I2C bus](https://github.com/akhodeir/OBAL_V2/blob/main/photo/i2c_bus.png)

### IMU Connection Observation  
I decided to connect the **IMU** to **I2C** rather than using the **Serial port**, as was done in the initial OBAL.  

A key observation is that many **IMUs** (e.g., **GY-91, GY-912, GY-87, GY-86, GY-85, GY-521, BNO055, Gy-BNO085, etc.**) follow the same pinout pattern:  
**[VCC, GND, SCL, SDA]**  

This allows for **interchangeability** of different IMUs without modifying the PCB layout, the software driver needs to be updated.  

I tested:  
- **GY-912 (ICM20948-based)**  
- **GY-91 (MPU9250-based)**  

Both worked fine with only **software changes** required.  

### Important Note for GY-91 Users  
If you are using the **GY-91**, ensure that the **first pin is not connected** to the board. **Keep it floating in the air.**  
- **GY-91 Pinout:**  
  **[VIN, 3V3, GND, SCL, SDA]**  
- Simply **ignore the first pin (VIN)** when connecting it.


## Powering LEDs and Buzzer  
I used **ULN2003A** since it is available in most electronics shops and provides enough power for the LEDs and the buzzer.![Buzzer and Leds](https://github.com/akhodeir/OBAL_V2/blob/main/photo/led_buzzer.png)

I am using active buzzer

## GPS Voltage Conversion  
The **GPS (HGLRC M100-5883 GPS)** operates at **5V only**. To interface it with the Raspberry Pi, I used a simple **voltage divider** to step down the signal from **5V to 3.3V**.
![Logic Level Shifter](https://github.com/akhodeir/OBAL_V2/blob/main/photo/logic_level_shifter.png)


you can directly solder the wires of the GPS module to the board or use 6 Pins female socket 1.25mm grid
Please connect your Tx_GPS to Tx on the board since I internally re-wire the Tx to the UART RX. 

## PCA9685 OE Pin Control  
The **PCA9685** has an **OE (Output Enable) pin**, which is **active low**. It is internally connected to a **10 KΩ resistor to ground**, so I can directly connect it to an **RPI pin** for control. There is **no need** for any additional pull-up resistors or extra components, unlike the initial OBAL design.

![safety switch](https://github.com/akhodeir/OBAL_V2/blob/main/photo/safety_switch.png)