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


## systemd Service Configuration Explanation

### 1. Restart Behavior
- **`Restart=on-failure`**  
  - Automatically restarts the service if it **exits with a failure** (non-zero status).
  - Does **not** restart if the service exits normally.
  - Other options:  
    - `always` – Restart regardless of exit status.  
    - `on-abnormal` – Restart on crashes (e.g., segmentation faults).  
    - `on-success` – Restart only if the service exits cleanly.  

### 2. CPU Affinity
- **`CPUAffinity=3`**  
  - Binds the process to specific **CPU cores**.
  - The number `3` in binary (`00000011`) means **CPU cores 0 and 1** are selected.
  - Example:  
    - `CPUAffinity=0 2 4` – Runs only on CPU cores **0, 2, and 4**.

### 3. I/O Scheduling
- **`IOSchedulingClass=real-time`**  
  - Defines the **I/O priority** level for the process.
  - Available options:
    - `none` (default)
    - `idle` (lowest priority)
    - `best-effort` (default for most processes)
    - `real-time` (highest priority, requires root permissions)

- **`IOSchedulingPriority=0`**  
  - Sets the **priority within the I/O scheduling class**.
  - For `real-time`, the priority ranges from **0 (highest) to 7 (lowest)**.
  - A lower value gives the process faster **disk access**.

### 4. Process Priority
- **`LimitNICE=-10`**  
  - Defines the **lowest nice value** the process can have.
  - The **nice value** controls CPU priority (-20 = highest priority, 19 = lowest).
  - Setting `LimitNICE=-10` allows the process to **run at higher CPU priority**.

### Summary
This configuration optimizes the service by:
✅ Ensuring it **restarts on failure**  
✅ Assigning it to **specific CPU cores**  
✅ Giving it **high-priority real-time I/O scheduling**  
✅ Allowing **higher CPU priority** (`nice -10`)  

This setup is ideal for **latency-sensitive or real-time applications**.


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

