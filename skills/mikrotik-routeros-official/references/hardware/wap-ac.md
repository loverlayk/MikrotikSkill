# wAP ac

> User manual for the MikroTik wAP ac (RBwAPG-5HacD2HnD): first-time setup, powering, ports, mounting, configuration, buttons, accessories, specifications, safety warnings and regulatory compliance. The wAP ac is a...

![wAP ac outdoor access point, white case, front view](./img/api_rbwapg-5hact2hnd.webp) ![wAP ac in black case, front view](./img/image2020-2-18_10-27-55.webp)

## [wAP ac](https://mikrotik.com/product/wap_ac) (RBwAPG-5HacD2HnD)

The wAP ac is a small dual-band weatherproof wireless access point for mounting on a pole, wall, or the ceiling. The new revision features 2x Gigabit Ethernet ports, enhanced wireless antenna performance, more RAM, and a powerful quad-core CPU. See the [wAP ac product page](https://mikrotik.com/product/wap_ac) for full specifications and brochures.

:::info[This article covers]

- **wAP ac** (RBwAPG-5HacD2HnD)
- **wAP ac BE** (RBwAPG-5HacD2HnD-BE)

:::

## Safety Warnings

- This unit is intended to be mounted on a pole, wall, or mast. Please read the mounting instructions carefully before beginning installation. Failure to use the correct hardware or to follow the correct procedures could result in a hazardous situation to people and damage to the system.
- Read the installation instructions before connecting the system to the power source.
- It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed.

**Exposure to Radio Frequency Radiation:** This MikroTik equipment complies with the FCC, IC, and European Union radiation exposure limits set forth for an uncontrolled environment. This MikroTik device should be installed and operated no closer than 20 centimeters from your body, occupational user, or the general public.

## Quickstart

- Ensure your Internet Service Provider (ISP) allows hardware changes and automatically assigns an IP address;
- Open the bottom lid;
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
- Set the *Installation* to indoors or outdoors, depending on the usage type;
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

![wAP ac with a red arrow showing the bottom lid sliding off the case](../img/image2020-8-13_9-41-51.webp)

- Reassemble.

## Powering

The device accepts power from the power jack or from the Ethernet port, both provided in the package:

- Direct-input power jack (5.5 mm outside and 2 mm inside, female, pin positive plug) accepts 10-57 V ⎓ DC;
- Ethernet port accepts 802.3af/at PoE 18-57 V ⎓ DC.
The power consumption under maximum load can reach 10 W. Please attach ground (earth) wire to the screw under the bottom lid.

### Connecting to a PoE Adapter

- Connect the Ethernet cable from the device to the PoE+DATA port of the PoE adapter;
- Connect an Ethernet cable from your local network (LAN) to the PoE adapter;
- Connect the power cord to the adapter, and then plug the power cord into a power outlet.
The grounding screw is located under the bottom lid:

![wAP ac grounding screw and washer above the grounding point under the bottom lid](../img/image2020-8-13_9-40-12.webp)

## Extension slots and ports

![wAP ac with the bottom lid removed, showing two Ethernet ports and the DC jack](../img/image2020-11-6_8-57-28.webp)

- Integrated two Wireless modules operating at 2.4 GHz and 5 GHz, supporting AP/CPE/P2P/repeater modes.
- Two 10/100/1000 Ethernet ports, supporting automatic cross/straight cable correction (Auto MDI/X). Either straight or crossover cable can be used for connecting to other network devices.

## Configuration

Select the "Check for updates" button and updating your RouterOS software to the latest version to ensure the best performance and stability.

- Internet connection configuration https://mt.lv/configuration;
- Upgrade options for the RouterOS software https://mt.lv/upgrade;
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
| **Product code** | RBwAPG-5HacD2HnD |
| **Architecture** | ARM 32bit |
| **CPU** | IPQ-4018, 4 cores, 488-896 (auto) MHz |
| **Switch chip model** | IPQ-4018 |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 128 MB |
| **Storage** | 16 MB FLASH |
| **MTBF** | Approximately 100'000 hours at 25 °C |
| **Wi-Fi speed** | AC1200 |
| **Wireless 2.4 GHz** | 802.11b/g/n, 2x2, 2.5 dBi, Wi-Fi 4, 300 Mbit/s |
| **Wireless 5 GHz** | 802.11a/n/ac, 2x2, 2.5 dBi, Wi-Fi 5, 867 Mbit/s |
| **Ethernet** | 2 × 1G |
| **DC inputs** | 2 (DC jack, PoE-IN) |
| **DC jack input voltage** | 10-57 V |
| **PoE in** | 802.3af/at |
| **PoE in voltage** | 18-57 V |
| **Max power consumption** | 10 W |
| **Max power consumption without attachments** | 10 W |
| **Cooling type** | Passive |
| **Dimensions** | 185 × 85 × 30 mm |
| **Operating temperature** | -40 °C to +70 °C |
| **IP rating** | IP54 |
| **PCB temperature monitor** | Yes |
| **Voltage monitor** | Yes |
| **Certification** | CE, FCC, IC, EAC, ROHS |

For more information about this product, specifications and pictures please visit our web page: https://mikrotik.com/product/wap_ac

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Notice

- The 5.470-5.725 GHz frequency band is not allowed for commercial use.
- If WLAN devices work with different ranges than the above regulations, a customized firmware version from the manufacturer or supplier must be applied to the end-user equipment, and the end-user must be prevented from reconfiguration.
- For outdoor usage, the end-user requires approval or a license from the NTRA.
- A datasheet for any device is available on the official manufacturer website.
- Products with the letters "EG" at the end of their serial number have their wireless frequency range limited to 2.400-2.4835 GHz, and the TX power limited to 20 dBm (EIRP).
- Products with the letters "EG" at the end of their serial number have their wireless frequency range limited to 5.150-5.250 GHz, and the TX power limited to 23 dBm (EIRP).
- Products with the letters "EG" at the end of their serial number have their wireless frequency range limited to 5.250-5.350 GHz, and the TX power limited to 20 dBm (EIRP).

The device must have a lock package (firmware version from the manufacturer) applied to the end-user equipment to prevent the end-user from reconfiguration. The product is marked with the country code "-EG". Update the device to the latest version to ensure compliance with local authority regulations. It is the end user's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed.

## Accessories

The package includes the following accessories that come with the device:

![wAP ac accessories: desktop stand, 24V 0.8A power adapter, plastic zip tie, Gigabit PoE injector, wAP mount](./img/image2020-8-13_9-35-39.webp)

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| RBwAPG-5HacD2HnD-US | TV7WAPGR5AC2D |
| RBwAPG-5HacD2HnD-BE-US | TV7WAPGR5AC2D |

![FCC logo](../img/fcc.badge.webp)

This equipment has been tested and found to comply with the limits for a Class B digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a residential installation.

This equipment generates, uses and can radiate radio frequency energy and, if not installed and used in accordance with the instructions, may cause harmful interference to radio communications. However, there is no guarantee that interference will not occur in a particular installation. If this equipment does cause harmful interference to radio or television reception, which can be determined by turning the equipment off and on, the user is encouraged to try to correct the interference by one or more of the following measures:

- Reorient or relocate the receiving antenna.
- Increase the separation between the equipment and receiver.
- Connect the equipment into an outlet on a circuit different from that to which the receiver is connected.
- Consult the dealer or an experienced radio/TV technician for help.
FCC Caution: Any changes or modifications not expressly approved by the party responsible for compliance could void the user’s authority to operate this equipment.

This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation.

Note: This unit was tested with shielded cables on the peripheral devices. Shielded cables must be used with the unit to ensure compliance.

**IMPORTANT: Exposure to Radio Frequency Radiation.**

This equipment complies with the FCC RF radiation exposure limits set forth for an uncontrolled environment. This equipment should be installed and operated with a minimum distance of 20 cm between the radiator and any part of your body.

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| RBwAPG-5HacD2HnD-US | 7442A-WAPGR5AC2D |
| RBwAPG-5HacD2HnD-BE-US | 7442A-WAPGR5AC2D |

This device contains license-exempt transmitter(s)/receiver(s) that comply with Innovation, Science, and Economic Development Canada’s license-exempt RSS(s). Operation is subject to the following two conditions: (1) This device may not cause interference. (2) This device must accept any interference, including interference that may cause undesired operation of the device.

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

This Class B digital apparatus complies with Canadian ICES-003.

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

The device for operation in the band 5150–5250 MHz is only for indoor use to reduce the potential for harmful interference to co-channel mobile satellite systems.

Les dispositifs fonctionnant dans la bande de 5 150 à 5 250 MHz sont réservés uniquement pour une utilisation à l'intérieur afin de réduire les risques de brouillage préjudiciable aux systèmes de satellites mobiles utilisant les mêmes canaux

**IMPORTANT: Exposure to Radio Frequency Radiation.**

This equipment complies with the IC radiation exposure limits set forth for an uncontrolled environment. This equipment should be installed and operated with a minimum distance of 20 cm between the radiator and any part of your body.
Cet équipement est conforme aux limites d'exposition au rayonnement IC définies pour un environnement non contrôlé. Cet équipement doit être installé et utilisé à une distance minimale de 20 cm entre le radiateur et toute partie de votre corps.

## UKCA Marking

![UKCA mark](../img/ukca.badge.webp)

## Eurasian Conformity Mark

| Частотный каналы | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц, 5150-5350 МГц, 5650-5850 МГц | ≤10 Вт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

Изготовитель: MikroTikls SIA, Aizkraukles iela 23, Riga, LV-1006, Латвия, support@mikrotik.com. Сделано в Китае, Латвии или Литве. Cм. на упаковке.

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](../img/eac.badge.webp)

