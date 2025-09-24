# IO-Homecontrol ESP32 Project – Help & Getting Started

Welcome to the **IO-Homecontrol ESP32 project**!  
This project enables control of Somfy IO screens, shutters, and blinds using an ESP32 combined with an SX1276 LoRa module. Integration with **Home Assistant** is possible via MQTT.

This page collects community (Discord/GitHub) experiences and tips to help you get started quickly.

---

## 🚀 Quick Start

1. **Hardware**: use an ESP32 with **SX1276 (868 MHz)**, e.g. *Heltec WiFi LoRa V2*, *LilyGo T3 V1.6.1*, or *Heltec Wireless Bridge*.  
2. **Flash firmware**: clone the repo and upload using PlatformIO.  
   ```bash
   git clone https://github.com/rspaargaren/iohomecontrol
   ```
   In PlatformIO: *Build* → *Upload*.  
3. **WiFi & Web**: connect to your WiFi and open the ESP32 IP address in your browser.  
4. **Pairing**: add a device, set your screen in pair mode, and run `add XXXX` (XXXX = detected ID).  

---

## 1. Supported Hardware

The project only works with ESP32 boards featuring an **SX1276 LoRa chip**.  
❌ Not supported: SX1262 (e.g. Heltec V3), RFXcom 433 MHz modules.

### Recommended boards
- **Heltec WiFi LoRa V2 (SX1276, 868 MHz)**  
- **LilyGo LoRa32 T3 V1.6.1 (SX1276)**  
- **Heltec Wireless Bridge (SX1276, WiFi/Bluetooth/LoRa)**  
- Alternative: ESP32 + standalone SX1276 module  

> ⚠️ Always select the **868 MHz version** (common in Europe).

---

## 2. Requirements

- ESP32 board with SX1276  
- USB cable (USB-C or micro-USB depending on the board)  
- Computer with:
  - [VS Code](https://code.visualstudio.com/)  
  - [PlatformIO](https://platformio.org/install/ide?install=vscode) plugin  
- Stable WiFi network  
- Optional: 3D printed enclosure ([example case](https://www.printables.com/model/797203-heltec-v2-and-v3-meshtastic-lora-case))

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
5. **Enter WiFi settings** via the web interface (after first boot)  

---

## 4. Web Interface

After connecting to WiFi, open the ESP32’s IP address to access the web interface.

### Features
- Add, edit, and delete devices (screens/shutters)  
- Pair/unpair screens (LINK/UNLINK)  
- Add remotes and link them to devices (WIP)  
- Configure **MQTT settings**  
- Backup/restore configuration (JSON)  

### Limitations
- **HTTPS** not supported (too heavy for ESP32)  
- **No login/authentication** (designed for LAN use only)  

> Tip: Place the device in a *dedicated IoT VLAN* and restrict access via your router/firewall.

---

## 5. Pairing Screens

1. **Add a new device** in the web interface.  
2. Put the screen into **pair mode** using the physical remote (small button on the back; the screen will briefly move).  
3. Run the command in terminal or web interface:  
   ```bash
   add XXXX
   ```
   where `XXXX` is the ID detected by the ESP32.  
4. Done – your screen is now paired.

---

## 6. Pairing Remotes

Pairing remotes allows Home Assistant to also reflect status changes made with the physical remote.

**Steps**  
1. Press buttons on the physical remote so its **ID** is detected.  
2. Add the remote in the web interface.  
3. Open the **gear icon**, select a **device**, and click **LINK**.  

> ⚠️ The remotes UI is still **WIP**. There may be bugs when saving/deleting or when showing the *device select* list.

---

## 7. MQTT & Home Assistant

### Configuring MQTT
1. Enter **Broker IP**, **Username**, and **Password** in the web interface.  
2. Default port: **1883**.  
3. Check broker logs (e.g. Mosquitto in Home Assistant) to verify successful authentication.

### Known points
- **Power cycle persistence**: since **WIP (Aug/Sep 2025)**, MQTT username/password are retained after reboot.  
- **WiFi connection on first boot**: sometimes requires a reset; newer WIP builds improve this.  
- **State reporting**: When using the physical remote, HA may not update the screen’s position unless the remote is paired.

### Movement duration (state “opening/closing”)
- Configure the **movement time** (seconds to open/close) per device in the web interface.  
- This allows HA to show intermediate states instead of jumping directly to “open/closed”.

---

## 8. Known Bugs & WIP

- **MQTT reconnect**: mostly fixed in WIP (Aug/Sep 2025).  
- **Remote management**: adding/removing and *device select* sometimes buggy.  
- **State reporting**: HA may show “open” too quickly; use manual timing per device.  
- **Security**: no HTTPS/login (by design for local control).  

---

## 9. Troubleshooting & Tips

- **Bootloop after flash** → reflash firmware and re-enter WiFi credentials.  
- **Display / pinout issues** → verify board variant (Heltec vs LilyGo) matches configuration.  
- **MQTT flapping** (connect/disconnect) → re-save user/password; check broker ACLs and network/VLAN.  
- **Backup config** before firmware updates: download JSON via web interface.  
- **Solar screens**: this fork supports **solar-powered screens** better than the original repo.  

---

## 10. Community & Support

- **Discord**: active community for feedback, help, and beta testing.  
- **GitHub Issues**: report bugs or feature requests: <https://github.com/rspaargaren/iohomecontrol/issues>  
- **Beta testers**: open a Discord ticket to gain access to **WIP** builds.  

---

## 11. FAQ

**Q: Does Heltec V3 work?**  
A: No, V3 uses **SX1262** → not supported.  

**Q: Can I add HTTPS or login?**  
A: No, the ESP32 is not powerful enough. Use network-level security (e.g. IoT VLAN).  

**Q: Can I control multiple screens at once?**  
A: Yes, via Home Assistant automations and MQTT. Ensure correct timing is configured for each screen.  

**Q: Do I need physical access to the screens?**  
A: No, you can pair them through the remote.  

---

👉 This page is a **living guide** – contributions and improvements are welcome via PRs or issues!
