# FTC21

> User manual for the MikroTik FTC21: first-time setup, powering, ports, mounting, LEDs, configuration, reset button, accessories, specifications and safety warnings. A weatherproof IP55 Fiber-to-Copper converter with...

![FTC21](./img/api_ftc21.jpg)

## [FTC21](https://mikrotik.com/product/ftc21)

A weatherproof IP55 Fiber-to-Copper converter with management features for fiber and Ethernet setups. It runs a full version of SwOS Lite and offers interface monitoring, VLAN support, SNMP reporting, basic traffic shaping, and packet filtering with access control lists. See the [FTC21 product page](https://mikrotik.com/product/ftc21) for full specifications and brochures.

## Safety Warnings

- Before you work on any MikroTik equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents. The installer should be familiar with network structures, terms, and concepts.
- Use only accessories approved by the manufacturer, and which can be found in the original packaging of this product.
- This equipment is to be installed by trained and qualified personnel, as per these installation instructions. The installer is responsible for making sure, that the Installation of the equipment is compliant with local and national electrical codes. Do not attempt to disassemble, repair, or modify the device.
- This product is intended to be mounted indoor or outdoors on a pole. Please read the mounting instructions carefully before beginning installation. Failure to use the correct hardware and configuration or to follow the correct procedures could result in a hazardous situation for people and damage to the system.
- We highly recommend to use AC/DC power supply only for indoor use cases.
- The socket-outlet shall be installed near the equipment and shall be easily accessible.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Please use this product with care and operate at your own risk!
- In the case of device failure, please disconnect it from power. The fastest way to do so is by unplugging the power adapter from the power outlet.

## Quickstart

- Use a screwdriver to unscrew the central screw and remove the plastic cover;
- Underneath the cover, there are Ethernet and SFP ports;
- Set your IP for PC to `192.168.88.2/24`;
- Connect your devices;
- Choose your powering solution, see the [Powering](#powering) section;
- Open `http://192.168.88.1` in a web browser to start configuration. The username is "**admin**" and there is no password by default;
- Download the latest SwOS Lite software version from https://mikrotik.com/download;
- Upload the file in the "**Upgrade**" tab of the web browser, the device reboots after the upgrade;
- Set up your password to secure the device;
- If needed, the device can be mounted on a pole or on a wall;
- The screws with dowels are included in the package.

## Mounting

The device can be mounted in several ways: on a wall, pole, or mast using a specially designed MikroTik holder that comes with the package. The unit can be attached to the pole using zip ties or a steel clamp (not included).
To prevent the bottom lid from opening, use the included M4x14 PH2 security screw.
The IP rating for this device is IP55.
When mounting outdoors, ensure that any cable openings are directed downwards. Use Cat5/6 cable and connect the case grounding properly.

### Mounting on the mast or pole

![FTC11XG pole mounting: bracket attached to the pole, then the device slid onto it](../img/image-2024-5-24_12-13-23.webp)

![FTC11XG pole mounting: sliding the device down onto the bracket and locking it](../img/image-2024-5-24_12-10-15.webp)

- Mount the included bracket to the pole or mast using a steel hose clamp (not included), guiding it through the hole;
- Mount and align the device on the previously installed bracket;
- Unscrew the bottom lid screw and open the lid;
- Guide the cables through the opening and connect them to the appropriate ports;
- Close the bottom lid and secure it with a screw.

It is recommended to secure the Ethernet cable to the pole with zip ties, approximately 30 cm from the device.

### Mounting unit on the wall

![FTC11XG wall mounting: bracket fixed with screws, then the device slid onto it](../img/image-2024-5-24_12-2-14.webp)

![FTC11XG pole mounting: sliding the device down onto the bracket and locking it](../img/image-2024-5-24_12-10-15.webp)

- Place the bracket at the location where you plan to install the device and mark the spots for drilling holes and, if needed, for cables. Align accordingly, depending on the final mounting position of the device;
- Drill the holes;
- Insert the included dowels if needed, depending on the wall structure and material;
- Screw the included bracket onto the wall or ceiling;
- Mount and align the device on the previously installed bracket;
- Unscrew the bottom lid screw and open the lid;
- Guide the cables through the opening and connect them to the appropriate ports;
- Close the bottom lid and secure it with a screw.

Avoid mounting the device on a low ground spot, as you will not be able to attach and close the bottom latch.

## Bottom Lid

- The bottom lid is secured in place with the screw;
- Use the Philips PH2 screwdriver to unscrew it.

![Bottom of the device with the lid screw, tightening torque 0.3 N-m](../img/image-2024-5-24_12-16-1.webp)

- Pull the lid in the opposite direction from the device to remove it.

![Device lid sliding off with arrows showing the direction](../img/image-2024-5-24_12-16-18.webp)

- Reassemble.

![Reassembled device with arrows showing the lid position](../img/image-2024-5-24_12-16-39.webp)

## Powering

The device accepts power from the power jack or from the Ethernet port:

- Direct-input power jack (5.5 mm outside and 2 mm inside, female, pin positive plug) accepts 24-57 V DC;
- Ethernet1 port accepts 802.3af/at PoE.

The maximum power consumption without attachments is 3 W, and under maximum load it can reach 4 W.

### Connecting to a PoE Adapter

- Connect the Ethernet cable from the device to the **PoE + DATA** port of the PoE adapter;
- Connect an Ethernet cable from your local network (LAN) to the PoE adapter;
- Connect the power cord to the adapter, and then plug the power cord into a power outlet.

The product should be properly grounded.

## Configuration

The uplink is a configurable parameter and can be set to any port. The remaining ports become isolated. By default, Ether1 is the uplink, and the Ether2 and SFP ports are isolated.

![FTC21 block diagram: Eth1 uplink with PoE in, isolated Eth2 and SFP, Marvell 88E6341 switch chip, DC jack](./img/image-2026-4-15_15-29-25.webp)

Configure the device through the SwOS Lite web interface at `http://192.168.88.1`. The username is "**admin**" and there is no password by default.

RouterOS is not supported on this device.

## Extension slots and ports

- Two 10/100/1000 Ethernet ports, supporting automatic cross/straight cable correction (Auto MDI/X). Either straight or crossover cable can be used for connecting to other network devices;
- One 1G/2.5G SFP port.

## Reset button and backup firmware

The FTC21 has a built-in backup SwOS Lite firmware that can be loaded in case the standard firmware breaks or an upgrade fails:

- Holding the reset button for a few seconds while the device is powered and booting resets the configuration and loads the backup firmware. The reset button is located under the bottom lid;
- After loading the backup firmware, connect to `192.168.88.1` (or an address leased from a DHCP server) in a web browser and install the new SwOS Lite firmware.

## LED indicators

This device features LED indicators, including the PWR LED (Power), ETH1 activity (green), PoE-in (orange), ETH2 activity (green), and SFP activity LEDs.

## Accessories

The package includes the following accessories:

- K-81 fastening set;
- Gigabit PoE injector;
- 48 V 0.95 A power adapter.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | FTC21 |
| **Switch chip model** | 88E6341 |
| **Operating system** | SwOS Lite |
| **10/100/1000 Ethernet ports** | 2 |
| **SFP ports** | 1 (2.5G supported) |
| **Number of DC inputs** | 2 (DC jack, PoE-in) |
| **DC jack input voltage** | 24-57 V |
| **PoE-in** | 802.3af/at |
| **PoE-in input voltage** | 24-57 V |
| **Max power consumption** | 4 W |
| **Max power consumption without attachments** | 3 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +70 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP55 |

For more information about this product, specification and pictures please visit our web page: https://mikrotik.com/product/ftc21

## Operating system support

The device runs SwOS Lite. The factory-installed version is listed in the SwOS Lite web interface. Other operating systems are not supported.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.
