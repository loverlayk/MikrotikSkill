# hAP ax S

> User manual for the MikroTik hAP ax S (E62iUGS-2axD5axT): first-time setup, powering, ports, configuration, buttons, specifications and safety warnings. A dual-band Wi-Fi 6 access point with a triple-chain 5 GHz...

![hAP ax S](./img/api_e62iugs-2axd5axt.jpg)

## [hAP ax S](https://mikrotik.com/product/hap_ax_s) (E62iUGS-2axD5axT)

A dual-band Wi-Fi 6 access point with a triple-chain 5 GHz radio and a 2.5 Gigabit SFP port. It has five Gigabit Ethernet ports, PoE-in on Ether1 and PoE-out on Ether5, a standard DC jack and a USB port. The case can be mounted on a wall. See the [hAP ax S product page](https://mikrotik.com/product/hap_ax_s) for full specifications and brochures.

## Safety Warnings

- Before you work on any equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents.
- Ultimate disposal of this product should be handled according to all national laws and regulations.
- The Installation of the equipment must comply with local and national electrical codes.
- This unit is intended to be installed in the rackmount. Please read the mounting instructions carefully before beginning installation. Failure to use the correct hardware or to follow the correct procedures could result in a hazardous situation to people and damage to the system.
- This product is intended to be installed indoors. Keep this product away from water, fire, humidity, or hot environments.
- Use only the power supply and accessories approved by the manufacturer, which can be found in the original packaging of this product.
- Read the installation instructions before connecting the system to the power source.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Please use this product with care and operate at your own risk!
- In the case of device failure, please disconnect it from power. The fastest way to do so is by unplugging the power plug from the power outlet.
- It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed.

**Exposure to Radio Frequency Radiation:** This MikroTik equipment complies with the FCC, IC, and European Union radiation exposure limits set forth for an uncontrolled environment. This MikroTik device should be installed and operated no closer than 20 centimeters from your body, occupational user, or the general public.

## Powering

The device accepts power from a DC jack or from the first Ethernet port:

- PoE-in: passive PoE on Ether1, 18-28 V.
- DC jack: 12-28 V.
- PoE-out: passive PoE on Ether5, up to 0.6 A and 16.8 W in total.

The package includes a 24 V, 1.5 A power adapter. The maximum power consumption without attachments is 11 W, and 34 W with attachments.

## Quickstart

- Ensure your Internet Service Provider (ISP) allows hardware changes and automatically assigns an IP address;
- Connect the ISP cable to the Ethernet1 port;
- Connect the device to the power source;
- Connect to the device through any of the ports, excluding Ethernet1, or the wireless network "MikroTik-..." (ensure to check the wireless passwords on the sticker);
- Establish a connection using a mobile application. Alternatively, use WebFig in a web browser or the "WinBox" configuration tool at https://mt.lv/winbox. **Multiple configuration methods are available to ensure accessibility;**
- Start configuration within the chosen tool, using the default IP address 192.168.88.1. If the IP address is unavailable, use WinBox and choose the "Neighbors" tab to find the device;
- Proceed to connect using the MAC address. The username is "admin", and there is no password (or, for some models, check user and wireless passwords on the sticker);
- Select the "Check for updates" button and update RouterOS to the latest version;
- For a manual update of the device, visit mikrotik.com, select your model, and locate the required packages in the "Downloads" section;
- Upload downloaded packages to the WebFig or WinBox "Files" menu and reboot the device;
- By upgrading your RouterOS software to the latest version, you can ensure optimal performance, stability, and security updates;
- In the "QuickSet" menu set up the following: Choose your country, to apply country regulation settings;
- Set up your wireless network password in the left field;
- Set up your router password in the bottom field.

## Configuration

The device comes preconfigured as a router. The WAN port (Ethernet1) is protected by a firewall and runs a DHCP client, while all other Ethernet ports and the wireless interface are part of the LAN bridge.

To set up the device, connect the ISP cable to Ethernet1 and plug the unit into a power source. Access the device through any Ethernet port except Ethernet1, or join the default Wi-Fi network named "MikroTik-...". The Wi-Fi password is printed on the sticker on the device.

You can connect with the mobile app, WebFig in a web browser or the **WinBox** tool from https://mt.lv/winbox. Configure the device with the default IP address `192.168.88.1`. If that address is unreachable, open **WinBox**, select the "**Neighbors**" tab and find the device.

For recovery, reinstall the firmware over the network with the reset button. See the [RouterOS documentation](https://mt.lv/help) for the full configuration reference.

## Extension slots and ports

- 5 individual 10/100/1000 Gigabit Ethernet ports, supporting automatic cross/straight cable correction (Auto MDI/X), so you can use either straight or cross-over cables for connecting to other network devices.
- One 2.5 Gigabit SFP port.
- One USB type-A port.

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
| Product code | E62iUGS-2axD5axT |
| Architecture | ARM 32bit |
| CPU | EN7562CT, Dual-Core, 950 MHz |
| CPU core count | 2 |
| CPU threads count | 2 |
| Switch chip model | EN7523 |
| Operating system | RouterOS, license 4 |
| RAM | 512 MB |
| Storage | 128 MB NAND |
| Operating temperature | -40 °C to +70 °C |
| Wireless 2.4 GHz Max Data Rate | 574 Mbit/s |
| Wireless 2.4 GHz Number of Chains | 2 |
| Wireless 2.4 GHz Standards | 802.11b/g/n/ax |
| Antenna Gain (2.4 GHz) | 5.5 dBi |
| Wireless 2.4 GHz Chip Model | MT7916 |
| Wireless 2.4 GHz Generation | Wi-Fi 6 |
| Wireless 5 GHz Max Data Rate | 2400 Mbit/s |
| Wireless 5 GHz Number of Chains | 3 |
| Wireless 5 GHz Standards | 802.11a/n/ac/ax |
| Antenna Gain (5 GHz) | 6.5 dBi |
| Wireless 5 GHz Chip Model | MT7976 |
| Wireless 5 GHz Generation | Wi-Fi 6 |
| Wi-Fi speed | AX3000 |
| Ethernet | 5 |
| PoE-out | 1 (Ether5) |
| SFP port | 1 × SFP (2.5G supported) |
| USB ports | 1 × USB Type-A |
| USB power reset | Yes |
| Max USB current | 1 A |
| DC inputs | 2 (DC jack, PoE-IN) |
| DC jack input voltage | 12–28 V |
| PoE in | Passive PoE |
| PoE in voltage | 18–28 V |
| PoE-out ports | Ether5 (Passive PoE) |
| PoE-out max current | 0.6 A |
| PoE-out total power | 16.8 W |
| Max power consumption | 34 W |
| Max power consumption without attachments | 11 W |
| IP rating | IP20 |
| Other | CPU temperature monitor |

For more information about this product, specifications and pictures please visit our web page: https://mikrotik.com/product/hap_ax_s

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.
