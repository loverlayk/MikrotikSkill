# wAP R

> User manual for the MikroTik wAP R (RBwAPR-2nD): first-time setup, powering, ports, mounting, configuration, buttons, accessories and safety warnings. Small weatherproof wireless access point with LTE antennas and...

![wAP R](./img/api_rbwapr-2nd.jpg)

## [wAP R](https://mikrotik.com/product/RBwAPR-2nD) (RBwAPR-2nD)

Small weatherproof wireless access point with LTE antennas and miniPCI-e slot. See the [wAP R product page](https://mikrotik.com/product/RBwAPR-2nD) for full specifications and brochures.

## Safety Warnings

- Before you work on any equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents.
- Ultimate disposal of this product should be handled according to all national laws and regulations.
- All installation methods for mounting an access point on any wall surface is subject to the acceptance of local jurisdiction.
- The Installation of the equipment must comply with local and national electrical codes.
- This product is intended to be mounted outdoors on a pole but can also be installed indoors. Read the mounting instructions carefully before beginning installation. Failure to use the correct hardware and configuration or to follow the correct procedures could result in a hazardous situation to people and damage to the system.
- Use only the power supply and accessories approved by the manufacturer, and which can be found in the original packaging of this product.
- Read the installation instructions before connecting the system to the power source.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Use this product with care and operate at your own risk!
- In the case of device failure, disconnect it from power. The fastest way to do so is by unplugging the power plug from the power outlet.
- It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed.

**Exposure to Radio Frequency Radiation:** This MikroTik equipment complies with the FCC, IC, and European Union radiation exposure limits set forth for an uncontrolled environment. This MikroTik device should be installed and operated no closer than 20 centimeters from your body, occupational user, or the general public.

## Quickstart

- Open the bottom lid;
- Insert the SIM card into the slot;*Note: The device comes without a modem; install it before inserting a SIM card.*
- Connect the device to the included PoE injector using an Ethernet cable;
- Connect the PoE injector into the PC or to the network switch;
- Connect the power adapter to the PoE injector. See the section for more information;
- Navigate to the network connections section on your computer and locate the wireless network named "MikroTik-...". Proceed to connect to it (check the wireless passwords on the sticker);
- Configure via a wireless network using a mobile app. Alternatively, use a web browser through WebFig or the WinBox configuration tool https://mt.lv/winbox Download and open WinBox, and choose the Neighbors tab to find the device;
- The default IP address is 192.168.88.1. Select the IP address. If the IP is not available, use WinBox and connect using the MAC address. The username is "admin" and there is no password (or, for some models, check user and wireless passwords on the sticker);
- Select the "Check for updates" button and update RouterOS to the latest version;
- For a manual update of the device, visit mikrotik.com, select your model, and locate the required packages in the "Downloads" section;
- Upload downloaded packages to the WebFig or WinBox "Files" menu and reboot the device;
- By upgrading your RouterOS software to the latest version, you can ensure optimal performance, stability, and security updates;
- In the "QuickSet" menu set up the following: Choose your country, to apply country regulation settings;
- Set up your wireless network password in the left field;
- Set up your router password in the bottom field.

## MikroTik mobile app

Use the MikroTik smartphone app to configure your router in the field, or to apply the most basic initial settings for your MikroTik home access point.

![QR code for the MikroTik mobile app](../img/worddav90b536202301fa410028bd0e2ac949b9.badge.webp)

- Scan QR code and choose your preferred OS.
- Install and open application.
- By default, the IP address and user name will be already entered.
- Select Connect to establish a connection to your device through a wireless network.
- Choose Quick setup and application will guide you through all basic configuration settings in a couple of easy steps.
- An advanced menu is available to fully configure all necessary settings.

## Mounting

The device can be mounted in several ways: wall, ceiling, pole or it can be placed in specially designed MikroTik holder which comes with the package. The package includes a drill hole template with instructions, to help you with the Ethernet cable installation and attachment to a ceiling or a wall. The package also includes a steel bracket to put on the other side of a dropdown ceiling tile and two screws and wall anchors. The Unit can be attached to the pole using zip ties or steel clamp.
To prevent the bottom lid for opening the different screw can be used. One Torx T20 security screw is included for optional use. Use it with the included L-shaped wrench to fix it into the bottom lid. Detailed instructions of replacing screw are in the package.

The IP rating scale for this device is IP54.
When mounting outdoors, ensure that any cable openings are directed downwards. Use POE injector and proper grounding. Recommended using Cat5/6 cable.
When using and installing this device pay attention to Maximum Permissible Exposure (MPE) safety distance with a minimum of 35 cm between the radiator and your body.

**Mounting on the mast or pole:**

![RBFTC11 pole mounting diagram with numbered steps 1 to 6 for bracket, clamps and lid](../img/worddavfeab95dc2851e833db4e23ae758a6c1d.webp)

** It's recommended to use electrical tape to increase friction between materials.*

- Mount plastic tie straps to steel brackets guiding them through holes.
- Mount bracket to the device.
- Secure them with a screw.
- Mount and align the device on the pole or mast.
- Guide Ethernet cable through the opening and connect to the Ethernet port.
- Close bottom latch and secure with a screw.

![Note](../img/worddavf8bf854daba9c958f0ed9fe160ef901b.badge.webp)

 It's recommended to secure Ethernet cable to the pole using zip ties. With the distance from the device approximately 30 cm.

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

Avoid mounting the device on the low ground spot, as you won't be able to attach and close the bottom latch. **Mounting on the ceiling:**

![wAP 60G ceiling mounting diagram with numbered steps for the bracket and screws](../img/worddave5c1e23fd8f38eb305de915ea3609bb1.webp)

A Special bracket is included in the package to mount on the drop ceiling. As it consists of two parts, to be attached on both sides of the ceiling tile.

- Use the template to mark spots for holes.
- Place both mounting brackets on the spot.
- Secure them together using screws.
Continue assembling in the same manner if mounting on the wall.

- Extend your Ethernet cable through the opening and connect to the Ethernet port.
- Mount the device on the steel bracket.
- Secure it in place with the screw.
- Close bottom latch.

## Bottom Lid

- The bottom lid is secured in place with the captive screw.
- Use the Philips PH2 screwdriver to unscrew it, but do not remove the screw completely.

![Bottom lid of the device with the retaining screw](../img/worddavf3ba5d4939382b486ea7200abd8d23a2.webp)

- Pull the cover in the opposite direction from the device to remove it.

![Bottom lid sliding off the device, arrow shows the removal direction](../img/worddav87ed2c7da078f68a3e635bdf96ad1bf5.webp)

- Reassemble.

## Powering

The device accepts power from the power jack or from the Ethernet port:

- Direct-input power jack (5.5 mm outside and 2 mm inside, female, pin positive plug) accepts 9-30 V ⎓ DC;
- Ethernet port accepts Passive PoE-In ( Mode B) 9-30 V ⎓ DC.
The power consumption under maximum load can reach 6 W. Attach ground (earth) wire to the screw under the bottom lid.

### Connecting to a PoE Adapter

- Connect the Ethernet cable from the device to the PoE+DATA port of the PoE adapter;
- Connect an Ethernet cable from your local network (LAN) to the PoE adapter;
- Connect the power cord to the adapter, and then plug the power cord into a power outlet.

## Extension slots and ports

- Wireless module 2.4 GHz 802.11b/g/n.
- One 10/100 Ethernet ports, supporting automatic cross/straight cable correction (Auto MDI/X). Either straight or crossover cable can be used for connecting to other network devices.
- miniPCI-e slot for your desired modem.

## Configuration

You should select the "Check for updates" button and update your RouterOS software to the latest version to ensure the best performance and stability. RouterOS includes many configuration options in addition to what is described in this document. We suggest visiting the RouterOS documentation page to get yourself accustomed to the possibilities: https://mt.lv/help In case IP connection is not available, the WinBox tool (https://mt.lv/winbox) can be used to connect to the MAC address of the device from the LAN side (all access is blocked from the internet port by default).
It is possible to boot the device from a network, for reinstalling RouterOS for recovery purposes. This can be done from the first Ethernet port. See above how to do this.

## Buttons and jumpers

The reset button has three functions:

- Hold this button during boot time until LED light starts flashing, release the button to reset RouterOS configuration (total 5 seconds).
- Keep holding for 5 more seconds, LED turns solid, release now to turn on CAP mode. The device will now look for a CAPsMAN server (total 10 seconds).
- Or Keep holding the button for 5 more seconds until LED turns off, then release it to make the RouterBOARD look for Netinstall servers (total 15 seconds).
Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## Accessories

Package includes the following accessories that come with the device:

![wAP LTE kit accessories: power adapter, PoE injector, plastic zip ties, automotive adapter cable, desktop stand, mount bracket and thermal pad](../img/image2020-7-6_10-22-22.webp)

To avoid pollution of the environment, separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.
