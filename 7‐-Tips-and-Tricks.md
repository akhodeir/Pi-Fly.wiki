## 🛠 **SSH into Raspberry Pi**

To **SSH** into your Raspberry Pi, use the following command:

```sh
ssh pi@192.168.178.93
```

### 🔹 **Explanation:**
- `pi` → The username for the Raspberry Pi (default username).
- `192.168.178.93` → The **IP address** of your Raspberry Pi.

---
## 🛠 **Transfer Files Using SCP**

### 🔹 **Transfer `arducopter` to Raspberry Pi:**

To transfer the **`arducopter`** file to your Raspberry Pi, use the following command:

```sh
scp arducopter pi@192.168.178.93:/home/pi
```

### 🔹 **Transfer `arducopter` from Raspberry Pi to Local Machine:**

To transfer the **`arducopter`** file from your Raspberry Pi to your local machine, use this command:

```sh
scp pi@192.168.178.93:/home/pi/arducopter .
```

---
## 🛠 **Stop Bluetooth on Raspberry Pi**

To **disable and stop Bluetooth** on your Raspberry Pi, run the following commands:

```sh
sudo systemctl disable hciuart
sudo systemctl stop hciuart
sudo systemctl status hciuart
```

## 🔹 **To Know Current IP Address:**
Run the following command to display your current IP address:

```sh
hostname -I | xargs -n 1
```

## 🔹 **To Set a Static IP Address:**
Use the following command to open the **Network Manager Text User Interface (nmtui)** and configure a static IP:

```sh
sudo nmtui
```

## 🛠 **Control ArduPilot Service**

To **manage the ArduPilot service**, use the following commands:

### 🔹 **Enable ArduPilot Service on Boot:**
```sh
sudo systemctl enable ardupilot
```

### 🔹 **Start ArduPilot Service:**
```sh
sudo systemctl start ardupilot
```

### 🔹 **Restart ArduPilot Service:**
```sh
sudo systemctl restart ardupilot
```

### 🔹 **Check Status of ArduPilot Service:**
```sh
sudo systemctl status ardupilot
```

### 🔹 **Stop ArduPilot Service:**
```sh
sudo systemctl stop ardupilot
```

---


## 🛠 **Check Service Log for ArduPilot Service**

To **view the real-time logs** for the **ArduPilot service**, use the following command:

```sh
sudo journalctl -u ardupilot -f
```

### 🔹 **Explanation:**
- `-u ardupilot` → Filters the logs for the **ArduPilot** service.
- `-f` → Follows the log output in real-time, showing new entries as they occur.

---

## 🛠 **Stream Video Using Pi Camera**

### 🔹 **On Raspberry Pi (Streaming from Pi Camera to UDP):**

Use the following command to stream video from your Pi Camera over UDP:

```sh
rpicam-vid -n --width 1280 --height 720 -b 1000000 --framerate 15 -t 0 -o - | gst-launch-1.0 -v fdsrc ! h264parse ! rtph264pay config-interval=10 pt=96 ! udpsink host=192.168.178.20 port=9000
```

### 🔹 **On macOS (Receiving and Displaying the Video Stream):**

To receive and display the stream on **macOS**, use the following command:

```sh
gst-launch-1.0 -v udpsrc port=9000 caps='application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264' ! rtph264depay ! avdec_h264 ! videoconvert ! autovideosink sync=f
```

---
## 🛠 **I2C Commands for Raspberry Pi**

### 🔹 **Detect I2C Devices:**
Install tools : 
```sh
sudo apt-get install i2c-tools
```
To detect devices connected to the I2C bus, use the following command:

```sh
i2cdetect -y 1
```

### 🔹 **Dump I2C Device Data:**

To dump the data of a specific I2C device (e.g., at address `0x68`), run:

```sh
i2cdump -y 1 0x68
```

---
## 🛠 **Check Task for ArduCopter**

To check the task (process) related to **ArduCopter**, use the following command:

```sh
ps -eo pid,comm,psr | grep arducopter
```

### 🔹 **Explanation:**
- `ps -eo pid,comm,psr` → Lists all processes along with their **PID**, **command name**, and **processor**.
- `grep arducopter` → Filters the output to show only the **ArduCopter** process.

---
## 🛠 **Reboot and Shutdown Commands**

### 🔹 **Reboot the System:**

To reboot your system immediately, run the following command:

```sh
sudo reboot now
```

### 🔹 **Shutdown the System:**

To shut down your system immediately, use the following command:

```sh
sudo shutdown -h now
```
---
## 🛠 **Using GPS Separately from ArduPilot**

To use the GPS separately from **ArduPilot**, follow these steps:

### 🔹 **Stop ArduPilot Service:**

First, stop the ArduPilot service:

```sh
sudo systemctl stop ardupilot
```

### 🔹 **Update and Install GPS Packages:**

Update the system and install the necessary GPS packages:

```sh
sudo apt-get update
sudo apt-get install gpsd gpsd-clients
```

### 🔹 **Stop and Disable GPSD Socket:**

Stop and disable the GPSD socket service:

```sh
sudo systemctl stop gpsd.socket
sudo systemctl disable gpsd.socket
```

### 🔹 **Start GPSD with GPS Device:**

Start the GPS daemon (gpsd) with your GPS device:

```sh
sudo gpsd /dev/ttyAMA4 -F /var/run/gpsd.sock -s 230400
```

### 🔹 **Check GPS Data:**

Use the `cgps` command to display the GPS data:

```sh
cgps -s
ç

use the following command to check i2c issues:

```sh
dmesg | grep i2c
```sh
---
