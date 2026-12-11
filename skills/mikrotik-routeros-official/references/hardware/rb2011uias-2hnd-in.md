# RB2011UiAS-2HnD-IN

> User manual for the MikroTik RB2011UiAS-2HnD-IN: first-time setup, powering, ports, mounting, configuration, buttons, accessories, specifications, safety warnings and regulatory compliance. The RouterBOARD...

![RB2011UiAS-2HnD-IN](./img/api_rb2011uias-2hnd-in.webp)

## [RB2011UiAS-2HnD-IN](https://mikrotik.com/product/RB2011UiAS-2HnD-IN) (RB2011UiAS-2HnD-IN)

The RouterBOARD 2011UiAS-2HnD has most features and interfaces from all our Wireless routers. It has an Atheros 600 MHz 74K MIPS processor, 128 MB of RAM, five Gigabit LAN ports, five Fast Ethernet LAN ports and an SFP cage (the SFP module is not included). The device has a dual-chain 2.4 GHz 802.11b/g/n radio with up to 1 W of transmit power, an RJ45 serial port and a full-size USB port. See the [RB2011UiAS-2HnD-IN product page](https://mikrotik.com/product/RB2011UiAS-2HnD-IN) for full specifications and brochures.

## Safety Warnings

- Before you work on any equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents.
- Ultimate disposal of this product should be handled according to all national laws and regulations.
- The Installation of the equipment must comply with local and national electrical codes.
- This unit is intended to be installed in the rackmount. Please read the mounting instructions carefully before beginning installation. Failure to use the correct hardware or to follow the correct procedures could result in a hazardous situation to people and damage to the system.
- This product is intended to be installed indoors. Keep this product away from water, fire, humidity or hot environments.
- Use only the power supply and accessories approved by the manufacturer, and which can be found in the original packaging of this product.
- Read the installation instructions before connecting the system to the power source.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Please use this product with care and operate at your own risk!
- In the case of device failure, please disconnect it from power. The fastest way to do so is by unplugging the power plug from the power outlet.
- It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed.
- This is a class A device. In a domestic environment, this product might cause radio interference in which case the user might be required to take adequate measures.

**Exposure to Radio Frequency Radiation:** This MikroTik equipment complies with the FCC, IC, and European Union radiation exposure limits set forth for an uncontrolled environment. This MikroTik device should be installed and operated no closer than 20 centimeters from your body, occupational user, or the general public.

## Quickstart

Please follow these quick steps to set up your device:

- Ensure your Internet Service Provider (ISP) allows hardware changes and automatically assigns an IP address;
- Connect the ISP cable to the ETH1 port;
- Connect your other local computers to the other Ethernet ports;
- Connect the device to the power source, with the included power supply or with PoE;
- Connect to the device through any of the Ethernet ports, or the wireless network "MikroTik-..." (ensure to check the wireless passwords on the sticker);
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

## Powering

The device accepts powering from either the power jack or from the LAN1 Ethernet port:

- Direct-input power jack (5.5 mm outside and 2 mm inside diameter, female, pin positive plug) accepts 8-30 V DC (overvoltage protection starts at 30 V).
- Eth1 port accepts 8-30 V DC input (at the board; higher voltage needed to compensate for power loss on long cables) from non-standard (passive) Power over Ethernet injectors. The board does not work with IEEE802.3af compliant 48 V power injectors.
Maximum power consumption 11 W.
**Connecting to a POE Adapter:**

- Connect the Ethernet cable from the device to the POE port of the POE adapter.
- Connect an Ethernet cable from your LAN to the LAN port of the POE adapter. Match the arrows for data and power flow.
- Connect the power cord to the adapter, and then plug the power cord into a power outlet.

## Power output

The device supports PoE out from Ethernet 10 port, you can power MikroTik devices which supports powering through Ethernet. The PoE on Ether10 outputs approximately 2 V below input voltage and supports up to 0.58 A (So provided 24 V PSU will provide 22 V at 0.58 A output to the Ether10 PoE port).

## Mounting

The device is designed to be used indoors and placed on a flat surface with all needed cables connecting to the front of the unit.
Alternatively, the unit can be mounted on the wall, mounting points are located on the bottom side of the device, screws are not included in the package. Screws with size 4x25 mm fit nicely, depending on your wall structure you can use dowels 6x30 mm and 6 mm drill bit if needed.
Grounding screw is located on the backside of the device case, please connect it accordingly to efficient ground.
When mounting on the wall, make sure the cable feed points downwards.
Use Cat5/6 shielded cable.
*Warning! This equipment should be installed and operated with a minimum distance of 20 cm between the device and your body. Operation of this equipment in the residential environment could cause radio interference.*

## Configuration

Once logged in, select the "Check for updates" button in the QuickSet menu. Updating RouterOS to the latest version gives the best performance and stability.

For wireless models, make sure you have selected the country where the device will be used, to conform to local regulations.

RouterOS includes many configuration options in addition to what is described in this document. See the [RouterOS documentation](https://mt.lv/help) for an overview. If an IP connection is not available, use the **WinBox** tool (https://mt.lv/winbox) to connect to the MAC address of the device from the LAN side. All access from the Internet port is blocked by default.

For recovery, boot the device from the network, see [Buttons and jumpers](#buttons-and-jumpers).

## Extension slots and ports

- Five 10/100/1000 (Gigabit) Ethernet ports (Auto MDI/X).
- Five 10/100 (Fast) Ethernet ports (Auto MDI/X).
- Ether10 supports 500 mA output power, ~2 V below the input voltage. Power out supports auto-detect to protect devices.
- One 8-30 V DC power jack.
- SFP port for SFP module (module not included, works only with Gigabit modules).
- Built-in 2.4 GHz 802.11b/g/n wireless access point with external antennas.
- One USB 2.0 type A port.

## Buttons and jumpers

The reset button is located on the back of the device, you will need at least 6mm long tool to reach it properly. The reset button has three functions:

- Hold this button during boot time until the green LED light starts flashing, release the button to reset RouterOS configuration.
- Keep holding the reset button until the LED turns solid, then release it to enable CAP mode. The device will then start searching for a CAPsMAN server.
- To reinstall RouterOS using the [Netinstall](../../docs/getting-started/installation-and-upgrade/netinstall/) utility, enter the device into BOOTP mode. Two booter options are available: the **Regular Booter** and the **Backup Booter**. It is recommended to verify both options in case one does not work.
  - **Regular Booter:** To enter etherboot mode, press the **Reset** button after powering on the device and waiting 1–2 seconds.
  - **Backup Booter:** Power off the device. Press and hold the **Reset** button, then power on the device. Wait for the **LED** sequence (blinking → steady → off), then release the button. The device will boot into **BOOTP** mode, ready for RouterOS reinstallation with **Netinstall**. Depending on the model, this may be indicated by the **USR, USER, System**, or **ACT** LED, or by the SFP port LED.

Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Accessories

Package includes a power supply for powering the device:

- EU/US Switching Power Supply 24 V, DC ⎓, 1.2 A, 28.8 W, 86.8%, VI, cable:220 cm RA.
- Two antennas are factory installed on the device.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | RB2011UiAS-2HnD-IN |
| **Architecture** | MIPSBE |
| **CPU** | AR9344, 1 core, 600 MHz |
| **Switch chip model** | AR8327 |
| **Operating system** | RouterOS, license 5 |
| **RAM** | 128 MB |
| **Storage** | 128 MB NAND |
| **MTBF** | Approximately 200'000 hours at 25 °C |
| **Wireless 2.4 GHz** | 802.11b/g/n, 2x2, 4 dBi, Wi-Fi 4, 300 Mbit/s |
| **Ethernet** | 5 × 10/100, 5 × 1G |
| **SFP ports** | 1 |
| **USB** | 1, USB type A |
| **DC inputs** | 2 (DC jack, PoE-IN) |
| **DC jack input voltage** | 8-30 V |
| **PoE in** | Passive PoE |
| **PoE in voltage** | 8-30 V |
| **PoE-out ports** | Ether10 |
| **PoE-out** | Passive PoE |
| **PoE-out max current** | 510 mA |
| **Max USB current** | 1 A |
| **Max power consumption** | 11 W |
| **Cooling type** | Passive |
| **Dimensions** | 214mm x 86 mm for PCB |
| **Operating temperature** | -40 °C to +60 °C |
| **IP rating** | IP20 |
| **Beeper** | Yes |
| **PCB temperature monitor** | Yes |
| **Voltage monitor** | Yes |
| **Certification** | CE, FCC, IC, EAC, ROHS |

For more information about this product, specifications and pictures please visit our web page: https://mikrotik.com/product/RB2011UiAS-2HnD-IN

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## MikroTik mobile app

![Get it on Google Play](../img/worddave70ad1e3c5acf51ccbd4a9d382cadd85.webp)

![Download on the App Store](../img/worddavec48bf5aa3b860afa9fcb97cf4aca652.webp)

![MikroTik mobile app icon](../img/worddavea6671dfbffe714b2f3abe6d04e7ad04.badge.webp)

Use the MikroTik smartphone app to configure your router in the field, or to apply the most basic initial settings for your MikroTik home access point.

## Notice

- The 5.470-5.725 GHz frequency band is not allowed for commercial use.
- If WLAN devices work with different ranges than the above regulations, a customized firmware version from the manufacturer or supplier must be applied to the end-user equipment, and the end-user must be prevented from reconfiguration.
- For outdoor usage, the end-user requires approval or a license from the NTRA.
- A datasheet for any device is available on the official manufacturer website.
- Products with the letters "EG" at the end of their serial number have their wireless frequency range limited to 2.400-2.4835 GHz, and the TX power limited to 20 dBm (EIRP).
- Products with the letters "EG" at the end of their serial number have their wireless frequency range limited to 5.150-5.250 GHz, and the TX power limited to 23 dBm (EIRP).
- Products with the letters "EG" at the end of their serial number have their wireless frequency range limited to 5.250-5.350 GHz, and the TX power limited to 20 dBm (EIRP).

The device must have a lock package (firmware version from the manufacturer) applied to the end-user equipment to prevent the end-user from reconfiguration. The product is marked with the country code "-EG". Update the device to the latest version to ensure compliance with local authority regulations. It is the end user's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed.

## Federal Communication Commission Interference Statement

**FCC ID:** TV7RB2011-2HND
This equipment has been tested and found to comply with the limits for a Class A digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a commercial installation.

![FCC logo](../img/fcc.badge.webp)

This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instruction manual, may cause harmful interference to radio communications. Operation of this equipment in a residential area is likely to cause harmful interference in which case the user will be required to correct the interference at his own expense.

**FCC Caution:** Any changes or modifications not expressly approved by the party responsible for compliance could void the user's authority to operate this equipment.
This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation. This device and its antenna must not be co-located or operation in conjunction with any other antenna or transmitter.
**IMPORTANT: Exposure to Radio Frequency Radiation.**

This equipment complies with the FCC RF radiation exposure limits set forth for an uncontrolled environment. This equipment should be installed and operated with a minimum distance of 20 cm between the radiator and any part of your body.

## Innovation, Science and Economic Development Canada

**IC:** 7442A-RB20112HND
This device complies with Industry Canada's licence-exempt RSS standard(s). Operation is subject to the following two conditions: (1) this device may not cause interference, and (2) this device must accept any interference, including interference that may cause undesired operation of the device.
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes : (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

This Class A digital apparatus complies with Canadian ICES-003.

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

**IMPORTANT: Exposure to Radio Frequency Radiation.**

This equipment complies with the IC radiation exposure limits set forth for an uncontrolled environment. This equipment should be installed and operated with a minimum distance of 20 cm between the radiator and any part of your body.
Cet équipement est conforme aux limites d'exposition au rayonnement IC définies pour un environnement non contrôlé. Cet équipement doit être installé et utilisé à une distance minimale de 20 cm entre le radiateur et toute partie de votre corps.

## UKCA Marking

![UKCA mark](../img/ukca.badge.webp)

## Eurasian Conformity Mark

| Частотный каналы | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц | ≤10 Вт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

Изготовитель: MikroTikls SIA, Aizkraukles iela 23, Riga, LV-1006, Латвия, support@mikrotik.com. Сделано в Китае, Латвии или Литве. Cм. на упаковке.

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](../img/eac.badge.webp)

## Norma Oficial Mexicana

Rango de frecuencia (potencia de salida máxima): 2400-2483.5 MHz (30 dBm). Los canales de frecuencia disponibles pueden variar según el modelo y la certificación del producto.

La operacion de este equipo esta sujeta a las siguientes dos condiciones:

Es posible que este equipo o dispositivo no cause interferencia perjudicial y.
Este equipo debe aceptar cualquier interferencia, incluyendo la que pueda causar su operacion no deseada.

Fabricante: MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia.

País De Origen: Letonia; Lituania; China (Republica Popular); Estados Unidos De America; Mexico.

Por favor contacte a su distribuidor local para preguntas regionales específicas. La lista de importadores se puede encontrar en nuestra página de inicio – https://mikrotik.com/buy/latinamerica/mexico.

## The National Commission for the State Regulation of Communications and Informatization by Ukraine

Виробник: MikroTikls SIA, Brivibas gatve 214i Рига, Латвія, LV1039.

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (20 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

Manufacturer: MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039.

Hereby, Mikrotīkls SIA declares that the radio equipment type RB2011UiAS-2HnD-IN is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products

### Frequency bands terms of use

| **Frequency range (for applicable models)** | **Channels used** | **Maximum Output Power (EIRP)** | **Restriction** |
| --- | --- | --- | --- |
| 2400-2483.5 MHz | 1 - 13 | 20 dBm | Without any restriction to use in all EU Member States |

**It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed.**

:::warning
This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
:::
