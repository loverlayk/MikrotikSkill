# GPeRx4

> User manual for the MikroTik GPeRx4: first-time setup, powering, ports, mounting and grounding, LEDs, configuration, reset button, accessories, specifications, safety warnings and regulatory compliance. Split a...

![GPeRx4](./img/api_gper14i.jpg)

## [GPeRx4](https://mikrotik.com/product/gperx4)

Split a single high-power PoE-out port into multiple standard PoE connections with the compact and durable GPeRx4. It splits a single 90 W PoE-out port into three 30 W PoE-out ports for cameras, access points, and other devices, and is managed through SwOS Lite. The ports are isolated and communicate only with the first port, so the device works as an extender, not a traditional switch. See the [GPeRx4 product page](https://mikrotik.com/product/gperx4) for full specifications and brochures.

## Safety Warnings

- Before you work on any MikroTik equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents. The installer should be familiar with network structures, terms, and concepts.
- Use only the power supply and accessories approved by the manufacturer, and which can be found in the original packaging of this product.
- This equipment is to be installed by trained and qualified personnel, as per these installation instructions. The installer is responsible for making sure, that the Installation of the equipment is compliant with local and national electrical codes. Do not attempt to disassemble, repair, or modify the device.
- This product is intended for outdoors. Please read the mounting instructions carefully before beginning installation. Failure to use the correct hardware and configuration or to follow the correct procedures could result in a hazardous situation for people and damage to the system.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Please use this product with care and operate at your own risk!
- In the case of device failure, please disconnect it from power. The fastest way to do so is by unplugging the power adapter from the power outlet.

## Quickstart

- Unlock the enclosure by pressing the buttons on both sides of the lower case at the same time, then remove the cover;
- Thread the cables through the rubber seal on the underside of the case;
- Connect your network cable with power to the PoE-in Ethernet port, and extend it through the PoE-out ports;
- Connect the cable to the next device or another GPeRx4 unit;
- Open `http://192.168.88.1` in a web browser to start configuration. The username is "**admin**" and there is no password by default;
- Set up your password to secure the device.

## Powering

This device offers two distinct power supply options:

- The first Ethernet port is a PoE-in that supports 802.3bt and accepts 48-57 V DC;
- The two-pin connector accepts 24-57 V DC.

You can power an additional GPeRx4 unit through the two-pin connector. Connect the device to the two-pin connectors of another GPeRx4 unit, and set the "**Power I/O**" option in the SwOS Lite system to "Output". To enable this, the device itself must be powered through PoE-in.

:::warning
Ensure that the device's power consumption does not exceed the incoming power capacity of the power-feeding device, taking into account its current load.
:::

Max power consumption is 115 W. Ether2 to Ether4 provide 802.3af/at PoE-out, and the maximum total output is 2 A.

### Connecting to a PoE Adapter

- Connect the Ethernet cable from the device to the **PoE + DATA** port of the PoE adapter;
- Connect an Ethernet cable from your local network (LAN) to the PoE adapter;
- Connect the power cord to the adapter, and then plug the power cord into a power outlet.

Connecting the two-pin connector:

- Attach the positive wire to the + slot;
- Attach the negative wire to the - slot.

## Grounding

Connect the grounding wire to the RouterBOARD grounding wire attachment point. Then connect this wire to the base of the installation location, ensuring the connection meets grounding standards. The M4 grounding screws are not included.

## Mounting

The device is designed for outdoor use, and its IP rating is IP68. You can attach the device to a pole using the provided screw hole on the mounting bracket of the unit.

Use Cat5/6 cable.

*Mounting and configuration of this device should be done by a qualified person.*

## Extension slots and ports

- One PoE-in 802.3bt Gigabit Ethernet port;
- Three PoE-out 802.3af/at Gigabit Ethernet ports;
- One two-pin connector DC power input, 24-57 V DC.

## LED status

The device LED indication is visible only with the case open:

- DC-in status LED;
- DC-out status LED;
- Ethernet port active status LED;
- PoE-out status LED.

## Reset button

The reset button is located on the plate and can be used with the case open. Hold the button until the DC-in LED starts flashing, then release it to reset the configuration to default.

## Accessories

The package includes the following accessories:

- Mounting bracket with screw and dowel.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | GPeRx4 (GPER14i) |
| **CPU nominal frequency** | 200 MHz |
| **Switch chip model** | 88E6341 |
| **Storage** | 64 KB, Flash |
| **PoE-in** | 802.3bt |
| **PoE-in input voltage** | 48-57 V |
| **Two-pin terminal input voltage** | 24-57 V |
| **PoE-out ports** | Ether2-Ether4, 802.3af/at |
| **Low voltage PoE-out current limit** | 0.7 A |
| **High voltage PoE-out current limit** | 0.6 A |
| **Max total out** | 2 A |
| **10/100/1000 Ethernet ports** | 4 |
| **1G Ethernet ports with PoE-out** | 3 |
| **Max power consumption** | 115 W |
| **Max power consumption without attachments** | 4 W |
| **Max power per PoE-out port** | 30 W |
| **Dimensions** | 280 × 75 × 70 mm |
| **Operating temperature** | -40 °C to +70 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP68 |

![GPeRx4 enclosure dimensions, height 280 mm](./img/sliding_enclosure-01.webp)

![GPeRx4 enclosure with the direction arrow and width 75 mm](./img/sliding_enclosure-03.webp)

![GPeRx4 enclosure side view with dimensions 70 and 14.5 mm](./img/sliding_enclosure-02.webp)

For more information about this product, specification, and pictures, please visit our web page: https://mikrotik.com/product/gperx4

## Configuration

This device operates on the SwOS Lite operating system.

- Set your IP for PC to `192.168.88.2/24`;
- Connect your PC to any unused Ethernet port;
- Open `http://192.168.88.1` in a web browser. The default management address is `192.168.88.1`, the username is "**admin**" and there is no password (or, for some models, check user and wireless passwords on the sticker);
- Download the latest SwOS Lite software version from https://mikrotik.com/download;
- Upload the file in the "**Upgrade**" tab of the web browser, the device reboots after the upgrade;
- Set up your password to secure the device.

## Operating system support

The device runs SwOS Lite. The factory-installed version is listed in the SwOS Lite web interface. Other operating systems are not supported.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Federal Communication Commission Interference Statement

This equipment has been tested and found to comply with the limits for a Class B digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a residential installation.

![FCC logo](../img/fcc.badge.webp)

This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instructions, may cause harmful interference to radio communications. However, there is no guarantee that interference will not occur in a particular installation. If this equipment does cause harmful interference to radio or television reception, which can be determined by turning the equipment off and on, the user is encouraged to try to correct the interference by one or more of the following measures:

- Reorient or relocate the receiving antenna.
- Increase the separation between the equipment and receiver.
- Connect the equipment into an outlet on a circuit different from that to which the receiver is connected.
- Consult the dealer or an experienced radio/TV technician for help.

FCC Caution: Any changes or modifications not expressly approved by the party responsible for compliance could void the user’s authority to operate this equipment.

This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation.

Note: This unit was tested with shielded cables on the peripheral devices. Shielded cables must be used with the unit to ensure compliance.

## Innovation, Science and Economic Development Canada

This device contains license-exempt transmitter(s)/receiver(s) that comply with Innovation, Science, and Economic Development Canada’s license-exempt RSS(s). Operation is subject to the following two conditions: (1) This device may not cause interference. (2) This device must accept any interference, including interference that may cause undesired operation of the device.

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes: 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

This Class B digital apparatus complies with Canadian ICES-003.

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

## UKCA marking

![UKCA mark](../img/ukca.badge.webp)

## Eurasian Conformity Mark

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

Изготовитель: MikroTikls SIA, Aizkraukles iela 23, Riga, LV-1006, Латвия, support@mikrotik.com. Сделано в Китае, Латвии или Литве. Cм. на упаковке.

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу.

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](../img/eac.badge.webp)

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

La operacion de este equipo esta sujeta a las siguientes dos condiciones:

- Es posible que este equipo o dispositivo no cause interferencia perjudicial y.
- Este equipo debe aceptar cualquier interferencia, incluyendo la que pueda causar su operacion no deseada.

Fabricante: MikroTikls SIA, Unijas iela 2, Riga, LV-1039, Latvia.

País De Origen: Letonia; Lituania; China (Republica Popular); Estados Unidos De America; Mexico.

Por favor contacte a su distribuidor local para preguntas regionales específicas. La lista de importadores se puede encontrar en nuestra página de inicio – https://mikrotik.com/buy/latinamerica/mexico.

## CE Declaration of Conformity

Manufacturer: MikroTikls SIA, Unijas iela 2, Riga, Latvia, LV1039.

The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products
