# Initial OBAL Configuration for Raspberry Pi

## 🚀 Overview
The **initial OBAL setup** requires several steps to **configure the Raspberry Pi Linux kernel** for running **ArduPilot**.  
These steps are essential to ensure proper communication and system optimization.

---

## ⚙️ **Steps to Configure RPI Linux Kernel**

1. **Enable I2C**  
   - I2C communication is enabled for peripheral devices like sensors.

2. **Configure I2C Speed**  
   - Set the I2C speed to **400 KHz** for improved data transfer rates.

3. **Enable UART**  
   - UART is activated to facilitate serial communication with connected devices.

4. **Enable SPI**  
   - SPI (Serial Peripheral Interface) is enabled for high-speed data transfer with external peripherals.

5. **Create Linux Service for ArduPilot**  
   - A systemd service is created to ensure **ArduPilot** starts automatically on boot.

6. **Isolate One or Two CPU Cores for ArduPilot**  
   - One or more CPU cores are isolated to **optimize performance** and ensure ArduPilot runs without interference from other processes.

---

## ✅ **Summary**

The above steps are not easy and takes long time so I decided to automate it all 😃

---
# OBAL_V2 - Install OS on Raspberry Pi 4

![select OS](https://github.com/akhodeir/OBAL_V2/blob/main/photo/rpi_os.png)
![select board](https://github.com/akhodeir/OBAL_V2/blob/main/photo/rpi_install.png)
![configure OS](https://github.com/akhodeir/OBAL_V2/blob/main/photo/rpi_general.png)
![configure SSH](https://github.com/akhodeir/OBAL_V2/blob/main/photo/rpi_ssh.png)
---
# OBAL_V2 - Automated Installation Script for ArduPilot on Raspberry Pi 4

## 🚀 Overview
**OBAL_V2** provides a **Python script** (`install.py`) that automates the entire setup process for running **ArduPilot** on a Raspberry Pi 4.  
With a single command, it configures the system, sets up services, and ensures optimal performance.  

---

## 📥 **Step 1: Transfer Files to Raspberry Pi 4**
To begin, transfer the **ArduPilot executable** and **`install.py`** to your Raspberry Pi 4.  

Run the following commands on your local machine:  
```sh
scp install.py pi@192.168.178.93:/home/pi/
scp ardupilot.parm pi@192.168.178.93:/home/pi
scp arducopter pi@192.168.178.93:/home/pi/

```
### 🔹 Explanation:
- The **`scp` command** transfers files over SSH.
- Replace **`arducopter`** with the correct executable (`arducopter`, `arduplane`, or `rover`).
- Ensure the **IP address** (`192.168.178.93`) matches your **Raspberry Pi 4**.

---

## 🛠 **Step 2: Run the Installation Script**
Once the files are transferred, **log into the Raspberry Pi 4** and execute the script:  

```sh
cd /home/pi
sudo python3 install.py --ip=192.168.178.20 --app=arducopter
```

### 🔹 Parameters:
- **`--ip=192.168.178.20`** → The **IP address of the Ground Station** receiving telemetry.
- **`--app=arducopter`** → The name of the **ArduPilot executable** (`arducopter`, `arduplane`, or `rover`).

---

## ⚙️ **What Does the Script Do?**
The `install.py` script performs the following tasks automatically:
✔️ **Configures I2C**  
✔️ **Optimizes I2C speed**  
✔️ **Enables UART & SPI**  
✔️ **Creates a systemd service** for the executable to **start on boot**  
✔️ **Creates a systemd service** for the **Pi Camera**  
✔️ **Isolates CPU2[Pi Camera] and CPU3[Ardupilot]** for optimized performance  

---

## ✅ **Summary**
With **OBAL_V2**, setting up **ArduPilot on Raspberry Pi 4** is quick and hassle-free! 🚀  

```sh
sudo cat /boot/firmware/config.txt
sudo cat /boot/firmware/cmdline.txt
```

# Autopilot Service - systemd Configuration

## Overview
This section is to give more details about the created service via the script. there are no steps to follow.
This **systemd** service runs an **autopilot application**, handling telemetry and serial communication.  
It ensures high-priority execution with **real-time I/O scheduling**, CPU affinity, and automatic restart on failure.
```sh
sudo cat /lib/systemd/system/ardupilot.service
```
---

## 📜 Service Configuration Breakdown

### 1️⃣ Service Description
```ini
Description=Autopilot service
```
- Provides a **brief description** of the service.

### 2️⃣ Service Start Dependencies
```ini
After=systemd-modules-load.service
```
- Ensures the service **starts only after kernel modules are loaded**.
- Essential for hardware requiring module-based drivers.

### 3️⃣ Service Type
```ini
Type=simple
```
- Runs the command **directly** without forking.

### 4️⃣ Command Execution
```ini
ExecStart={appPath} --serial0 udp:{ip}:14550:bcast --serial4 /dev/ttyAMA4
```
- **`{appPath}`** → The full path to the autopilot executable.
- **Serial ports**:
  - `--serial0 udp:{ip}:14550:bcast` → Sends telemetry data over **UDP broadcast** to port **14550**.
  - `--serial4 /dev/ttyAMA4` → Uses **serial port `/dev/ttyAMA4`** for another communication channel.

### 5️⃣ Restart Policy
```ini
Restart=on-failure
```
- Automatically restarts the service **if it crashes or fails**.

### 6️⃣ CPU Affinity
```ini
CPUAffinity=3
```
- Binds the process to **CPU core 3** for optimized performance.

### 7️⃣ I/O Scheduling
```ini
IOSchedulingClass=real-time
IOSchedulingPriority=0
```
- **`IOSchedulingClass=real-time`** → Gives the process **high-priority disk access**.
- **`IOSchedulingPriority=0`** → The highest priority level within **real-time I/O scheduling**.

### 8️⃣ Process Priority
```ini
LimitNICE=-10
```
- Allows the process to have a **higher CPU priority** (`nice -10`).
- **Lower nice values = higher priority** (range: `-20` to `19`).

### 9️⃣ Installation Target
```ini
[Install]
WantedBy=multi-user.target
```
- Ensures the service **starts automatically on boot** in a multi-user environment.

---

## ✅ Summary
This **autopilot systemd service**:
✔️ Starts **after kernel modules are loaded**  
✔️ Runs the autopilot application with **UDP and serial communication**  
✔️ **Restarts automatically** if it fails  
✔️ Uses **CPU core 3** for performance optimization  
✔️ Has **real-time I/O scheduling** for low-latency operation  
✔️ Runs with **higher CPU priority (`nice -10`)**  

---

## ✈️ **Use Case**
This service is designed for **autonomous flight control**, telemetry handling, and efficient serial communication. 🚀  
Let me know if you need modifications! 📡


# Pi Camera as a Webcam - systemd Service Configuration

## Overview
This section is to give more details about the created service via the script. there are no steps to follow.
This **systemd** service configures a Raspberry Pi to stream video from the **Pi Camera** using `rpicam-vid` and `GStreamer`.  
It outputs an **H.264 RTP stream** over UDP to a specified IP and port.

```sh
sudo cat /lib/systemd/system/picamera.service 
```
---

## 📜 Pi Camera Service Configuration Breakdown

### 1️⃣ Service Description
```ini
Description=Run Pi Camera as Webcam
```
- Provides a **brief description** of what the service does.

### 2️⃣ Service Start Dependencies
```ini
After=network.target
```
- Ensures the service starts **only after the network is available**.

### 3️⃣ Service Type
```ini
Type=simple
```
- Runs the command **directly** without forking a new process.

### 4️⃣ Restart Policy
```ini
Restart=on-failure
```
- Automatically restarts the service **if it crashes or fails**.
- Useful for maintaining continuous video streaming.

### 5️⃣ Command Execution
```ini
ExecStart=/bin/sh -c "rpicam-vid -n --width 1280 --height 720 -b 1000000 --framerate 15 -t 0 -o - | gst-launch-1.0 -v fdsrc ! h264parse ! rtph264pay config-interval=10 pt=96 ! udpsink host={ip} port=9000"
```
- **`rpicam-vid`** captures video from the **Raspberry Pi Camera** with:
  - `--width 1280 --height 720` → Sets **720p resolution**.
  - `-b 1000000` → Bitrate set to **1 Mbps**.
  - `--framerate 15` → Captures video at **15 FPS**.
  - `-t 0` → Runs indefinitely.
  - `-o -` → Outputs video **to stdout**.

- **`gst-launch-1.0`** pipes the video stream to **GStreamer**, which:
  - **Parses H.264 video** (`h264parse`).
  - **Encapsulates it into RTP packets** (`rtph264pay`).
  - **Streams it over UDP** (`udpsink host={ip} port=9000`).

### 6️⃣ CPU Affinity
```ini
CPUAffinity=2
```
- Runs the process **only on CPU core 2**, optimizing performance.

### 7️⃣ Restart Policy (Duplicate Entry)
```ini
Restart=on-failure
```
- **(Redundant)**: Already declared earlier, can be removed.

### 8️⃣ Installation Target
```ini
[Install]
WantedBy=default.target
```
- Ensures the service **starts automatically** on boot.

---

## ✅ Summary
This **systemd service**:
✔️ Captures video from

