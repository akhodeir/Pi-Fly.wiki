## 🛠 **My Configuration for QGroundControl**

Here’s my configuration for **QGroundControl**:

### 🔹 **Display Type:**
Set the display type to **SSD1306**:

```sh
NTF_DISPLAY_TYPE ssd1306
```

### 🔹 **Serial Port for GPS:**
Set **Serial4** to connect to the **GPS** at **230400 baud rate**:

```sh
SERIAL4_BAUD 230400
SERIAL_OPTIONS 0
SERIAL4_PROTOCOL GPS
```

### 🔹 **RC5 Option (Arm/Disarm):**
Set **RC5** to arm/disarm with **version 4.2 or higher**:

```sh
RC5_OPTION -> ArmDisarm(4.2 or higher)
```

### 🔹 **AHRS Orientation:**
Set the **Yaw** orientation to **270 degrees**:

```sh
AHRS_ORIENTATION Yaw 270
```

### 🔹 **Communication Protocol:**
Set the communication protocol to **SBUS**:

```sh
RC_PROTOCOLS = SBUS
```

### 🔹 **RC6 Functions:**
Set **RC6** for the following functions:
- **Land**
- **Stabilize**
- **Altitude Hold (althld)**

```sh
RC6 land , stabilize , althld
```

---

