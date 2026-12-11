# hAP ax lite LTE6

> User manual for the MikroTik hAP ax lite LTE6 (L41G-2axD&FG621-EA): first-time setup, powering, configuration, buttons, specifications and safety warnings. A budget-friendly Wi-Fi 6 access point with a built-in LTE...

![hAP ax lite LTE6](./img/api_l41g-2axd.jpg)

## [hAP ax lite LTE6](https://mikrotik.com/product/hap_ax_lite_lte6) (L41G-2axD&FG621-EA)

A budget-friendly Wi-Fi 6 access point with a built-in LTE modem for locations where a wired uplink is not available. The device pairs a dual-band 802.11ax radio with an FG621-EA modem and offers four Gigabit Ethernet ports. See the [hAP ax lite LTE6 product page](https://mikrotik.com/product/hap_ax_lite_lte6) for full specifications and brochures.

## Safety Warnings

- Before you work on any MikroTik equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents. The installer should be familiar with network structures, terms, and concepts.
- Use only the power supply and accessories approved by the manufacturer, which can be found in the original packaging of this product.
- This equipment is to be installed by trained and qualified personnel, as per these installation instructions. The installer is responsible for making sure, that the Installation of the equipment is compliant with local and national electrical codes. Do not attempt to disassemble, repair, or modify the device.
- This product is intended to be installed indoors. Keep this product away from water, fire, humidity, or hot environments.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Please use this product with care and operate at your own risk!
- In the case of device failure, please disconnect it from power. The fastest way to do so is by unplugging the power adapter from the power outlet.
- The adapter shall be installed near the equipment and shall be easily accessible.

**Exposure to Radio Frequency Radiation:** This MikroTik equipment complies with the European Union radiation exposure limits set forth for an uncontrolled environment. This MikroTik device should be installed and operated no closer than 20 centimeters from your body, occupational user, or the general public.

## Quickstart

- Ensure your Internet Service Provider (ISP) allows hardware changes and automatically assigns an IP address;
- Connect your computer to one of the Ethernet ports;
- Configure your computer to obtain its IP address automatically through DHCP;
- Insert a micro SIM card into the slot, contacts facing down;

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](./img/sim_card.badge.webp)

- The IMEI number can be found on the case and packaging labels;
- Connect the power adapter to the DC jack;
- Connect to the device through any of the ports, or the wireless network "MikroTik-..." (ensure to check the wireless passwords on the sticker);
- Establish a connection using a mobile application. Alternatively, use WebFig in a web browser or the "WinBox" configuration tool at https://mt.lv/winbox. **Multiple configuration methods are available to ensure accessibility;**
- Start configuration within the chosen tool, using the default IP address `192.168.88.1`. If the IP address is unavailable, use WinBox and choose the "Neighbors" tab to find the device;
- Proceed to connect using the MAC address. The username is "admin", and there is no password (or, for some models, check user and wireless passwords on the sticker);
- Select the "Check for updates" button and update RouterOS to the latest version. Must have a valid SIM card inserted;
- For a manual update of the device, visit mikrotik.com, select your model, and locate the required packages in the "Downloads" section;
- Upload downloaded packages to the WebFig or WinBox "Files" menu and reboot the device. By upgrading your RouterOS software to the latest version, you can ensure optimal performance, stability, and security updates;
- In the "QuickSet" menu set up the following: Choose your country, to apply country regulation settings;
- Set up your wireless network password in the left field;
- Set up your router password in the bottom field.

## MikroTik mobile app

Use the MikroTik smartphone app to configure your router in the field, or to apply the most basic initial settings for your MikroTik home access point.

![QR code for the MikroTik mobile app](../img/worddav90b536202301fa410028bd0e2ac949b9.badge.webp)

- Scan the QR code and choose your preferred OS.
- Install and open the application.
- By default, the IP address and username will be already entered.
- Select **Connect** to establish a connection to your device through a wireless network.
- Choose Quick Setup and the application will guide you through all basic configuration settings in a couple of easy steps.
- An advanced menu is available to fully configure all necessary settings.

## Powering

The device accepts power in the following ways:

- USB type C accepts 5 V DC⎓.
The power consumption under maximum load can reach 12 W.

## Configuration

Once logged in, select the "Check for updates" button in the QuickSet menu. Updating RouterOS to the latest version gives the best performance and stability.

For wireless models, make sure you have selected the country where the device will be used, to conform to local regulations.

RouterOS includes many configuration options in addition to what is described in this document. See the [RouterOS documentation](https://mt.lv/help) for an overview. If an IP connection is not available, use the **WinBox** tool (https://mt.lv/winbox) to connect to the MAC address of the device from the LAN side. All access from the Internet port is blocked by default.

For recovery, boot the device from the network, see [Buttons and jumpers](#buttons-and-jumpers).

## Buttons and jumpers

The reset button has three functions:

- Hold this button during boot time until the green LED light starts flashing, release the button to reset RouterOS configuration.
- Keep holding the reset button until the LED turns solid, then release it to enable CAP mode. The device will then start searching for a CAPsMAN server.
- To reinstall RouterOS using the [Netinstall](../../docs/getting-started/installation-and-upgrade/netinstall/) utility, enter the device into BOOTP mode. Two booter options are available: the **Regular Booter** and the **Backup Booter**. It is recommended to verify both options in case one does not work.
  - **Regular Booter:** To enter etherboot mode, press the **Reset** button after powering on the device and waiting 1–2 seconds.
  - **Backup Booter:** Power off the device. Press and hold the **Reset** button, then power on the device. Wait for the **LED** sequence (blinking → steady → off), then release the button. The device will boot into **BOOTP** mode, ready for RouterOS reinstallation with **Netinstall**. Depending on the model, this may be indicated by the **USR, USER, System**, or **ACT** LED, or by the SFP port LED.

Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | L41G-2axD&FG621-EA |
| **Architecture** | ARM 32bit |
| **CPU** | IPQ-5010, 2 cores, 800 MHz |
| **Switch chip model** | MT7531BE |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 256 MB |
| **Storage** | 128 MB NAND |
| **MTBF** | Approximately 100'000 hours at 25 °C |
| **Wi-Fi speed** | AX600 |
| **Wireless 2.4 GHz** | 802.11b/g/n/ax, 2x2, 4.3 dBi, Wi-Fi 6, 574 Mbit/s |
| **LTE category** | LTE Cat6 (300 Mbit/s downlink, 50 Mbit/s uplink) |
| **LTE FDD bands** | 1 (2100 MHz), 3 (1800 MHz), 5 (850 MHz), 7 (2600 MHz), 8 (900 MHz), 20 (800 MHz), 28 (700 MHz) |
| **LTE TDD bands** | 38 (2600 MHz), 40 (2300 MHz), 41 (2500 MHz) |
| **3G category** | R8 (42.2 Mbit/s downlink, 11.2 Mbit/s uplink) |
| **3G bands** | 1 (2100 MHz), 3 (1800 MHz), 5 (850 MHz), 8 (900 MHz) |
| **SIM slots** | 1 (micro SIM) |
| **Ethernet** | 4 × 1G |
| **DC inputs** | 1 (USB-C) |
| **USB-C input voltage** | 5 V |
| **Max power consumption** | 12 W |
| **Max power consumption without attachments** | 12 W |
| **Cooling type** | Passive |
| **Operating temperature** | 0 °C to +60 °C |
| **IP rating** | IP20 |
| **Mode button** | Yes |
| **Certification** | CE, EAC, ROHS |

For more information about this product, specifications and pictures please visit our web page: https://mikrotik.com/product/hap_ax_lite_lte6

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.
