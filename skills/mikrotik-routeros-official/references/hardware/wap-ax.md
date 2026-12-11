# wAP ax

> User manual for the MikroTik wAP ax (wAPG-5HaxD2HaxD): first-time setup, powering, ports, mounting, configuration, buttons, accessories, specifications and safety warnings. wAP ax brings fast and reliable Wi-Fi 6 to...

![wAP ax](./img/api_wapg-5haxd2haxd.jpg)

## [wAP ax](https://mikrotik.com/product/wap_ax) (wAPG-5HaxD2HaxD)

wAP ax brings fast and reliable Wi-Fi 6 to your countryside getaway or any other challenging environments, such as a rural gas station or a bus stop. See the [wAP ax product page](https://mikrotik.com/product/wap_ax) for full specifications and brochures.

## Safety Warnings

- Before you work on any MikroTik equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents. The installer should be familiar with network structures, terms, and concepts.
- Use only the power supply and accessories approved by the manufacturer, and which can be found in the original packaging of this product.
- This equipment is to be installed by trained and qualified personnel, as per these installation instructions. The installer is responsible for making sure, that the Installation of the equipment is compliant with local and national electrical codes. Do not attempt to disassemble, repair, or modify the device.
- This product is intended to be mounted outdoors on a pole but can also be installed indoors. Please read the mounting instructions carefully before beginning installation. Failure to use the correct hardware and configuration or to follow the correct procedures could result in a hazardous situation for people and damage to the system.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Please use this product with care and operate at your own risk!
- The socket-outlet shall be installed near the equipment and shall be easily accessible.
- In the case of device failure, please disconnect it from power. The fastest way to do so is by unplugging the power adapter from the power outlet.
- To avoid contamination of the environment, separate the device from household waste and dispose of it in a safe manner, for example, in designated areas. Become familiar with procedures for properly transporting the equipment to designated collection points in your area.
- This is a Class A product. In a domestic environment, this product might cause radio interference in which case the user might be required to take adequate measures

**Exposure to Radio Frequency Radiation:** This MikroTik equipment complies with the FCC, IC, and European Union radiation exposure limits set forth for an uncontrolled environment. This MikroTik device should be installed and operated no closer than 20 centimeters from your body, occupational user, or the general public.

## Quickstart

- Make sure your ISP allows hardware change and will issue an automatic IP address;
- Open the bottom lid;
- Connect the device to the included PoE injector with an Ethernet cable to the *"data+power"* end;
- Connect the data end of the PoE injector to the computer;
- Connect the power adapter to the PoE injector;
- Navigate to the network connections section on your computer and locate the wireless network named "*MikroTik-...*". Proceed to connect to it (check the wireless passwords on the sticker);
- Configuration should be made through a wireless network with a mobile application, or you can use the **WinBox** configuration tool https://mt.lv/winbox Download and open **WinBox**, and choose the **Neighbors** tab to find the device;
- Select the MAC address. The username is "**admin**" and there is no password (or, for some models, check user and wireless passwords on the sticker);
- For a manual update of the device, visit mikrotik.com, select your model, and locate the required packages in the "Downloads" section;
- Upload downloaded packages to the **WinBox** **Files** menu and reboot the device. By upgrading your RouterOS software to the latest version, you can ensure optimal performance, stability, and security updates;
- In the **QuickSet** menu set up the following: Choose your country, to apply country regulation settings;
- Set up your wireless network password in the left field;
- Set up your router password in the bottom field.

## Mounting

The device can be mounted on a wall, on a ceiling or on a pole, or placed in the MikroTik holder that comes with the package. The package includes a drill hole template with instructions, to help you with the Ethernet cable installation and attachment to a ceiling or a wall. The package also includes a steel bracket to put on the other side of a dropdown ceiling tile and two screws and wall anchors. The Unit can be attached to the pole using zip ties or steel clamp.
A security screw prevents the bottom lid from opening. One Torx T20 security screw is included for optional use, together with an L-shaped wrench. Detailed instructions for replacing the screw are in the package.

Install and use this device with a minimum distance of 31 cm between the radiator and your body.

**Mounting on the mast or pole:**

![RBFTC11 pole mounting diagram with numbered steps 1 to 6 for bracket, clamps and lid](../img/worddavfeab95dc2851e833db4e23ae758a6c1d.webp)

**Use electrical tape to increase friction between the materials.**

- Mount plastic tie straps to steel brackets guiding them through holes.
- Mount bracket to the device.
- Secure them with a screw.
- Mount and align the device on the pole or mast.
- Guide Ethernet cable through the opening and connect to the Ethernet port.
- Close bottom latch and secure with a screw.
- It's recommended to secure the Ethernet cable to the pole using zip ties, with a distance from the device of approximately 30 cm.

![wAP 60G wall mounting diagram with numbered steps 1 to 8 for bracket, screws, cable and lid](../img/worddav69823f128bad2ec6044a62c61dae8828.webp)

**Mounting unit on the wall:**

- Use included a template to mark spots for drilling holes. And if needed for Ethernet cable. Align accordingly, it will depend on how the device will be mounted finally.
- Insert dowels if needed, depends on wall structure and material.
- Place included a steel bracket on the wall.
- Use screws to secure it in the place.
- Extend your Ethernet cable through the opening and connect to the Ethernet port.
- Mount the device on the steel bracket
- Secure it in place with the screw.
- Close bottom latch.

## Mounting on the ceiling

![wAP 60G ceiling mounting diagram with numbered steps for the bracket and screws](../img/worddave5c1e23fd8f38eb305de915ea3609bb1.webp)

A Special bracket is included in the package to mount on the drop ceiling. As it consists of two parts, to be attached on both sides of the ceiling tile.

- Use the template to mark spots for holes.
- Place both mounting brackets on the spot.
- Secure them together using screws.
- Continue assembling in the same manner if mounting on the wall.

- Extend your Ethernet cable through the opening and connect to the Ethernet port.
- Mount the device on the steel bracket.
- Secure it in place with the screw.
- Close bottom latch.

## Bottom Lid

- The bottom lid is secured in place with the captive screw.
- Use the Philips PH2 screwdriver to unscrew it, but do not remove the screw completely.

![Bottom lid of the device with the retaining screw](../img/worddavf3ba5d4939382b486ea7200abd8d23a2.webp)

- Pull the cover in the opposite direction from the device to remove it.

![wAP ac with a red arrow showing the bottom lid sliding off the case](../img/image2020-8-13_9-41-51.webp)

- Reassemble.

## Powering

The device accepts power from the power jack or from the Ethernet port, both provided in the package:

- Direct-input power jack (5.5 mm outside and 2 mm inside, female, pin positive plug) accepts 12-57 V ⎓ DC;
- Ethernet port accepts 802.3af/at PoE 18-57 V ⎓ DC.

The power consumption under maximum load can reach 9 W. Please attach ground (earth) wire to the screw under the bottom lid.

### Connecting to a PoE Adapter

- Connect the Ethernet cable from the device to the PoE+DATA port of the PoE adapter;
- Connect an Ethernet cable from your local network (LAN) to the PoE adapter;
- Connect the power cord to the adapter, and then plug the power cord into a power outlet.
The grounding screw is located under the bottom lid:

![wAP ac grounding screw and washer above the grounding point under the bottom lid](../img/image2020-8-13_9-40-12.webp)

## Extension slots and ports

- 2 individual 10/100/1000 Gigabit Ethernet ports, supporting automatic cross/straight cable correction (Auto MDI/X), so you can use either straight or cross-over cables for connecting to other network devices.

## Configuration

Select the "Check for updates" button and update RouterOS to the latest version to ensure the best performance and stability.

- Internet connection configuration https://mt.lv/configuration;
- Upgrade options for the RouterOS software https://mt.lv/upgrade;
RouterOS includes many configuration options in addition to what is described in this document. We suggest visiting the RouterOS documentation page to get yourself accustomed to the possibilities: https://mt.lv/help In case IP connection is not available, the WinBox tool (https://mt.lv/winbox) can be used to connect to the MAC address of the device from the LAN side (all access is blocked from the internet port by default). It is possible to boot the device from a network, for reinstalling RouterOS using the Netinstall utility for recovery purposes. This can be done from the first Ethernet port.

## Buttons and jumpers

The reset button has three functions:

- Hold this button during boot time until the green LED light starts flashing, release the button to reset RouterOS configuration.
- Keep holding the reset button until the LED turns solid, then release it to enable CAP mode. The device will then start searching for a CAPsMAN server.
- To reinstall RouterOS using the [Netinstall](../../docs/tags/netinstall/) utility, enter the device into BOOTP mode. Two booter options are available: the **Regular Booter** and the **Backup Booter**. It is recommended to verify both options in case one does not work.
  - **Regular Booter:** To enter etherboot mode, press the **Reset** button after powering on the device and waiting 1–2 seconds.
  - **Backup Booter:** Power off the device. Press and hold the **Reset** button, then power on the device. Wait for the **LED** sequence (blinking → steady → off), then release the button. The device will boot into **BOOTP** mode, ready for RouterOS reinstallation with **Netinstall**. Depending on the model, this may be indicated by the **USR, USER, System**, or **ACT** LED, or by the SFP port LED.

Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | wAPG-5HaxD2HaxD |
| **Architecture** | ARM 32bit |
| **CPU** | IPQ-5010, 2 cores, 800 MHz |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 256 MB |
| **Storage** | 128 MB NAND |
| **MTBF** | Approximately 100'000 hours at 25 °C |
| **Wi-Fi speed** | AX3000 |
| **Wireless 2.4 GHz** | 802.11b/g/n/ax, 2x2, 6.9 dBi, Wi-Fi 6, 574 Mbit/s |
| **Wireless 5 GHz** | 802.11a/n/ac/ax, 2x2, 7 dBi, Wi-Fi 6, 2400 Mbit/s |
| **Ethernet** | 2 × 1G |
| **DC inputs** | 2 (DC jack, PoE-IN) |
| **DC jack input voltage** | 12-57 V |
| **PoE in** | 802.3af/at |
| **PoE in voltage** | 18-57 V |
| **Max power consumption** | 9 W |
| **Max power consumption without attachments** | 9 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +70 °C |
| **IP rating** | IP54 |
| **CPU temperature monitor** | Yes |
| **PCB temperature monitor** | Yes |
| **Voltage monitor** | Yes |
| **Certification** | CE, FCC, IC, EAC, ROHS |

For more information about this product, specifications and pictures please visit our web page: https://mikrotik.com/product/wap_ax

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## MikroTik mobile app

Use the MikroTik smartphone app to configure your router in the field, or to apply the most basic initial settings for your MikroTik home access point.

![QR code for the MikroTik mobile app](../img/worddav90b536202301fa410028bd0e2ac949b9.badge.webp)

- Scan the QR code and choose your preferred OS.
- Install and open the application.
- Select **Connect** to establish a connection to your device through a wireless network. Check the wireless passwords on the sticker.
- The username is "**admin**" and there is no password (or, for some models, check user and wireless passwords on the sticker).
- Choose Quick Setup and the application will guide you through all basic configuration settings in a couple of easy steps.
- An advanced menu is available to fully configure all necessary settings.

## Accessories

The package includes the following accessories that come with the device:

![wAP ax accessories: power adapter, Gigabit PoE injector, desktop stand, K-52 fastening set, ceiling mount bracket, wAP mount, hose clamp](./img/image-2024-11-1_14-34-20.webp)
