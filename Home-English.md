[☕ Support the project on BuyMeACoffee](https://buymeacoffee.com/dyna_mite)

# IO-Homecontrol ESP32 Project – Help & Getting Started

Welcome to the **IO-Homecontrol ESP32 project**!  
This project enables you to control Somfy IO screens, shutters, and blinds using an ESP32 combined with an SX1276 LoRa module. Integration with **Home Assistant** is possible via MQTT.

This page collects experiences and tips from the community (Discord/GitHub) to help you get started quickly.

---

## 🚀 Quick Start

1. **Hardware**: use an ESP32 with **SX1276 (868 MHz)**, e.g. *Heltec WiFi LoRa V2*, *LilyGo T3 V1.6.1*, or *Heltec Wireless Bridge*.  
2. **Flashing firmware**: clone the repo and upload via PlatformIO.  
   ```bash
   git clone https://github.com/rspaargaren/iohomecontrol
   ```
   In PlatformIO: *Build* → *Upload*.  
3. **WiFi & Web**: connect to your WiFi and open the ESP32 IP address in your browser.  
4. **Pairing**: add a device, set your screen in pair mode, and pair the device in the screen settings page 

---

## 1. Supported Hardware

The project only works with ESP32 boards featuring an **SX1276 LoRa chip**.  
❌ Not supported: SX1262 (such as Heltec V3), RFXcom 433 MHz modules.

### Recommended boards
- **Heltec WiFi LoRa V2 (SX1276, 868 MHz)**  
- **LilyGo LoRa32 T3 V1.6.1 (SX1276)**  
- **Heltec Wireless Bridge (SX1276, WiFi/Bluetooth/LoRa)**  
- Alternative: ESP32 + standalone SX1276 module  

> ⚠️ Always choose the **868 MHz version** (commonly used in Europe).

---

## 2. Requirements

- ESP32 board with SX1276  
- USB cable (USB-C or micro-USB depending on the board)  
- Computer with:
  - [VS Code](https://code.visualstudio.com/)  
  - [PlatformIO](https://platformio.org/install/ide?install=vscode) plugin  
- Stable WiFi  
- Optional: 3D printed case ([example case](https://www.printables.com/model/797203-heltec-v2-and-v3-meshtastic-lora-case))

---

## 3. Installation

1. **Download the repository**  
   ```bash
   git clone https://github.com/rspaargaren/iohomecontrol
   ```
2. **Open the project in VS Code (PlatformIO)**  
3. **Check `platformio.ini`** (correct board selection)  
4. **Flash the firmware to the board**  
   - PlatformIO: *Build* → *Upload*
5. **Flash the filesystem to the board**
   - PlatformIO: build filesystem -> upload
6. **Enter WiFi configuration** via the web interface (after first boot)  

---

## 4. Web Interface

After connecting to WiFi, open the ESP32 IP address in your browser, or visit **Miopenio.local**.

### Features
- Add, edit, and remove devices (screens/shutters)  
- Pair/unpair screens (LINK/UNLINK)  
- Add **remotes** and link them to devices  
- Configure **MQTT settings**  
- **Backup/Restore** configuration (JSON)  

### Limitations
- **HTTPS** not supported (too heavy for ESP32)  
- **No login** (designed for local LAN use only)  

> Tip: Place the device in a *separate IoT VLAN* and restrict access via your router/firewall.

---

## 5. Pairing Screens

1. **Add a new device** in the web interface.  
2. Put your screen in **pair mode** using the physical remote (small button on the back; the screen will briefly move).  
3. Click the **gear icon** on your new device and pair it. The screen will briefly move again.  
4. Done – the screen is now paired.

---

## 6. Pairing Remotes

Pairing remotes ensures that manual control is also reflected in Home Assistant.

**Steps**  
1. Press a button on the physical remote so its **ID** is detected.  
2. Add the remote in the web interface.  
3. Open the **gear icon** on the remote, select a **device**, and click **LINK**.  

---

## 7. MQTT & Home Assistant

### Configuring MQTT
1. Enter **Broker IP**, **Username**, and **Password** in the web interface.  
2. Default port: **1883**.  
3. Check broker logs (e.g. Mosquitto in Home Assistant) to verify authentication.

### Known points
- **Power cycle persistence**: since the **WIP (Aug/Sep 2025)** build, MQTT username/password are saved across reboots.  
- **WiFi connection on first boot**: in some cases the ESP32 only connects after a reset; newer WIP builds improve this.  
- **Status/position reporting**: When using the physical remote, HA may not always detect the new position immediately; pairing the remote helps.

### Movement duration (state “opening/closing”)
- Set the **movement time** (open/close in seconds) per device via the **gear icon** in the web interface.  
- This allows HA to show intermediate states instead of jumping directly to “open/closed”.  

---

## 8. Known Bugs & WIP

- **MQTT reconnect**: largely fixed in WIP (Aug/Sep 2025).  
- **Remote management**: adding/removing and *device select* can still be buggy.  
- **State reporting**: HA may show “open” too quickly; use manual timing per device.  
- **Security**: no HTTPS/login (deliberate choice for local-only control).  

---

## 9. Troubleshooting & Tips

- **Bootloop after flash** → reflash (re-image) and re-enter WiFi settings.  
- **Display / pinout issues** → check if your board variant (Heltec/LilyGo) matches the configured pins.  
- **MQTT flapping** (connect/disconnect) → re-save username/password; check broker ACLs and network/VLAN.  
- **Backup config** before updating firmware: download JSON via the web interface.  
- **Solar screens**: this fork also supports **solar-powered** screens (better timing than the original repo).  

---

## 10. Community & Support

- **Discord**: active for feedback, help, and beta testing. <https://discord.gg/DVMYKebZSs>  
- **GitHub Issues**: report bugs or feature requests via: <https://github.com/rspaargaren/iohomecontrol/issues>  
- **Beta testers**: open a ticket on Discord to gain access to **WIP** builds.  

---

## 11. FAQ

**Q: Does Heltec V3 work?**  
A: No, V3 usually uses **SX1262** → not supported.   

**Q: Can I control multiple screens at once?**  
A: Yes, via Home Assistant automations and MQTT. Ensure correct timing is configured per screen.  

**Q: Do I need physical access to the screens?**  
A: No, you can also pair them via the remote.  

---

👉 This page is a **living guide** – contributions and improvements are welcome via PRs or issues!
