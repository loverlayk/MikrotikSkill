# Woobm-USB

> User manual for the MikroTik Woobm-USB: first-time setup, powering, specifications, safety warnings and regulatory compliance. The Woobm-USB is a WiFi-to-serial bridge that gives wireless access to RouterBOARD...

![Woobm-USB](./img/api_woobm-usb.webp)

## [Woobm-USB](https://mikrotik.com/product/woobm)

The Woobm-USB is a WiFi-to-serial bridge that gives wireless access to RouterBOARD devices with a USB port but no wireless interface. Plug it into any RouterBOARD USB port and it allows you to access the console of that device over wireless. It sets up as a wireless access point with a simple web interface, where you can access a full terminal to configure your router and configure the Woobm itself. It can also work as a wireless client: connect all the Woobm units to one AP in your server room and manage the routers through there. See the [Woobm-USB product page](https://mikrotik.com/product/woobm) for full specifications and brochures.

:::info
Woobm-USB is discontinued. The page is kept for devices already in use.
:::

## Safety Warnings

- Before you work on any MikroTik equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents.
- Ultimate disposal of this product should be handled according to all national laws and regulations.
- The Installation of the equipment must comply with local and national electrical codes.
- This product is intended to be installed indoors. Keep this product away from water, fire, humidity, or hot environments.
- Use only the power supply and accessories approved by the manufacturer.
- Read the installation instructions before connecting the system to the power source.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Please use this product with care and operate at your own risk!
- In the case of device failure, please disconnect it from power.
- It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed.

**Exposure to Radio Frequency Radiation:** This MikroTik equipment complies with the FCC, IC, and European Union radiation exposure limits set forth for an uncontrolled environment. This MikroTik device should be installed and operated no closer than 20 cm from your body, occupational user, or the general public.

## Quickstart

- Connect the Woobm-USB to the USB port of the RouterBOARD device. It takes power from that port;
- A wireless network with the SSID "**WoobmAP**" appears. Connect to it from a laptop or smartphone;
- Open `http://192.168.4.1` in a web browser;
- In the terminal, log in to the host RouterOS device. When the serial bridge works, "Connection successful!" appears above the terminal window;
- Change the default wireless password and the device password.

## Powering

The device accepts power from the USB port of the RouterBOARD device.

## First startup

Connect your Woobm-USB to the USB port. A wireless network with the SSID "**WoobmAP**" is created. Connect to the device and open the device IP address in a web browser.

The default Woobm-USB IP address is 192.168.4.1.

A device running RouterOS automatically mounts as a serial USB device and provides access after a successful login.

## Web interface

The web interface allows access to the serial port from devices with an 802.11b/g/n 2.4 GHz wireless module.

![Woobm-USB web interface Home page listing one neighbor device](./img/799px-woobm2.webp)

The default page of the web interface is "**Home**". From the home page you can connect to and configure RouterOS neighbor devices (MikroTik devices in the same network). Select a device IP address to establish a connection:

![Woobm-USB web interface Terminal tab with a RouterOS command line](./img/woobm3.webp)

When you open the "**Terminal**" tab, Woobm-USB tries to emulate the USB serial interface. On a successful attempt, the message "Connection successful!" appears above the terminal window. You can enter commands from the keyboard or use the key buttons to send commands through the USB serial interface.

"**Show keyboard**" brings up the keyboard on mobile devices. Extra buttons provide the keyboard keys that mobile devices lack.

Only one instance of the serial port bridge can be emulated at a time.

## Settings

The "**Settings**" tab provides basic configuration for the Woobm-USB device. The "**basic settings**" part provides serial port, button, LED, and general wireless settings.

![Woobm-USB web interface basic settings: serial port, button, LED and general wireless options](./img/woobm10.webp)

| Property | Description |
| --- | --- |
| **Identity** (*string*; Default: **MikroTik**) | Device identity is used for the DHCP client as the 'hostname' parameter when reporting it to the DHCP server and for neighbor discovery. |
| **Telnet port** (*integer*; Default: **23**) | Port used for incoming telnet requests. |
| **Baud-rate** (*integer*; Default: **115200**) | Baud rate used for serial communication. Should match the host device. |
| **Data bits** (Default: **8**) | Number of data bits in a serial frame. |
| **Parity** (Default: **None**) | Parity checking for the serial connection. |
| **Stopbits** (*integer*; Default: **1**) | Number of stop bits in a serial frame. |
| **Web conn. timeout** (*integer*; Default: **2400**) | Web connection timeout in seconds. |
| **WPS enabled** (*On/off*; Default: **On**) | Enables the WPS button function. |
| **Set the default settings with a button** (*On/off*; Default: **On**) | Allows the button to restore the default settings. |
| **Device greeting** (*On/off*; Default: **On**) | Shows the device greeting in the terminal. |
| **Force echo** (*On/off*; Default: **On**) | Forces echo of the entered characters. |
| **Ignore telnet commands** (*On/off*; Default: **On**) | Ignores telnet control commands. |
| **Status LEDs enabled** (*On/off*; Default: **On**) | Enables the status LEDs. |
| **802.11 mode** (Default: **default**) | Wireless mode of the device. |

The "**WiFi Station**" part provides wireless settings for Woobm-USB in client mode:

![Woobm-USB web interface WiFi Station settings with SSID, password and static IP fields](./img/woobm11.webp)

| Property | Description |
| --- | --- |
| **SSID** (*string*; Default: ) | SSID of a nearby access point, or use the scan function. |
| **Password** (*string*; Default: ) | WPA-PSK and WPA2-PSK. |
| **SSID MAC** (*MAC*; Default: ) | MAC address of the access point SSID. |
| **Station MAC** (*MAC*; Default: ) | MAC address of the station interface. |
| **IP address** (*IP*; Default: ) | Static IP address of the station interface. |
| **Gateway** (*IP*; Default: ) | Default gateway. |
| **Netmask** (*IP*; Default: ) | Subnet mask. |

The "**WiFi AP**" part provides wireless settings for Woobm-USB in Access Point mode:

![Woobm-USB web interface WiFi AP settings with SSID, channel, IP and DHCP range fields](./img/woobm12.webp)

| Property | Description |
| --- | --- |
| **SSID** (*string*; Default: ) | SSID of the Woobm-USB access point. |
| **Password** (*string*; Default: ) | WPA-PSK and WPA2-PSK. |
| **Channel** (Default: **6**) | Wireless channel used for the access point. |
| **Auth. mode** (Default: ) | Authentication mode of the access point. |
| **Hidden** (*On/Off*; Default: **Off**) | Hides the SSID from the beacon. |
| **Max conn** (*1 to 4*; Default: **4**) | Maximum allowed clients of the access point. |
| **Beacon interval** (*100 to 60000*; Default: **100**) | How often the access point broadcasts AP information. |
| **IP address** (*IP*; Default: **192.168.4.1**) | IP address of the access point interface. |
| **Gateway** (*IP*; Default: ) | Default gateway. |
| **Netmask** (*IP*; Default: ) | Subnet mask. |
| **AP MAC** (*MAC*; Default: ) | MAC address of the access point interface. |
| **DHCP Enabled** (*On/Off*; Default: **On**) | Enable or disable the DHCP server. |
| **IP range start** (*IP*; Default: **192.168.4.2**) | Start of the DHCP address range. |
| **IP range end** (*IP*; Default: **192.168.4.5**) | End of the DHCP address range. |
| **IP lease time** (Default: **120**) | DHCP lease time. |

## Upgrade firmware

Use the "**Upgrade firmware**" tab for a manual firmware upgrade. Firmware is available in the Product Support & Download section on our web page.

## Telnet access

You can use Telnet clients to access the serial port. Open the Woobm-USB address in a telnet client, and Woobm-USB forwards the serial port to the telnet client.

## Button functionality

The button enables WPS, resets the configuration, and sends a neighbor message (MNDP).

### WPS mode

If the button is pressed for less than 5 seconds, WPS mode is enabled. If a connection is made to the access point, the Woobm station configuration is saved and the old data is overwritten.

### Reset configuration

To reset the configuration:

1. Unplug Woobm from the USB port;
2. Press and hold the button;
3. Attach Woobm to the USB port while holding the button;
4. Wait until the red LED starts blinking;
5. Release the button.

The device is reset to the default configuration.

### Neighbor message

The neighbor message is sent automatically every minute. To send a message manually, hold the button for at least 5 seconds, until the LED stops blinking.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | Woobm-USB |
| **Frequency** | 2.4 GHz |
| **Wireless standards** | 802.11b/g/n |
| **Wireless modes** | Access point, station, bridge |
| **Interface** | USB 2.0 type-A |
| **Power source** | USB port of the host device |
| **Default IP address** | 192.168.4.1 |
| **Default SSID** | WoobmAP |

For more information about this product, specification and pictures please visit our web page: https://mikrotik.com/product/woobm

## Operating system support

The device supports Woobm software only. You can update it by uploading a newer `.bin` file through the web configuration page.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Federal Communication Commission Interference Statement

| Model | FCCID |
| --- | --- |
| Woobm-USB | TV7WBM |

This equipment has been tested and found to comply with the limits for a Class B digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a residential installation.

![FCC logo](../img/fcc.badge.webp)

This equipment generates, uses and can radiate radio frequency energy and, if not installed and used in accordance with the instructions, may cause harmful interference to radio communications. However, there is no guarantee that interference will not occur in a particular installation. If this equipment does cause harmful interference to radio or television reception, which can be determined by turning the equipment off and on, the user is encouraged to try to correct the interference by one of the following measures:

- Reorient or relocate the receiving antenna.
- Increase the separation between the equipment and receiver.
- Connect the equipment into an outlet on a circuit different from that to which the receiver is connected.
- Consult the dealer or an experienced radio/TV technician for help.

**FCC Caution:** Any changes or modifications not expressly approved by the party responsible for compliance could void the user's authority to operate this equipment.

This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation. This device and its antenna must not be co-located or operation in conjunction with any other antenna or transmitter.

This device is acting as slave/MASTER and operating in the 2.4 GHz (2412-2472 MHz) band.

**RF Exposure Information:** The EUT is compliance with SAR for general population/uncontrolled exposure limits in IC RSS-102 and had been tested in accordance with the measurement methods and procedures specified in IEEE 1528. This equipment should be installed and operated with minimum distance 20 cm between the radiator and your body.

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| Woobm-USB | 7442A-WBM |

This device complies with Industry Canada licence-exempt RSS standard(s). Operation is subject to the following two conditions: (1) this device may not cause interference, and (2) this device must accept any interference, including interference that may cause undesired operation of the device.

Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes : (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

This Class B digital apparatus complies with Canadian ICES-003.

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

**IMPORTANT: Exposure to Radio Frequency Radiation.**
This equipment complies with the IC radiation exposure limits set forth for an uncontrolled environment. This equipment should be installed and operated with a minimum distance of 20 cm between the radiator and any part of your body.
Cet équipement est conforme aux limites d'exposition au rayonnement IC définies pour un environnement non contrôlé. Cet équipement doit être installé et utilisé à une distance minimale de 20 cm entre le radiateur et toute partie de votre corps.

## UKCA marking

![UKCA mark](../img/ukca.badge.webp)

## Eurasian Conformity Mark

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2412-2472 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

Изготовитель: MikroTikls SIA, Aizkraukles iela 23, Riga, LV-1006, Латвия, support@mikrotik.com. Сделано в Китае, Латвии или Литве. Cм. на упаковке.

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](../img/eac.badge.webp)

## Norma Oficial Mexicana

Rango de frecuencia (potencia de salida máxima): 2412-2472 MHz (30 dBm). Los canales de frecuencia disponibles pueden variar según el modelo y la certificación del producto.

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

La operacion de este equipo esta sujeta a las siguientes dos condiciones:

- Es posible que este equipo o dispositivo no cause interferencia perjudicial y.
- Este equipo debe aceptar cualquier interferencia, incluyendo la que pueda causar su operacion no deseada.

Fabricante: MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia.

País De Origen: Letonia; Lituania; China (Republica Popular); Estados Unidos De America; Mexico.

Por favor contacte a su distribuidor local para preguntas regionales específicas. La lista de importadores se puede encontrar en nuestra página de inicio – https://mikrotik.com/buy/latinamerica/mexico.

## The National Commission for the State Regulation of Communications and Informatization by Ukraine

Виробник: MikroTikls SIA, Brivibas gatve 214i Рига, Латвія, LV1039.

Робоча частота (Максимальна вихідна потужність): 2412-2472 МГц (20 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

![CE mark](./img/worddav426ecf203ac703c225f5aebc506dc498.badge.webp)

Manufacturer: MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039.

Hereby, Mikrotīkls SIA declares that the Woobm-USB is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products

### Frequency bands terms of use

| **Frequency range (for applicable models)** | **Channels used** | **Maximum Output Power (EIRP)** | **Restriction** |
| --- | --- | --- | --- |
| 2412 - 2472 MHz | 1 - 13 | 20 dBm | Without any restriction to use in all EU Member States |

** It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed!*
