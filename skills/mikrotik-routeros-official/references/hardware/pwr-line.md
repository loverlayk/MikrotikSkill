# PWR-LINE

> User manual for the MikroTik PWR-LINE: first-time setup, powering, buttons, specifications, safety warnings and regulatory compliance. The PWR-LINE is a power adapter with a built-in USB cable and PWR-LINE support,...

:::info[This article covers]

- **[PWR-LINE EU](https://mikrotik.com/product/pwr_line_eu)** (PL7400), Type C power plug
- **[PWR-LINE US](https://mikrotik.com/product/pwr_line_us)** (PL6400), Type A power plug

:::

![PWR-LINE](./img/api_pwr-line.webp)

The PWR-LINE is a power adapter with a built-in USB cable and PWR-LINE support, for MikroTik products with a microUSB port, such as hAP mini or hAP lite. When you plug it into an electrical outlet and connect the USB cable to power your device, it forms an Ethernet connection with another PWR-LINE compatible device further in your premises, over the regular electrical wiring, by using the HomePlug AV standard. You can install more PWR-LINE devices to further build your network.

## Safety Warnings

- Before you work on any MikroTik equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents.
- This equipment is to be installed by trained and qualified personnel, as per these installation instructions. The installer is responsible for making sure that the Installation of the equipment is compliant with local and national electrical codes.
- Do not attempt to disassemble, repair, or modify the device.
- Use only the power supply and accessories approved by the manufacturer, and which can be found in the original packaging of this product.
- The socket-outlet shall be installed near the equipment and shall be easily accessible.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Please use this product with care and operate at your own risk!
- In the case of device failure, please disconnect it from power. The fastest way to do so is by unplugging the adapter from the power outlet.

## Quickstart

1. Plug one PWR-LINE device into a power socket;
2. Connect the built-in USB cable to the microUSB port of a supported MikroTik router;
3. Plug another PWR-LINE unit (or any other compatible device) somewhere in the same electrical circuit;
4. Use the sync button to connect the devices, and your local network is extended automatically, see [PWR connection button](#pwr-connection-button-sync);
5. The device appears as an additional Ethernet interface in your router configuration interface.

Give the connection time to establish. Devices on different electrical phases do not connect to each other.

## Powering

The device takes power directly from the 100-230 V ~ 50/60 Hz wall socket it is plugged into. The power consumption under maximum load can reach 5 W.

The connection is limited to 100 Mbit/s, max.

## Buttons and jumpers

### PWR connection button (sync)

- Hold 0.5-3 seconds. The device tries to communicate with another PWR-LINE device for 120 seconds. A blinking orange LED indicates search mode. Do the same on the other PWR device so they synchronize. Press the button again to cancel the search.
- Hold 5-8 seconds. The device generates a new security key. Use this to remove a PWR-LINE device from an existing PWR network.
- Hold 10-15 seconds. Resets all PWR related settings.

## Specifications

| Parameter | PWR-LINE EU | PWR-LINE US |
| --- | --- | --- |
| **Product code** | PL7400 | PL6400 |
| **Power plug** | Type C | Type A |
| **AC input range** | 100-240 V | 100-240 V |
| **PLC chipset** | AR7420 | QCA6410 |
| **Operating temperature** | -20 °C to +60 °C | -20 °C to +60 °C |
| **Max data rate** | 100 Mbit/s | 100 Mbit/s |

For more information about this product, specification and pictures please visit our web pages: https://mikrotik.com/product/pwr_line_eu and https://mikrotik.com/product/pwr_line_us

## Operating system support

The PWR-LINE adapter has no operating system of its own and needs no configuration. It appears to the host device as an Ethernet interface.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Federal Communication Commission Interference Statement

This equipment has been tested and found to comply with the limits for a Class B digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a residential installation.

![FCC logo](../img/fcc.badge.webp)

This equipment generates, uses and can radiate radio frequency energy and, if not installed and used in accordance with the instructions, may cause harmful interference to radio communications. However, there is no guarantee that interference will not occur in a particular installation. If this equipment does cause harmful interference to radio or television reception, which can be determined by turning the equipment off and on, the user is encouraged to try to correct the interference by one of the following measures:

- Reorient or relocate the receiving antenna.
- Increase the separation between the equipment and receiver.
- Connect the equipment into an outlet on a circuit different from that to which the receiver is connected.
- Consult the dealer or an experienced radio/TV technician for help.

**FCC Caution:** Any changes or modifications not expressly approved by the party responsible for compliance could void the user's authority to operate this equipment.

This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation. This device and its antenna must not be co-located or operation in conjunction with any other antenna or transmitter.

## Innovation, Science and Economic Development Canada

This device complies with Industry Canada licence-exempt RSS standard(s). Operation is subject to the following two conditions: (1) this device may not cause interference, and (2) this device must accept any interference, including interference that may cause undesired operation of the device.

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