## Norma Oficial Mexicana

Rango de frecuencia (potencia de salida máxima): 2400-2483.5 MHz (30 dBm), 5725-5850 MHz (30 dBm). Los canales de frecuencia disponibles pueden variar según el modelo y la certificación del producto.

La operacion de este equipo esta sujeta a las siguientes dos condiciones:

Es posible que este equipo o dispositivo no cause interferencia perjudicial y.
Este equipo debe aceptar cualquier interferencia, incluyendo la que pueda causar su operacion no deseada.

Fabricante: MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia.

País De Origen: Letonia; Lituania; China (Republica Popular); Estados Unidos De America; Mexico.

Por favor contacte a su distribuidor local para preguntas regionales específicas. La lista de importadores se puede encontrar en nuestra página de inicio – https://mikrotik.com/buy/latinamerica/mexico.

## The National Commission for the State Regulation of Communications and Informatization by Ukraine

Виробник: MikroTikls SIA, Brivibas gatve 214i Рига, Латвія, LV1039.

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (20 дБм), 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

Manufacturer: MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039.

Hereby, Mikrotīkls SIA declares that the radio equipment type RouterBOARD is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products

### Frequency bands terms of use

| **Frequency range (for applicable models)** | **Channels used** | **Maximum Output Power (EIRP)** | **Restriction** |
| --- | --- | --- | --- |
| 2400-2483.5 MHz | 1 - 13 | 20 dBm | Without any restriction to use in all EU Member States |
| 5150-5250 MHz | 26 - 48 | 23 dBm | Restricted to indoor use only* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | Restricted to indoor use only* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | Without any restriction to use in all EU Member States |

**It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed.**

:::warning
This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](../img/image2020-2-6_16-24-10.badge.webp)

The WLAN function for this device is restricted to indoor use only when operating in the 5150 to 5350 MHz frequency range. / Die WLAN-Funktion dieses Geräts ist nur für die Verwendung in Innenräumen im Frequenzbereich 5150 bis 5350 MHz beschränkt. / La fonction WLAN de cet appareil est limitée à une utilisation en intérieur uniquement lorsqu'il fonctionne dans la gamme de fréquences 5150 à 5350 MHz. / La funzione WLAN per questo dispositivo è limitata all'uso interno solo quando si opera nella gamma di frequenza da 5150 a 5350 MHz. / La función WLAN para este dispositivo está restringida al uso en interiores solo cuando se opera en el rango de frecuencia de 5150 a 5350 MHz. / Функция WLAN для этого устройства ограничена использованием внутри помещения только при работе в диапазоне частот от 5150 до 5350 МГц.
:::
