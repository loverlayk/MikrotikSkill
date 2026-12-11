# hAP be lite

> User manual for the MikroTik hAP be lite (A42G-HbeP): first-time setup, powering, ports, configuration, buttons, specifications and safety. The hAP be lite is a compact Wi-Fi 7 router and access point powered over USB-C.

![hAP be lite](./img/api_a42g-hbep.jpg)

## [hAP be lite](https://mikrotik.com/product/hap_be_lite) (A42G-HbeP)

The hAP be lite is a compact Wi-Fi 7 router and access point powered over USB-C. It has dual-band 802.11be radios (2.4 GHz dual-chain, 5 GHz triple-chain), Wi-Fi 7 Multi-Link Operation, three Gigabit Ethernet ports, one 2.5 Gigabit Ethernet port, a dual-core ARM CPU at 950 MHz and 512 MB of RAM. See the [hAP be lite product page](https://mikrotik.com/product/hap_be_lite) for full specifications and brochures.

### Wi-Fi 7 in crowded airspace

The dual-band radios run 802.11be with MLO for BE3600-class throughput. The triple-chain 5 GHz radio adds wireless capacity where most modern clients work, and the 2.5 Gigabit Ethernet port suits a fast uplink, a NAS or a workstation. Power comes from a 5 V USB-C supply and the device draws up to 12 W.

### RouterOS and CAPsMAN

RouterOS supplies VLANs, VPNs, traffic shaping, firewall rules and scripting on this hardware, and CAPsMAN manages several MikroTik access points from one interface.

## Powering

- Number of DC inputs: 1 (USB-C).
- USB C input Voltage: 5 V.
- Max power consumption 12 W.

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

For recovery, the firmware can be reinstalled over the network using the Reset button.

## Extension slots and ports

- 3 individual 10/100/1000 Gigabit Ethernet ports, supporting automatic cross/straight cable correction (Auto MDI/X), so you can use either straight or cross-over cables for connecting to other network devices.
- One 2.5 Gigabit Ethernet port.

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
| Product code | A42G-HbeP |
| Architecture | ARM 32bit |
| CPU | AN7563PT |
| CPU core count | 2 |
| CPU threads count | 2 |
| CPU nominal frequency | 950 MHz |
| Switch chip model | AN7563PT |
| RAM | 512 MB |
| Storage | 128 MB NAND |
| 2.5G Ethernet | 1 |
| Ethernet | 3 |
| Wireless 2.4 GHz | 688 Mbit/s, 2 chains, 802.11b/g/n/ax/be, 4.4 dBi, MT7991, Wi-Fi 7 |
| Wireless 5 GHz | 2882 Mbit/s, 3 chains, 802.11a/n/ac/ax/be, 7 dBi, MT7991, Wi-Fi 7 |
| Wi-Fi speed | BE3600 |
| Operating system | RouterOS, license 4 |
| Operating temperature | -40 °C to +50 °C |
| Cooling type | Passive |
| DC inputs | 1 (USB-C) |
| DC jack input voltage | 5 V |
| Max power consumption | 12 W |
| Certification | CE, FCC, IC, EAC, RoHS |
| IP rating | IP20 |
| CPU temperature monitor | Yes |

For more information about this product, specifications and pictures please visit our web page: https://mikrotik.com/product/hap_be_lite

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in **`/system resource`**. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.
