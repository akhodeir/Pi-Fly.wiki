## 🛠 **SSH into Raspberry Pi**

To **SSH** into your Raspberry Pi, use the following command:

```sh
ssh pi@192.168.178.93
```

### 🔹 **Explanation:**
- `pi` → The username for the Raspberry Pi (default username).
- `192.168.178.93` → The **IP address** of your Raspberry Pi.

---

## ✅ **Summary**
Use the above command to **remotely access** your Raspberry Pi via **SSH**. Let me know if you need further help! 😃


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