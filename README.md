# kraky-lite-2.1

Kraky-lite2.1 is the third version of the project kraky-lite.
The project Kraky-lite was inspired by Kraky, another project that i'm developing, and the focus
is to create a cheaper and DIY alternative for the flipper zero.

In this version the PCB is divided in 2 layers, one for power delivery and one for signal.

You can use it connected to a battery via the 18650 slot in the back or connected via usb-c.

I would soggest putting first all the smd commponents on the top layer, then the smd components on the bottom layer, and last the tht components.

I started this journey because i want to create a better version of my project kraky-lite, and i'm doing it by first using smd components instead of the 
tht modules so i can do some expirience soldering very small parts and stopping using pre made modules but recreating them myself.

---

# Main Components
| Function | Component |
|--------|----------|
| Logic board | **ESP32-S3 N16R8** |
| wifi | **nrf24l01** |
| Sub-GHz | **CC1101** |
| Battery charger | **CN3163** |
| Battery | **INR18650** |
| microSD Slot | **MSD4A** |
| Buttons | 1 tactile buttons and a rotary encoder |
| Display | TFT Display |
| COM converter | **CH343P** |

---

# WIRING DIAGRAM

# ESP32

<img width="745" height="542" alt="Screenshot 2026-12-12 192403" src="https://github.com/user-attachments/assets/9282232d-dd46-497a-b946-b70b3840fa09" />


 # POWER DELIVERY SYSTEM
 
<img width="1054" height="583" alt="Screenshot 2026-12-12 192418" src="https://github.com/user-attachments/assets/24569666-4536-4d3d-ad53-51cc0af3e973" />



# WIFI

<img width="775" height="355" alt="Screenshot 2026-12-12 192425" src="https://github.com/user-attachments/assets/3ff51725-6a16-41fa-a4f9-f3bff17c99e5" />



# SUB-GHZ

<img width="850" height="511" alt="Screenshot 2026-12-12 192432" src="https://github.com/user-attachments/assets/9f683f70-5bd0-4a5e-8426-5d890d8ba67e" />



# MICROSD SLOT

<img width="434" height="342" alt="Screenshot 2026-12-12 192444" src="https://github.com/user-attachments/assets/7d5a0cfb-ef1c-4c8e-983c-9c0c916fe4c4" />



# DISPLAY

<img width="342" height="240" alt="Screenshot 2026-12-12 192437" src="https://github.com/user-attachments/assets/fcfcd97a-d0a5-414b-b22e-e2c841f7789e" />



---

# PCB

<img width="979" height="699" alt="Screenshot 2026-12-12 192331" src="https://github.com/user-attachments/assets/f9eb5214-549d-47ed-8764-e18a78f02ad2" />




---

# 3D render

<img width="999" height="696" alt="Screenshot 2026-12-12 192342" src="https://github.com/user-attachments/assets/ae771f94-7c85-4ee0-b4b5-8af0dd7ef822" />



---

# Responsible Use
Kraky-lite2.1 is built to make it easier for anyone to explore and understand how multifunction electronic devices work in everyday life. It’s not intended for bypassing security systems or breaking any laws.

All features are implemented with an educational and experimental focus.

---

# Tools Used

- KiCad 10
- Fusion360
- PlatformIO
---
## AI disclosure: 
I've used tools such as Claude to help me trouble shoot some problems that i had in the previous version, and to help me make the firmware.
