# OBAL Kernel Configuration and Updates

## 🚀 Overview
The initial OBAL setup used an old Linux kernel with **`CONFIG_STRICT_DEVMEM=y`**, causing issues that required **kernel recompilation** to overcome. In this setup, the kernel needed to be recompiled with **`CONFIG_STRICT_DEVMEM=n`**. This was quite a **headache**.

---

## 🔧 **Kernel Configuration Changes in New Releases**

With the release of the **RPI "Bookworm"** operating system, **`CONFIG_STRICT_DEVMEM`** is now set to **`no`** by default. This eliminates the need for kernel recompilation.

### To verify the configuration on your Raspberry Pi, run the following commands:
```sh
$ sudo modprobe configs
$ zcat /proc/config.gz | grep STRICT_DEVMEM
```
You should see:
```sh
# CONFIG_STRICT_DEVMEM is not set
```

---

## ⚙️ **System Architecture Updates**

- **Initial OBAL** was based on a **32-bit** system, which limited the **speed** of the system as the application accessed **32-bit chunks** in memory.
- **OBAL_V2** has transitioned to a **64-bit** architecture with **Bookworm**, enabling better performance and scalability.

---

## ✅ **Summary**
With the new **64-bit Bookworm** release, the need for kernel modifications is eliminated, improving overall performance and simplifying the setup. 🚀  
Let me know if you need more details or have any questions! 😃

---
