# GPEN21

> User manual for the MikroTik GPEN21: first-time setup, powering, ports, mounting, buttons, accessories, specifications, safety warnings and regulatory compliance. A smart power injector that serves as an advanced...

![GPEN21](./img/api_gpen21.jpg)

## [GPEN21](https://mikrotik.com/product/gpen21)

A smart power injector that serves as an advanced software controlled repeater. It powers your uplink devices over PoE and provides interface management and monitoring, GPEN link fault detection, VLAN support, SNMP reporting, and basic traffic shaping. See the [GPEN21 product page](https://mikrotik.com/product/gpen21) for full specifications and brochures.

## Safety Warnings

- Before you work on any MikroTik equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents. The installer should be familiar with network structures, terms, and concepts.
- Ultimate disposal of this product should be handled according to all national laws and regulations.
- The Installation of the equipment must comply with local and national electrical codes.
- This product is intended to be installed indoors. Keep this product away from water, fire, humidity, or hot environments.
- Use only the power supply and accessories approved by the manufacturer, and which can be found in the original packaging of this product.
- Read the installation instructions before connecting the system to the power source.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Please use this product with care and operate at your own risk!
- In the case of device failure, please disconnect it from power. The fastest way to do so is by unplugging the power plug from the power outlet.
- It is the customer's responsibility to follow local country regulations. All MikroTik devices must be professionally installed.

## Quickstart

- Remove the cover screw with a PH2 screwdriver and remove the cover;
- Drill the holes, insert the dowels if needed, and attach the unit to the wall with screws;
- Plug in the Ethernet cable that goes to the unit you will power;
- Plug in the power source for the GPEN21;
- Re-attach the cover, secure it with the screw, and cover the screw location with the sticker;
- Open `http://192.168.88.1` in a web browser to start configuration. The username is "**admin**" and there is no password by default;
- Set up your password to secure the device.

## Powering

The device accepts power from a direct-input power jack (5.5 mm outside and 2 mm inside, female, pin positive plug) 12-57 V DC, or from PoE-in on the Ethernet port.

The maximum power consumption is 30 W, and 3 W without attachments.

## Power output

The device supports PoE-out on the Ethernet port located under the cover. You can power MikroTik devices that support passive powering through Ethernet. Ether2 provides passive PoE up to 57 V, with a low-voltage current limit of 850 mA and a high-voltage current limit of 625 mA.

GPEN21 has an Ethernet and SFP port for fiber connectivity. You can use GPEN21 to power the optical module for the uplink to the provider, **or to provide PoE** to power the Ethernet uplink to the provider (using GPeR and/or netPower products). You cannot use both at the same time.

## Mode button

The mode button can be configured in RouterOS to execute a user-supplied script. You can also disable it.

## Mounting

**Step 1:**

- Remove the cover screw using a PH2 screwdriver;
- Remove the cover to access the mounting points.

**Step 2:**

- Drill the holes using a drill bit;
- Insert the dowels if needed;
- Attach the unit to the wall and secure it with screws.

Step 1. Step 2.

![GPEN21 mounting steps 1 and 2 with numbered callouts for screws and wall holes](./img/worddav364d05ed132147ae43ef8e6d7628fe62.webp)

**Step 3:**

- Plug in the Ethernet cable that goes to the unit you will power;
- Plug in the power source for the GPEN21;
- The outgoing Ethernet cable can be guided through position A or B for a cable leading into the wall.

**Step 4:**

- Re-attach the cover;
- Secure the cover with the screw;
- Use the sticker to cover the screw location.

![GPEN21 mounting steps 3 and 4 with numbered callouts for cable connection and cover](./img/worddavd319029085f922f16db5a41d29647bd0.webp)

Step 3. Step 4.

When mounting on the wall, ensure that the cable feed is pointing downwards.

## Reset button and backup firmware

The GPEN21 has a built-in backup SwOS firmware that can be loaded in case the standard firmware breaks or an upgrade fails:

- Holding the reset button for a few seconds while the device is booting resets the configuration and loads the backup firmware. The reset button is located behind the front cover;
- After loading the backup firmware, connect to `192.168.88.1` (or an address leased from a DHCP server) in a web browser and install the new SwOS firmware.

## Extension slots and ports

- Two 10/100/1000 Ethernet ports;
- One 1G Ethernet port with PoE-out;
- One SFP port.

## Accessories

The package includes the following accessories:

- K-62 screw kit, which includes four screws and dowels for mounting on the wall.

You can check SFP module compatibility in the [MikroTik wired interface compatibility](/docs/wired-connections/mikrotik-wired-interface-compatibility) table.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | GPEN21 |
| **Switch chip model** | 88E6341 |
| **Operating system** | SwOS Lite |
| **Number of DC inputs** | 2 (DC jack, PoE-in) |
| **Input voltage** | 12-57 V, passive PoE or 802.3af/at |
| **DC jack input voltage** | 12-57 V |
| **PoE-in** | 802.3af/at |
| **PoE-in input voltage** | 12-57 V |
| **PoE-out ports** | Ether2 |
| **PoE out** | Passive PoE up to 57 V |
| **Low voltage PoE-out current limit** | 850 mA |
| **High voltage PoE-out current limit** | 625 mA |
| **Max total out** | 850 mA |
| **10/100/1000 Ethernet ports** | 2 |
| **1G Ethernet ports with PoE-out** | 1 |
| **SFP ports** | 1 |
| **Max power consumption** | 30 W |
| **Max power consumption without attachments** | 3 W |
| **Cooling type** | Passive |
| **Mode button** | Yes |
| **Operating temperature** | -20 °C to +70 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP20 |

For more information about this product, specification and pictures please visit our web page: https://mikrotik.com/product/gpen21

## Operating system support

The device runs SwOS Lite. The factory-installed version is listed in the SwOS Lite web interface. Other operating systems are not supported.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Federal Communication Commission Interference Statement

This equipment has been tested and found to comply with the limits for a Class B digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a residential installation.

![FCC logo](../img/fcc.badge.webp)

This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instructions, may cause harmful interference to radio communications. However, there is no guarantee that interference will not occur in a particular installation. If this equipment does cause harmful interference to radio or television reception, which can be determined by turning the equipment off and on, the user is encouraged to try to correct the interference by one of the following measures:

- Reorient or relocate the receiving antenna.
- Increase the separation between the equipment and receiver.
- Connect the equipment into an outlet on a circuit different from that to which the receiver is connected.
- Consult the dealer or an experienced radio/TV technician for help.

**FCC Caution:** Any changes or modifications not expressly approved by the party responsible for compliance could void the user's authority to operate this equipment.

This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation.

Note: This unit was tested with shielded cables on the peripheral devices. Shielded cables must be used with the unit to ensure compliance.

## Innovation, Science and Economic Development Canada

This device complies with Industry Canada licence-exempt RSS standard(s). Operation is subject to the following two conditions: (1) this device may not cause interference, and (2) this device must accept any interference, including interference that may cause undesired operation of the device.

Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes: (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

This Class B digital apparatus complies with Canadian ICES-003.

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

## UKCA marking

![UKCA mark](../img/ukca.badge.webp)

## Eurasian Conformity Mark

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

Изготовитель: MikroTikls SIA, Aizkraukles iela 23, Riga, LV-1006, Латвия, support@mikrotik.com. Сделано в Китае, Латвии или Литве. Cм. на упаковке.

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](../img/eac.badge.webp)

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

La operacion de este equipo esta sujeta a las siguientes dos condiciones:

- Es posible que este equipo o dispositivo no cause interferencia perjudicial y.
- Este equipo debe aceptar cualquier interferencia, incluyendo la que pueda causar su operacion no deseada.

Fabricante: MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia.

País De Origen: Letonia; Lituania; China (Republica Popular); Estados Unidos De America; Mexico.

Por favor contacte a su distribuidor local para preguntas regionales específicas. La lista de importadores se puede encontrar en nuestra página de inicio – https://mikrotik.com/buy/latinamerica/mexico.

## CE Declaration of Conformity

Manufacturer: MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039.

The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products
