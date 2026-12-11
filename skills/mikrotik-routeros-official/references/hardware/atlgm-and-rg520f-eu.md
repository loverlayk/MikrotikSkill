# ATLGM&RG520F-EU

> User manual for the MikroTik ATLGM&RG520F-EU: first-time setup, powering, ports, mounting, configuration, reset button, accessories and safety warnings. Our first outdoor 5G device with built-in eSIM support,...

![ATLGM&RG520F-EU](./img/api_atlgm_rg520f-eu.jpg)

## [ATL 5G R16](https://mikrotik.com/product/atl_5g_r16) (ATLGM&RG520F-EU)

Our first outdoor 5G device with built-in eSIM support, powerful directional antennas, and a cutting-edge Release 16 modem – ideal for rural, urban, and IoT deployments. With Gigabit Ethernet, PoE-in, and instant MikroTik Connectivity out of the box, it’s the smart, rugged choice for fast and flexible internet anywhere. IP66 certified. See the [ATL 5G R16 product page](https://mikrotik.com/product/atl_5g_r16) for full specifications and brochures.

## Safety Warnings

- Before you work on any equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents.
- Ultimate disposal of this product should be handled according to all national laws and regulations.
- All installation methods for mounting an access point on any wall surface are subject to the acceptance of local jurisdiction.
- The Installation of the equipment must comply with local and national electrical codes.
- This product is intended to be mounted outdoors on a pole. Read the mounting instructions carefully before beginning installation. Failure to use the correct hardware and configuration or to follow the correct procedures could result in a hazardous situation for people and damage to the system.
- Use only the power supply and accessories approved by the manufacturer, which can be found in the original packaging of this product.
- Read the installation instructions before connecting the system to the power source.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Use this product with care and operate at your own risk!
- In the case of device failure, disconnect it from power. The fastest way to do so is by unplugging the power plug from the power outlet.
- It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power and cabling requirements. All MikroTik radio devices must be professionally installed.
- This is a class A device. In a domestic environment, this product might cause radio interference in which case the user might be required to take adequate measures.
- To avoid pollution of the environment, separate the device from household waste and dispose of it in a safe manner, such as at designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

**Exposure to Radio Frequency Radiation:** This MikroTik equipment complies with the European Union radiation exposure limits set forth for an uncontrolled environment. This MikroTik device should be installed and operated no closer than 30 centimeters from your body, occupational user, or the general public.

## Quickstart

- Open the Ethernet port door;
- Insert the Micro SIM card into the slot with the chip facing up; if you want to use eSIM, read the eSIM section;
- Connect the device to the included PoE injector with an Ethernet cable to the data+power end;
- Connect the data end of the PoE injector to the computer;
- Connect the power adapter to the PoE injector;
- Configure your device using a web browser through WebFig or the WinBox tool at https://mt.lv/winbox. **Multiple configuration methods are available to ensure accessibility;**
- Access WebFig by opening http://192.168.188.1, and for WinBox, download the tool, navigate to the Neighbors tab, and select the MAC address. The username is "admin" with no password (or, for some models, check user and wireless passwords on the sticker);
- Select the "Check for updates" button and update RouterOS to the latest version. A valid SIM card must be inserted or an eSIM must be set up, and an active Internet connection is required.
- For a manual update of the device, visit mikrotik.com, select your model, and locate the required packages in the "Downloads" section;
- Upload downloaded packages to the WebFig or WinBox "Files" menu and reboot the device;
- By upgrading your RouterOS software to the latest version, you can ensure optimal performance, stability, and security updates;
- Set up your router password.

![ATLGM&RG520F-EU connection to a PoE injector, power outlet and computer](./img/lmt_atl_poe.webp)

## Powering

- Number of DC inputs: 1 (PoE-IN).
- PoE in: 802.3 af/at.
- PoE in input Voltage: 12-56 V.
- Power adapter rated current: 0.8 A.
- Maximum power consumption without accessories: 10 W.
- Maximum power consumption: 10 W.

## Mounting

- Slide the included metallic mounting rings into the two slots on the back of the antenna dish.
- Attach the unit to a pole, with the Ethernet port pointing downward.
- Use a PH2 screwdriver to tighten the rings.
- Fix the Ethernet cable to the pole using zip ties, less than one meter from the unit, to avoid the cable being pulled out of the port.`To use a patched Ethernet cable, the rubber seal must first be cut. Alternatively, insert the cable through the rubber seal before attaching the RJ45 connector.
Do not use a cable without the rubber seal, as this will compromise the IP66 rating.`
- Check mounting angle and positioning.
 When mounting outdoors, ensure that any cable openings are directed downwards. Use a POE injector and proper grounding, this device has a specially-designed grounding connector under the port cover. Recommended using shielded Cat5/6 cable. The IP rating scale for this device is IP66.

## Configuration

Configuration can be done using a web browser via WebFig, the WinBox tool https://mt.lv/winbox methods are available to ensure accessibility.

- To access WebFig, open http://192.168.188.1 in your browser.
- For WinBox, download the tool, go to the Neighbors tab, and select the MAC address. The default username is "admin", **find the password on the device sticker**.
You should check for updates frequently to ensure your RouterOS software remains up to date for the best performance and stability. Select the "Check for updates" button in WinBox or WebFig to update to the latest version.

A valid SIM card must be inserted or an eSIM set up, along with an active Internet connection, for updates to work.

RouterOS provides a wide range of configuration options beyond what's described in this document. We suggest visiting https://mt.lv/help explore these features.

For recovery purposes, it is possible to boot the device for reinstallation, see section .

## Accessories

The package includes the following accessories that come with the device:

![ATLGM&EG18-EA accessories: 24 V 0.8 A power adapter, Gigabit PoE injector, hose clamp](../img/image-2022-10-4_11-52-31.webp)

## Extension slots and ports

- Product code: **ATLGM&RG520F-EU.**
- CPU Dual-core: 88F3720 800 MHz
- CPU architecture: ARM 64bit
- Size of RAM: 512 MB
- RAM type: DDR3L
- Storage: 32 MB, Flash
- Number of 1G Ethernet ports: 1
- LTE Category: 20 (2.0 Gbps Downlink, 200 Mbps Uplink)
- LTE modem: RG520F-EU
- TAC: 86945405
- 5G SA Category: 4.2 Gbps Downlink, 900 Mbps Uplink.
- 5G NSA Category: 5.0 Gbps Downlink, 650 Mbps Uplink.
- 3G Category: R8 (42.2Mbps Downlink, 5.76Mbps Uplink).
- MIMO DL: 4x4.
- 5G SA FDD bands: 1 (2100 MHz) / 3 (1800 MHz) / 5 (850 MHz) / 7 (2600 MHz) / 8 (900 MHz) / 20 (800 MHz) / 28 (700 MHz).
- 5G SA TDD bands: 38 (2600 MHz) / 40 (2300 MHz) / 41 (2500 MHz) / 75 (1500 MHz) / 76 (1500 MHz) / 77 (3700 MHz) / 78 (3500 MHz).
- 5G NSA FDD bands: 1 (2100 MHz) / 3 (1800 MHz) / 5 (850 MHz) / 7 (2600 MHz) / 8 (900 MHz) / 20 (800 MHz) / 28 (700 MHz).
- 5G NSA TDD bands: 40 (2300 MHz) / 41 (2500 MHz) / 77 (3700 MHz) / 78 (3500 MHz) / 76 (1500 MHz) / 38 (2600 MHz) / 75 (1500 MHz).
- LTE FDD bands: 20 (800MHz) / 28 (700MHz) / 3 (1800MHz) / 5 (850MHz) / 7 (2600MHz) / 8 (900 MHz) / 1 (2100MHz) / 32 (1500 MHz).
- LTE TDD bands: 40 (2300MHz) / 38 (2600MHz) / 41 (2500MHz) / 42 (3500MHz).
- 3G bands: 1 (2100MHz) / 5 (850MHz) / 8 (900MHz).
- Dimensions: 311 x 311 x 179 mm.
- Operating system: RouterOS version 7, License level 3
- Operating temperature -40°C to +70°C

## SIM slot usage

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](../img/worddav1617cee4086cb64136be15fb67b20679.webp)

