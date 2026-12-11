# hAP be³ Media

> User manual for the MikroTik hAP be³ Media (MA53UG+HbeH): first-time setup, powering, ports, configuration, buttons, specifications and safety. The hAP be³ Media is a Wi-Fi 7 router, access point and media hub in one...

![hAP be³ Media](./img/hap_be3_media.webp)

## [hAP be³ Media](https://mikrotik.com/product/hap_be3_media) (MA53UG+HbeH)

The hAP be³ Media is a Wi-Fi 7 router, access point and media hub in one device. It has triple-band 2x2 MIMO radios (2.4, 5 and 6 GHz), five 2.5 Gigabit Ethernet ports, a quad-core ARM CPU, 2 GB of RAM and 512 MB of NAND storage, a Bluetooth 5.4 radio with Thread support, three USB ports and a microSD card slot. See the [hAP be³ Media product page](https://mikrotik.com/product/hap_be3_media) for full specifications and brochures.

### Wi-Fi 7 with a 6 GHz band

The three radios run the 802.11be standard with Multi-Link Operation (MLO) in AP mode. The 6 GHz radio has the widest clean spectrum, which leaves the 2.4 and 5 GHz bands free for legacy clients and the devices farthest from the access point. Antenna gain is 4 dBi on 2.4 GHz, 7.5 dBi on 5 GHz and 8 dBi on 6 GHz.

### Storage and USB

With three USB ports (one USB-C and two USB type-A) and a microSD card slot, the device can carry local storage for backups and media, or run container workloads that need persistent data. The 512 MB of NAND holds RouterOS and its packages.

### Containers and Thread

The quad-core ARM64 CPU and 2 GB of RAM are sized for containers, and WinBox includes a setup page that enables the container apps you select. The built-in Thread radio covers Matter and other smart-home automation that keeps data local.

## Powering

- Number of DC inputs: 2 (DC jack, PoE-IN).
- PoE-in input Voltage: 24-57 V.
- DC jack input Voltage: 24-57 V.
- Power adapter nominal voltage 24 V.
- Power adapter nominal current 1.5 A.
- Max power consumption (without attachments) 20 W.
- Max power consumption 29 W.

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

For a step-by-step guide to the default configuration and setting up your own Wi-Fi network, see [First steps with the hAP be³ Media](/docs/wireless/wifi/first-steps-hap-be3-media).

For recovery, the firmware can be reinstalled over the network using the Reset button.

## Extension slots and ports

- 5 2.5 Gigabit Ethernet ports, supporting automatic cross/straight cable correction (Auto MDI/X), so you can use either straight or cross-over cables for connecting to other network devices.
- Three USB ports: one USB-C and two USB type-A.
- One microSD card slot.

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
| Product code | MA53UG+HbeH |
| Architecture | ARM 64bit |
| CPU | IPQ-5322 |
| CPU core count | 4 |
| CPU threads count | 4 |
| CPU nominal frequency | Up to 1.5 GHz (auto) |
| Switch chip model | QCA8386 |
| RAM | 2 GB |
| Storage | 512 MB NAND |
| 2.5G Ethernet | 5 |
| USB ports | 3 × USB 3.0 Type-A (max 1.5 A) |
| Wireless 2.4 GHz | 688 Mbit/s, 2 chains, 802.11b/g/n/ax/be, 4 dBi, IPQ-5322, Wi-Fi 7 |
| Wireless 5 GHz | 2882 Mbit/s, 2 chains, 802.11a/n/ac/ax/be, 7.5 dBi, QCM-8083, Wi-Fi 7 |
| Wireless 6 GHz | 5764 Mbit/s, 2 chains, 802.11ax/be, 8 dBi, QXM-8086, Wi-Fi 7 |
| Wi-Fi speed | BE9300 |
| Bluetooth | 5.4 |
| Operating system | RouterOS, license 6 |
| Operating temperature | -30 °C to +50 °C |
| Cooling type | Passive |
| DC inputs | 2 (DC jack, PoE-in) |
| DC jack input voltage | 24–57 V |
| PoE in | 802.3af/at |
| PoE in voltage | 24–57 V |
| Max power consumption | 29 W |
| Max power consumption without attachments | 20 W |
| Certification | CE, FCC, IC, EAC, RoHS |
| IP rating | IP20 |
| CPU temperature monitor | Yes |

For more information about this product, specifications and pictures please visit our web page: https://mikrotik.com/product/hap_be3_media

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in **`/system resource`**. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.
