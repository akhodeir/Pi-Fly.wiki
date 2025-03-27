Initial OBAL requires to follow several steps to configure RPI linux kernel to: 
1. Enable I2C
2. Configure I2C speed -> 400KHz 
3. Enable UART
4. Enable SPI
5. Create linux service for Ardupilot
6. Isolate one or two cores for running Arudpilot

OBAL_V2 use a python script to automatize all above steps. You just run it and the magic happens.


To start, please transfer the install.py to RPI4 

    $ scp arducopter pi@192.168.178.93:/home/pi/
    $ scp install.py pi@192.168.178.93:/home/pi/

here I transfer arducopter executable and install.py to my RPI4. My RPI4 has ip address 192.168.178.93


and place the executable (arducopter, arduplane ,rover) in the same path of the python script.
Open terminal on RPI4 and run the following command : 

    $ cd /home/pi
    $ sudo python3 install.py --ip=192.168.178.20 --app=arducopter

The above command will configure I2C, I2C speed, enable UART, enable SPI, create service for the executable to start with the system, create service for Pi Camera and isolate CPU3 for your executable. 

The "--ip" is the IP address of the Ground Station that will receive the telemetry.
The "--ip" is the name of executable.


# Autopilot Service - systemd Configuration

## Overview
This **systemd** service runs an **autopilot application**, handling telemetry and serial communication.  
It ensures high-priority execution with **real-time I/O scheduling**, CPU affinity, and automatic restart on failure.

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
This **systemd** service configures a Raspberry Pi to stream video from the **Pi Camera** using `rpicam-vid` and `GStreamer`.  
It outputs an **H.264 RTP stream** over UDP to a specified IP and port.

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