SIM card slot is designed to be used with Micro SIM cards.
Nano SIM cards have different thicknesses and usage with an adapter is not recommended.

## eSIM settings

By default the device is configured to use the SIM slot. To use the on-board eSIM, switch the slot by using the following command: **`/interface/lte/settings/set sim-slot=esim`**

A single eSIM chip can store multiple eSIM profiles, the maximum profile count depends on the eSIM chip used.

See the [LTE eSIM](/docs/mobile-networking/lte-5g#lte-esim) page for details.

## Reset button

The reset button has three functions:

- Hold this button during boot time until the green LED light starts flashing, release the button to reset RouterOS configuration (total 5 seconds).
- Keep holding for 5 more seconds, LED turns solid, release now to turn on CAP mode. The device will now look for a CAPsMAN server (total of 10 seconds).
- Reinstall RouterOS using Netinstall. To reinstall RouterOS using the Netinstall utility, enter the device into BOOTP mode. There are two types of booters available: the regular booter and the backup booter.Regular booter - Power on the device, wait 1-2 seconds, then press and hold the Reset button. Wait until the "USR" LED is blinking, then turns solid "On". When the "USR" LED turns "Off", release the Reset button - the device will enter BOOTP mode.
- Backup booter – Power off the device, press and hold the Reset button, then power it on. Wait until the "USR" LED is blinking, then turns solid "On". When the "USR" LED turns "Off", release the Reset button - the device will enter BOOTP mode using the backup booter.
Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

NetinstallWhen performing Netinstall, make sure to use the latest v7 version of both ROS files and the Netinstall software.

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

For important safety instructions and regulatory certifications, refer to the Safety and Regulatory Information document available on https://mikrotik.com/products.
Navigate to: Support & Downloads → Safety and Regulatory Information
