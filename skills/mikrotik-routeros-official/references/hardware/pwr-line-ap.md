# PWR-LINE AP

> User manual for the MikroTik PWR-LINE AP: first-time setup, powering, ports, buttons, specifications, safety warnings and regulatory compliance. The PWR-LINE AP is a small wireless access point with a single Ethernet...

:::info[This article covers]

- **[PWR-LINE AP (EU plug)](https://mikrotik.com/product/pwr_line_ap)** (PL7411-2nD), Type C power plug
- **[PWR-LINE AP (US plug)](https://mikrotik.com/product/pwr_line_ap_us_plug)** (PL6411-2nD), Type A power plug

:::

![PWR-LINE AP](./img/api_pwr-line-ap.webp)

The PWR-LINE AP is a small wireless access point with a single Ethernet port, a built-in 2.4 GHz 802.11b/g/n WiFi access point, and integrated PWR-LINE support. It is an accessory to your existing network for places where your signal or your cable cannot reach, for example homes with thick walls. Plug the main unit into one of the LAN ports of your MikroTik router and add another one further in your premises. The units link together through the power lines, so you extend wireless coverage without installing LAN cables. You can install up to eight PWR-LINE devices. See the [PWR-LINE AP product page](https://mikrotik.com/product/pwr_line_ap) for full specifications and brochures.

## Safety Warnings

- Before you work on any MikroTik equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents.
- This equipment is to be installed by trained and qualified personnel, as per these installation instructions. The installer is responsible for making sure that the Installation of the equipment is compliant with local and national electrical codes.
- Do not attempt to disassemble, repair, or modify the device.
- Use only the power supply and accessories approved by the manufacturer, and which can be found in the original packaging of this product.
- This product is intended to be installed indoors. Keep this product away from water, fire, humidity, or hot environments.
- The socket-outlet shall be installed near the equipment and shall be easily accessible.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Please use this product with care and operate at your own risk!
- In the case of device failure, please disconnect it from power. The fastest way to do so is by unplugging the adapter from the power outlet.
- It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed.

:::danger
The device is configured as a bridge to extend your LAN network. By default, it has no password and no firewall, and must not be connected directly to the internet without configuring it accordingly.
:::

## Quickstart

1. Plug one PWR-LINE AP device into a power socket;
2. The main device should be plugged into one of the LAN ports of the router;
3. Place other PWR-LINE AP devices in any sockets in the same power circuit, up to eight devices;
4. Use the WinBox "**Neighbors**" tab to discover the addresses of the PWR-LINE units;
5. There is no password by default, so you are logged in automatically (or, for some models, check user and wireless passwords on the sticker). Set up your WiFi password and your country, to make sure local regulations are observed;
6. To pair devices over the electrical lines, see [Sync button](#sync-button).

## Powering

The device takes power directly from the 100-240 V ~ 50/60 Hz wall socket it is plugged into. The power consumption under maximum load can reach 7 W.

## Extension slots and ports

- One 10/100 Ethernet port, supporting automatic cross/straight cable correction (Auto MDI/X), so you can use either straight or cross-over cables for connecting to other network devices;
- Integrated Wireless 2.4 GHz 802.11b/g/n with onboard PIF antennas, max gain 1.5 dBi.

## Reset button

- Hold the button before powering on the device, and at power-up the button forces the backup boot loader to load. Continue holding the button for the other two functions.
- Release the button when the green LED starts flashing, to reset RouterOS configuration. To not load the backup boot loader, start holding the button after power is already applied.
- Release the button after the LED is no longer flashing (about 20 seconds) to make the device look for Netinstall servers (required for reinstalling RouterOS over the network).

Regardless of the option used, the system loads the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Sync button

- Hold 0.5-3 seconds. The device tries to communicate with another PWR-LINE device for 120 seconds. A blinking orange LED indicates search mode. Do the same on the other PWR device so they synchronize. Press the button again to cancel the search. You can also set the security keys manually in RouterOS settings.
- Hold 5-8 seconds. The device generates a new security key. Use this to remove a PWR-LINE device from an existing PWR network.
- Hold 10-15 seconds. Resets all PWR related settings.

## Mode button

The mode button can be configured from RouterOS to execute a user-supplied script. You can also disable it.

## Notice

- The 5.470-5.725 GHz frequency band is not allowed for commercial use.
- If WLAN devices work with different ranges than the above regulations, a customized firmware version from the manufacturer or supplier must be applied to the end-user equipment, and the end-user must be prevented from reconfiguration.
- For outdoor usage, the end-user requires approval or a license from the NTRA.
- A datasheet for any device is available on the official manufacturer website.
- Products with the letters "EG" at the end of their serial number have their wireless frequency range limited to 2.400-2.4835 GHz, and the TX power limited to 20 dBm (EIRP).
- Products with the letters "EG" at the end of their serial number have their wireless frequency range limited to 5.150-5.250 GHz, and the TX power limited to 23 dBm (EIRP).
- Products with the letters "EG" at the end of their serial number have their wireless frequency range limited to 5.250-5.350 GHz, and the TX power limited to 20 dBm (EIRP).

The device must have a lock package (firmware version from the manufacturer) applied to the end-user equipment to prevent the end-user from reconfiguration. The product is marked with the country code "-EG". Update the device to the latest version to ensure compliance with local authority regulations. It is the end user's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | PL7411-2nD (EU plug), PL6411-2nD (US plug) |
| **Architecture** | MIPSBE |
| **CPU** | QCA9533, 1 core, 650 MHz |
| **PLC chipset** | AR7420 |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 64 MB |
| **Storage** | 16 MB, Flash |
| **10/100 Ethernet ports** | 1 |
| **Wireless** | 2.4 GHz 802.11b/g/n, Wi-Fi 4, 2 chains, 300 Mbit/s |
| **Antenna gain** | 1.5 dBi |
| **AC input range** | 100-240 V, 50-60 Hz |
| **Max power consumption** | 7 W |
| **Dimensions** | 50 × 68 × 33 mm |
| **Operating temperature** | -20 °C to +60 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |

For more information about this product, specification and pictures please visit our web page: https://mikrotik.com/product/pwr_line_ap

## Operating system support

The device supports RouterOS. The specific factory-installed version is listed in **`/system resource`**. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Federal Communication Commission Interference Statement

FCC ID: TV7PL64112ND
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

IC: 7442A-PL64112ND This device complies with Industry Canada licence-exempt RSS standard(s). Operation is subject to the following two conditions: (1) this device may not cause interference, and (2) this device must accept any interference, including interference that may cause undesired operation of the device.
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes : (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

## UKCA marking

![UKCA mark](../img/ukca.badge.webp)

## Eurasian Conformity Mark

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

Изготовитель: MikroTikls SIA, Aizkraukles iela 23, Riga, LV-1006, Латвия, support@mikrotik.com. Сделано в Китае, Латвии или Литве. Cм. на упаковке.

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](../img/eac.badge.webp)

## Norma Oficial Mexicana

Rango de frecuencia (potencia de salida máxima): 2400-2483.5 MHz (30 dBm). Los canales de frecuencia disponibles pueden variar según el modelo y la certificación del producto.

La operacion de este equipo esta sujeta a las siguientes dos condiciones:

- Es posible que este equipo o dispositivo no cause interferencia perjudicial y.
- Este equipo debe aceptar cualquier interferencia, incluyendo la que pueda causar su operacion no deseada.

Fabricante: MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia.

País De Origen: Letonia; Lituania; China (Republica Popular); Estados Unidos De America; Mexico.

Por favor contacte a su distribuidor local para preguntas regionales específicas. La lista de importadores se puede encontrar en nuestra página de inicio – https://mikrotik.com/buy/latinamerica/mexico.

## The National Commission for the State Regulation of Communications and Informatization by Ukraine

Виробник: MikroTikls SIA, Brivibas gatve 214i Рига, Латвія, LV1039.

Робоча частота (Максимальна вихідна потужність): 2480-2483.5 МГц (20 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

Manufacturer: MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039.

Hereby, Mikrotīkls SIA declares that the radio equipment type PWR-LINE AP is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products

### Frequency bands terms of use

| Frequency range (for applicable models) | Channels used | Maximum Output Power (EIRP) | Restriction |
| --- | --- | --- | --- |
| 2400-2483.5 MHz | 1 - 13 | 20 dBm | Without any restriction to use in all EU Member States |

** It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed!*
