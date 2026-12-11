# APA-1

> User manual for the MikroTik APA-1: powering, mounting, accessories, specifications, safety warnings and regulatory compliance. APA-1 is an automotive power adapter with overvoltage protection and other safety...

![APA-1](./img/api_apa-1.jpg)

## [APA-1](https://mikrotik.com/product/apa_1)

APA-1 is an automotive power adapter with overvoltage protection and other safety features to protect your LtAP and other devices from aggressive vehicle environments. See the [APA-1 product page](https://mikrotik.com/product/apa_1) for full specifications and brochures.

## Safety Warnings

- Before you work on any MikroTik equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents. The installer should be familiar with network structures, terms, and concepts.
- This equipment is to be installed by trained and qualified personnel, as per these installation instructions. The installer is responsible for making sure, that the Installation of the equipment is compliant with local and national electrical codes. Do not attempt to disassemble, repair, or modify the device.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Please use this product with care and operate at your own risk!
- In the case of device failure, please disconnect it from power.

## Powering

The device accepts power from a 3-pin terminal DC input:

- Minimum input voltage 12 V;
- Maximum input voltage 48 V;
- Maximum power consumption with attachment 100 W.

## Installation

Input and output connection scheme:

- GND — negative DC terminal;
- IN — positive DC terminal;
- EN — enable the voltage-down converter. High level (9-60 V DC) switches it on, low level (0-1.2 V DC) switches it off. You can connect it to the vehicle ignition to enable the converter. By default, the jumper enables the voltage-down converter.

![APA-1 block diagram with input, protection, filter, DC/DC converter and 5 V, 12 V, 24 V, pass and out outputs](./img/image-2024-3-1_11-35-3.webp)

- PASS — pass-through mode, the input voltage after the protection circuit. The EN input does not affect the PASS output. You can use the OUT and PASS outputs at the same time, but the 3 A input fuse limits the current, so the output power budget depends on the input voltage level.

Voltage selection jumper scheme:

![APA-1 voltage selection jumper positions for 5 V, 12 V and 24 V](./img/image-2024-3-1_11-43-25.webp)

Place the jumpers according to the picture for the required voltage.

## Mounting

- Use the provided steel bracket to attach the device to the wall, then secure the device in the bracket;
- Dimensions 86 × 16 × 31 mm;
- Operating temperature -40 °C to +85 °C.

![APA-1 with wall bracket, screw and dowel](./img/image-2024-3-1_11-17-53.webp)

## Accessories

The package includes:

- Fastening set.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | APA-1 |
| **Number of DC inputs** | 1 (3-pin terminal) |
| **Minimum input voltage** | 12 V |
| **Maximum input voltage** | 48 V |
| **Max power consumption** | 100 W, with attachment |
| **Cooling type** | Passive |
| **Dimensions** | 86 × 16 × 31 mm |
| **Operating temperature** | -40 °C to +85 °C |
| **Certification** | CE, E-MARK, EAC, ROHS |
| **IP rating** | IP20 |

For more information about this product, specification and pictures please visit our web page: https://mikrotik.com/product/apa_1

## Symbols on the Product

![APA-1 top view with input 12-48 VDC label, CE mark and symbols](./img/image-2024-3-1_11-45-43.webp)

The following symbols may appear on the product:

- Surface may get hot.
- CE marking.
- Do not dispose of electronic equipment as unsorted municipal waste. Please use a separate collection facility or contact the supplier from which this instrument was purchased.

![WEEE crossed-out wheeled bin symbol](../img/worddav52c4293afc9b44bc001266abd48299fe.badge.webp)

## Federal Communication Commission Interference Statement

This equipment has been tested and found to comply with the limits for a Class A digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a commercial installation.

![FCC logo](../img/fcc.badge.webp)

This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instruction manual, may cause harmful interference to radio communications. Operation of this equipment in a residential area is likely to cause harmful interference in which case the user will be required to correct the interference at his own expense.

**FCC Caution:** Any changes or modifications not expressly approved by the party responsible for compliance could void the user's authority to operate this equipment.

This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation. This device and its antenna must not be co-located or operation in conjunction with any other antenna or transmitter.

## Innovation, Science and Economic Development Canada

This device complies with Industry Canada licence-exempt RSS standard(s). Operation is subject to the following two conditions: (1) this device may not cause interference, and (2) this device must accept any interference, including interference that may cause undesired operation of the device.

Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes : (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

This Class A digital apparatus complies with Canadian ICES-003.

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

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

![CE mark](../img/image2020-8-6_14-52-54.badge.webp)

Manufacturer: MikroTikls SIA, Unijas iela 2, Riga, Latvia, LV1039.

The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products
