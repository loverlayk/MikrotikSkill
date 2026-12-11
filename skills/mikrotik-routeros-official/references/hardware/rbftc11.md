# RBFTC11

> User manual for the MikroTik RBFTC11: first-time setup, powering, ports, mounting, LEDs, accessories, specifications and safety warnings. A simple Fiber to Copper converter.

![RBFTC11](./img/api_rbftc11.jpg)

## [RBFTC11](https://mikrotik.com/product/RBFTC11)

A simple Fiber to Copper converter. Unlike many other media converters on the market, it has an outdoor waterproof case with a lock screw, and its mounting bracket can be attached and locked with a screw from inside the case. It has 12-57 V PoE with 802.3af/at support (with an unshielded cross cable), and works only with Gigabit SFP connections. See the [RBFTC11 product page](https://mikrotik.com/product/RBFTC11) for full specifications and brochures.

## Safety Warnings

- Before you work on any MikroTik equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents. The installer should be familiar with network structures, terms, and concepts.
- Use only accessories approved by the manufacturer, and which can be found in the original packaging of this product.
- This equipment is to be installed by trained and qualified personnel, as per these installation instructions. The installer is responsible for making sure, that the Installation of the equipment is compliant with local and national electrical codes. Do not attempt to disassemble, repair, or modify the device.
- This product is intended to be mounted outdoors on a pole. Please read the mounting instructions carefully before beginning installation. Failure to use the correct hardware and configuration or to follow the correct procedures could result in a hazardous situation for people and damage to the system.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Please use this product with care and operate at your own risk!
- In the case of device failure, please disconnect it from power. The fastest way to do so is by unplugging the power adapter from the power outlet.
- This is a Class A product. In a domestic environment, this product might cause radio interference in which case the user might be required to take adequate measures.

## Quickstart

- Open the Fiber and Ethernet port door;
- Connect the device to the PoE injector with an Ethernet cable, to the data+power end;
- Connect the data end of the PoE injector to the computer;
- Connect the power adapter to the PoE injector;
- The device has no operating system and no configuration interface. It forwards traffic between the SFP port and the Ethernet port as soon as both links are up.

## Mounting

The device can be mounted in several ways: wall, ceiling, or pole, or it can be placed in the specially designed MikroTik holder included in the package. The package includes a drill hole template with instructions to help with the Ethernet cable installation and attachment to a ceiling or a wall. The package also includes a steel bracket to put on the other side of a dropdown ceiling tile, two screws, and wall anchors. The unit can be attached to the pole using zip ties or a steel clamp.
To prevent the bottom lid from opening, use the different screw. One Torx T20 security screw is included for optional use. Use it with the included L-shaped wrench to fix it into the bottom lid. Detailed instructions for replacing the screw are in the package.
The IP rating for this device is IP54.
When mounting outdoors, ensure that any cable openings are directed downwards. Use the PoE injector and proper grounding. Use Cat5/6 cable.
When using and installing this device, pay attention to the Maximum Permissible Exposure (MPE) safety distance, with a minimum of 35 cm between the radiator and your body.

### Mounting on the mast or pole

![RBFTC11 pole mounting diagram with numbered steps 1 to 6 for bracket, clamps and lid](../img/worddavfeab95dc2851e833db4e23ae758a6c1d.webp)

**It is recommended to use electrical tape to increase friction between materials.**

- Mount plastic tie straps to the steel bracket, guiding them through the holes;
- Mount the bracket to the device;
- Secure them with a screw;
- Mount and align the device on the pole or mast;
- Guide the Ethernet cable through the opening and connect it to the Ethernet port;
- Close the bottom latch and secure it with a screw.

It is recommended to secure the Ethernet cable to the pole with zip ties, approximately 30 cm from the device.

![wAP 60G wall mounting diagram with numbered steps 1 to 8 for bracket, screws, cable and lid](../img/worddav69823f128bad2ec6044a62c61dae8828.webp)

### Mounting unit on the wall

- Use the included template to mark the spots for drilling holes, and if needed, for the Ethernet cable. Align the template according to the final mounting position;
- Insert dowels if needed, depending on the wall structure and material;
- Place the included steel bracket on the wall;
- Use screws to secure it in place;
- Extend your Ethernet cable through the opening and connect it to the Ethernet port;
- Mount the device on the steel bracket;
- Secure it in place with the screw;
- Close the bottom latch.

Avoid mounting the device on a low ground spot, as you will not be able to attach and close the bottom latch.

### Mounting on the ceiling

![wAP 60G ceiling mounting diagram with numbered steps for the bracket and screws](../img/worddave5c1e23fd8f38eb305de915ea3609bb1.webp)

A special bracket is included in the package to mount on the drop ceiling. It consists of two parts, to be attached on both sides of the ceiling tile.

- Use the template to mark the spots for the holes;
- Place both mounting brackets on the spot;
- Secure them together with screws.

Continue assembling in the same manner as mounting on the wall:

- Extend your Ethernet cable through the opening and connect it to the Ethernet port;
- Mount the device on the steel bracket;
- Secure it in place with the screw;
- Close the bottom latch.

## Bottom Lid

- The bottom lid is secured in place with the captive screw;
- Use the Philips PH2 screwdriver to unscrew it, but do not remove the screw completely.

![Bottom lid of the device with the retaining screw](../img/worddavf3ba5d4939382b486ea7200abd8d23a2.webp)

- Pull the cover in the opposite direction from the device to remove it.

![Device with its lid open showing the SFP cage and Ethernet port](./img/989_hi_res.webp)

- Reassemble.

## Powering

The device accepts power from the power jack or from the Ethernet port:

- Direct-input power jack (5.5 mm outside and 2 mm inside, female, pin positive plug) accepts 12-57 V DC;
- Ethernet port accepts 802.3af/at PoE.

The power consumption under maximum load can reach 3 W.

### Connecting to a PoE Adapter

- Connect the Ethernet cable from the device to the **PoE + DATA** port of the PoE adapter;
- Connect an Ethernet cable from your local network (LAN) to the PoE adapter;
- Connect the power cord to the adapter, and then plug the power cord into a power outlet.

## Extension slots and ports

- One 10/100/1000 Ethernet port, supporting automatic cross/straight cable correction (Auto MDI/X). Either straight or crossover cable can be used for connecting to other network devices;
- One 1G SFP port.

## Operating system support

The RBFTC11 is a straightforward Fiber to Copper converter in an outdoor waterproof case with a lock screw. It is compatible exclusively with Gigabit SFP connections and does not have its own operating system.

## LED indicators

This device features LED indicators, including the PWR LED (Power), ETH activity, and SFP activity LEDs.

## Accessories

The package includes the following accessories:

- 24 V 0.2 A power adapter;
- K35 screw kit;
- Gigabit PoE injector;
- wAP ceiling mount bracket.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | RBFTC11 |
| **Switch chip model** | QCA8334-AL3C |
| **Input voltage** | 12-57 V |
| **PoE-in** | 802.3af/at |
| **Storage** | 1 KB, Flash |
| **10/100/1000 Ethernet ports** | 1 |
| **SFP ports** | 1 (Gigabit only) |
| **Max power consumption** | 3 W |
| **Cooling type** | Passive |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP54 |

For more information about this product, specification and pictures please visit our web page: https://mikrotik.com/product/RBFTC11

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.
