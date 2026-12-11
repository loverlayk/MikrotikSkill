# GPeR

> User manual for the MikroTik GPeR: first-time setup, powering, ports, mounting, LEDs, accessories, specifications, safety warnings and regulatory compliance. Gigabit Passive Ethernet Repeater.

![GPeR](./img/api_gper.jpg)

## [GPeR](https://mikrotik.com/product/gper)

Gigabit Passive Ethernet Repeater. It extends an Ethernet cable by an additional hop (less than 100-150 m to regular network devices, and up to 210 m to another GPeR unit), up to 1,500 m. See the [GPeR product page](https://mikrotik.com/product/gper) for full specifications and brochures.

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

- Connect your network cable with power to the PoE-in Ethernet port, and extend it through PoE-out;
- Connect the cable to the next GPeR unit or the other device;
- Check the final device on the line for PoE compatibility, and use jumpers to manually disable PoE-out if not needed, see [Jumper usage](#jumper-usage).

## Powering

The device requires power on the Ethernet port:

- Ethernet port accepts passive PoE or 802.3af/at 24-57 V DC.

The power consumption under maximum load can reach 2 W.

The maximum allowed length of a Cat6 Ethernet cable between the GPeR and the power source or router is up to 100 m (up to 150 m with high-quality cable). The maximum allowed distance of a Cat6 cable between two GPeR devices is up to 210 m, depending on cable quality.

### Connecting to a PoE Adapter

- Connect the Ethernet cable from the device to the **PoE + DATA** port of the PoE adapter;
- Connect an Ethernet cable from your local network (LAN) to the PoE adapter;
- Connect the power cord to the adapter, and then plug the power cord into a power outlet.

### Jumper usage

If the destination device does not support PoE powering, you can disable the power passthrough manually by removing both jumpers on the "**PoE out**" side. This works only if "PoE in" is served by a passive PoE source, because an 802.3af/at switch will not be able to power the GPeR itself.

![GPeR with the jumpers removed from the PoE out side, horizontal jumper placement marked by an asterisk](./img/worddav1600ed06c220116c4db9e8f148bef5a9.webp)

When reattaching the jumpers, note the horizontal placement shown in the picture. When all four jumpers are connected, GPeR works in both directions.

## Mounting

The device is designed for indoor use, and its IP rating is IPX0. You can attach the device to a wall using the provided screw hole on the mounting bracket of the unit.

Use the [GPeR IP67 Case](https://mikrotik.com/product/gper_ip67_case) when you install the device outdoors.

![GPeR with the wall bracket, screw and dowel](./img/worddav2ee3cd8fdebf867728370649b352b02a.webp)

Use Cat5/6 cable.

*Mounting and configuration of this device should be done by a qualified person.*

## Extension slots and ports

- Two Gigabit Ethernet ports.

## LED status

The device has two LEDs that indicate the active status of each connected Ethernet port.

## Accessories

The package includes the following accessories:

- Mounting bracket with screw and dowel.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | GPeR |
| **10/100/1000 Ethernet ports** | 2 |
| **PoE-in** | 802.3af/at |
| **PoE-in input voltage** | 24-57 V |
| **PoE-out** | 802.3af/at |
| **Low voltage PoE-out current limit** | 2 A |
| **High voltage PoE-out current limit** | 0.7 A |
| **Operating temperature** | -40 °C to +70 °C |
| **IP rating** | IPX0, with the optional GPeR IP67 Case IP68 |

Dimensions are in millimeters.

![GPeR dimensions in millimeters, side and top views with PoE in and PoE out](./img/image2021-4-27_10-10-7.webp)

The IP68 case can be obtained separately, https://mikrotik.com/product/gper_ip67_case

![GPeR IP67 case dimensions in millimeters, 178.5 long](./img/image2021-4-27_10-16-8.webp)

For more information about this product, specification and pictures please visit our web page: https://mikrotik.com/product/gper

## MikroTik mobile app

![MikroTik mobile app icon](../img/worddavea6671dfbffe714b2f3abe6d04e7ad04.badge.webp)

![QR code for the MikroTik mobile app](../img/worddav90b536202301fa410028bd0e2ac949b9.badge.webp)

Use the MikroTik smartphone app to configure your routers in the field through GPeR, or to apply the most basic initial settings for your MikroTik home access points. Scan the QR code and choose your preferred OS.

## Federal Communication Commission Interference Statement

This equipment has been tested and found to comply with the limits for a Class B digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a residential installation.

![FCC logo](../img/fcc.badge.webp)

This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instructions, may cause harmful interference to radio communications. However, there is no guarantee that interference will not occur in a particular installation. If this equipment does cause harmful interference to radio or television reception, which can be determined by turning the equipment off and on, the user is encouraged to try to correct the interference by one of the following measures:

- Reorient or relocate the receiving antenna.
- Increase the separation between the equipment and receiver.
- Connect the equipment into an outlet on a circuit different from that to which the receiver is connected.
- Consult the dealer or an experienced radio/TV technician for help.

FCC Caution: Any changes or modifications not expressly approved by the party responsible for compliance could void the user's authority to operate this equipment.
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
