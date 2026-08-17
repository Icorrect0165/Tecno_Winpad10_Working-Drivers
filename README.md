# Tecno WinPad 10 Drivers Package

This repository contains the essential hardware drivers required to restore full functionality to the **Tecno WinPad 10** (and 10A) 2-in-1 tablet computer after performing a clean installation of Windows 10 (32-bit / x86). 

Without these drivers, crucial system components like the touchscreen, audio hardware, and battery monitoring will not register in the Windows Device Manager.

---

## 💻 Hardware Specifications Overview
* **Processor:** Intel Atom Z3735F Quad-Core (Bay Trail Platform)
* **Architecture:** 32-bit (x86)
* **RAM:** 2 GB
* **Graphics:** Intel HD Graphics (Bay Trail)
* **Audio:** Realtek I2S Audio Codec
* **Touch Panel:** Goodix HID Touchscreen

---

## 📦 Driver Package Contents

The driver package is organized into the following category folders:

* **01_Chipset_SOC:** Intel Atom/Celeron/Pentium Processor Platform Control Unit & SoC Transaction Router (Core INF files).
* **02_Graphics:** Intel HD Graphics drivers for Bay Trail.
* **03_Audio:** Realtek I2S audio and Intel SST Audio Studio drivers.
* **04_Touchscreen:** Goodix Touch HID Vendor-defined collection (`rdacpi.inf`).
* **05_Sensors_Network:** Huawei GNSS Sensor, Realtek Bluetooth, and Broadcom/Realtek Wi-Fi modules.
* **06_Battery:** ACPI Battery Compliant Control drivers.

---

## ⚙️ How to Install the Drivers

Because these OEM components often do not feature automatic `.exe` installers, you can choose between two methods to install them.

### Option A: Automatic 1-Click Install (Recommended)
You can force Windows to automatically scan, match, and install every single driver in this package at once using the built-in Windows Device Manager utility.

1. Open the **Start Menu**, type `cmd`, right-click on **Command Prompt**, and select **Run as administrator**.
2. Navigate to your unzipped driver folder using the `cd` command, or simply type the command below by pointing to the directory.
3. Run the following command to inject and install all drivers recursively:
   ```cmd
   pnputil /add-driver *.inf /subdirs /install
   ```
4. Wait for the command line to finish processing all `.inf` files, then reboot your tablet.

### Option B: Manual Device Manager Installation
If you prefer to install individual missing devices one by one:

1. Right-click the **Start Button** or press `Windows Key + X` and select **Device Manager**.
2. Look for items with a yellow exclamation mark ⚠️ (usually listed under "Unknown Devices" or "Other Devices").
3. Right-click on an **Unknown Device** and select **Update driver**.
4. Click **Browse my computer for drivers**.
5. Click **Browse...** and select the root folder containing this unzipped driver package.
6. Check the box for **Include subfolders** and click **Next**.
7. Repeat this process for all unrecognized devices, then reboot your tablet.

---

## 🛠️ Troubleshooting & Known Issues

### Missing On-Board Devices (Touch/Audio Not Showing Up)
If the touch panel or audio hardware is completely missing from the Device Manager list:
1. You may have accidentally installed Windows 10 in 64-bit (x64) mode. The Intel Atom Z3735F SoC requires a **32-bit (x86)** operating system architecture to address its on-board peripheral buses correctly. Reinstall Windows 10 x86 if necessary.
2. Ensure you have installed the **01_Chipset_SOC** package first. The peripheral buses must be recognized before Windows can "see" the attached audio and touch hardware.

### Inverted or Unresponsive Touchscreen
If the touchscreen registers touches backwards or upside down after installing the Goodix driver:
* Copy the `TouchSetting.gt` configuration file (if provided in your backup) into `C:\Windows\System32\Drivers\`, then restart the device.

---

## 🔒 Disclaimer
*This repository is for informational and recovery purposes. All hardware rights belong to Tecno Mobile and Intel Corporation. Always back up your existing registry and files before updating system hardware configurations.*
