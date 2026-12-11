# PWR-LINE PRO

> User manual for the MikroTik PWR-LINE PRO (PL7510Gi): first-time setup, powering, ports, mounting, LEDs, accessories, specifications, safety warnings and regulatory compliance. The PWR-LINE PRO is a power-line...

![PWR-LINE PRO](./img/api_pl7510gi.webp)

## [PWR-LINE PRO](https://mikrotik.com/product/pl7510gi) (PL7510Gi)

The PWR-LINE PRO is a power-line adapter for places where your signal or your cable cannot reach. It establishes Ethernet connectivity over the regular electrical wiring by using the HomePlug AV 2 standard and supports 802.1q. It reaches up to 600 Mbit/s, against 100 Mbit/s on earlier PWR-LINE models, and is backwards compatible with the PL64xx and PL74xx series. It has no system software to configure and is ready to use. See the [PWR-LINE PRO product page](https://mikrotik.com/product/pl7510gi) for full specifications and brochures.

## Safety Warnings

- Before you work on any MikroTik equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents.
- This equipment is to be installed by trained and qualified personnel, as per these installation instructions. The installer is responsible for making sure that the Installation of the equipment is compliant with local and national electrical codes.
- Do not attempt to disassemble, repair, or modify the device.
- Use only the power supply and accessories approved by the manufacturer, and which can be found in the original packaging of this product.
- This product is intended to be installed indoors. Keep this product away from water, fire, humidity, or hot environments.
- The socket-outlet shall be installed near the equipment and shall be easily accessible.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Please use this product with care and operate at your own risk!
- In the case of device failure, please disconnect it from power. The fastest way to do so is by unplugging the adapter from the power outlet.

## Quickstart

1. Plug one PWR-LINE PRO device into a power socket;
2. Connect one of the LAN ports of your MikroTik router to the PWR-LINE PRO Ethernet port;
3. Plug another PWR-LINE PRO unit (or any other compatible device) somewhere in the same electrical circuit;
4. Use the sync button to connect the devices, and your local network is extended automatically, see [PWR connection button](#pwr-connection-button-sync);
5. PoE-out is available on the Ethernet port, off by default. Turn it on with the PoE switch if you need to power another MikroTik device, see [PoE switch](#poe-switch).

For the full 600 Mbit/s rate, the electrical sockets must be grounded. Devices on different electrical phases do not connect to each other.

## Mounting

The PWR-LINE PRO mounts on a wall with four provided screws:

1. Remove the center screw that holds the top cover, using a PH2 screwdriver;
2. Mark the four screw holes at the desired place on the wall;
3. Drill with a 5 mm drill bit for the dowel holes and insert the dowels by light tapping if necessary;
4. Mount the PWR-LINE PRO, close the top cover, and tighten the center screw with a force of 0.5-0.7 Nm;
5. Attach the provided 3M sticker to the cover center screw.

![PWR-LINE PRO housing with a screw in a recess marked by an arrow](./img/worddav13b07ccc36495505f1c37c0ba209610c.webp)

## Powering

The device takes power from the wall socket it is plugged into:

- AC input 100-240 V.

The power consumption under maximum load can reach 5 W, and 14 W with PoE-out.

## PoE output

The Ethernet port provides passive PoE-out to power another MikroTik device. The output is off by default, with a low-voltage current limit of 350 mA and a maximum total output of 350 mA. Set the PoE switch to the ON position to enable it.

:::warning
Check the input power rating of the powered device before you enable PoE-out. The adapter supplies a limited 350 mA.
:::

## Extension slots and ports

- One Gigabit Ethernet port, supporting passive PoE-out (off by default).

## Buttons and LED lights

### PWR connection button (sync)

![PWR-LINE PRO connectors: power socket and Ethernet port, arrow at the sync button](./img/worddav08d9ca6f6be1797a7cabf822647ed3a5.webp)

- Hold 0.5-3 seconds. The device tries to communicate with another PWR-LINE PRO device for 120 seconds. A blinking amber LED indicates search mode. Do the same on the other PWR device so they synchronize. Press the button again to cancel the search.
- Hold 5-8 seconds. The device generates a new security key. Use this to remove a PWR-LINE PRO device from an existing PWR network.
- Hold 10-15 seconds. Resets all PWR related settings.
- If pairing fails, hold the sync button for 5-8 seconds to generate a new network key, then try to pair again with a 0.5-3 second hold.

### LED lights

![PWR-LINE PRO indicator panel with LEDs numbered 1 to 4 and the PoE ON slot numbered 5](./img/worddav276f95c1532ccfd4e70dc72d0fcb54ed.webp)

- Blue LED indicates that the device is powered on.
- Amber LED indicates that the device is paired. A blinking amber LED indicates search mode, activated with the sync button.
- Green LED indicates Ethernet port connectivity.
- Red LED indicates that PoE is active.

### PoE switch

The PoE switch is OFF by default. Use a standard ballpoint pen to change its position. The red light indicates that PoE is active.

## Accessories

The package includes the following accessories:

- K-62 fastening set;
- IEC C5 power cord.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | PL7510Gi |
| **AC input range** | 100-240 V |
| **PLC chipset** | QCA7550 |
| **10/100/1000 Ethernet ports** | 1 |
| **PoE-out** | Passive PoE, low voltage current limit 350 mA |
| **Max total out** | 350 mA |
| **Max power consumption** | 14 W |
| **Max power consumption without attachments** | 5 W |
| **Operating temperature** | -40 °C to +60 °C |
| **Max data rate** | Up to 600 Mbit/s |

For more information about this product, specification and pictures please visit our web page: https://mikrotik.com/product/pl7510gi

## Operating system support

The PWR-LINE PRO has no operating system of its own and needs no configuration. It appears to the host device as an Ethernet interface.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Federal Communication Commission Interference Statement

![FCC logo](../img/fcc.badge.webp)

This equipment has been tested and found to comply with the limits for a Class B digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a residential installation.

This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instructions, may cause harmful interference to radio communications. However, there is no guarantee that interference will not occur in a particular installation. If this equipment does cause harmful interference to radio or television reception, which can be determined by turning the equipment off and on, the user is encouraged to try to correct the interference by one or more of the following measures:

- Reorient or relocate the receiving antenna.
- Increase the separation between the equipment and receiver.
- Connect the equipment into an outlet on a circuit different from that to which the receiver is connected.
- Consult the dealer or an experienced radio/TV technician for help.

**FCC Caution:** Any changes or modifications not expressly approved by the party responsible for compliance could void the user's authority to operate this equipment.

This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation.

Note: This unit was tested with shielded cables on the peripheral devices. Shielded cables must be used with the unit to ensure compliance.

## Innovation, Science and Economic Development Canada

This device complies with Industry Canada's licence-exempt RSS standard(s). Operation is subject to the following two conditions: (1) this device may not cause interference, and (2) this device must accept any interference, including interference that may cause undesired operation of the device.

Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes : (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

## UKCA marking

![UKCA mark](../img/ukca.badge.webp)

## Eurasian Conformity Mark

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

Изготовитель: MikroTikls SIA, Aizkraukles iela 23, Riga, LV-1006, Латвия, support@mikrotik.com. Сделано в Китае, Латвии или Литве. Cм. на упаковке.

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](../img/eac.badge.webp)

## Norma Oficial Mexicana

La operacion de este equipo esta sujeta a las siguientes dos condiciones:

- Es posible que este equipo o dispositivo no cause interferencia perjudicial y.
- Este equipo debe aceptar cualquier interferencia, incluyendo la que pueda causar su operacion no deseada.

Fabricante: MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia.

País De Origen: Letonia; Lituania; China (Republica Popular); Estados Unidos De America; Mexico.

Por favor contacte a su distribuidor local para preguntas regionales específicas. La lista de importadores se puede encontrar en nuestra página de inicio – https://mikrotik.com/buy/latinamerica/mexico.

## CE Declaration of Conformity

Manufacturer: MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039.

The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products
