# CCR1036-8G-2S+-series

> User manual for the MikroTik CCR1036-8G-2S+-series: first-time setup, powering, mounting, LEDs, reset button, specifications, safety warnings and regulatory compliance. The CCR1036-8G-2S+ is an industrial-grade...

![CCR1036-8G-2S+ front panel](./img/api_ccr1036-8g-2s_.webp) ![CCR1036-8G-2S+ front panel with Ethernet and SFP+ ports](./img/image2020-3-2_15-25-24.webp)

:::info[This article covers]

- **[CCR1036-8G-2S+](https://mikrotik.com/product/CCR1036-8G-2Splus)**
- **[CCR1036-8G-2S+EM](https://mikrotik.com/product/CCR1036-8G-2SplusEM)**

:::

The CCR1036-8G-2S+ is an industrial-grade router with a 36-core CPU, in a 1U rackmount case with eight Gigabit Ethernet ports, two SFP+ cages for 10G, a serial console port and dual redundant power supplies. It supports both SFP (1.25G) and SFP+ (10G) modules.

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
- It is the customer's responsibility to follow local country regulations. All MikroTik devices must be professionally installed.
- This is a Class A product. In a domestic environment, this product might cause radio interference in which case the user might be required to take adequate measures.

## Quickstart

- Connect your PC to the **MGMT/BOOT** labeled port or the first Ethernet port;
- Connect the device to a power source;
- Configure the IP settings of your network card to `192.168.88.2/24`;
- Configuration should be made using **WebFig** in a web browser or the **WinBox** configuration tool https://mt.lv/winbox. **Multiple configuration methods are available to ensure accessibility;**
- Open `192.168.88.1` in a web browser to start setup. If the IP address is unavailable, use **WinBox** and choose the "**Neighbors**" tab to find the device. Proceed to connect using the MAC address. The username is "**admin**", and there is no password (or, for some models, check user and wireless passwords on the sticker);
- For a manual update of the device, visit mikrotik.com, select your model, and locate the required packages in the "Downloads" section;
- Upload downloaded packages to the **WebFig** or **WinBox** "**Files**" menu and reboot the device;
- By upgrading your RouterOS software to the latest version, you can ensure optimal performance, stability, and security updates;
- Set up your router password.

## Powering

The device has dual removable (hot-swap compatible) power supply units AC **⏦** 110-240V with standard IEC compatible sockets. Maximum power consumption of 73 W.

## Reset button

**Reset button**:

- Hold this button during boot time until the USER LED light starts flashing, release the button to reset RouterOS configuration.
- Hold the Reset button and power on your device (wait until the "USER" LED is blinking then stable "On", and when the "USER" LED is "Off" - release the Reset button) - the device is booting in BOOTP mode to reinstall RouterOS using [Netinstall](../../docs/getting-started/installation-and-upgrade/netinstall/). **The MGMT/BOOT Ethernet port is used for the Netinstall process.** See RouterOS documentation about using the Netinstall recovery utility.

Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Release the button before LED begins to flash, to only load backup RouterBOOT without resetting. This is useful for RouterBOOT debugging and recovery.

## Mounting

The device is designed to use indoors and it can be mounted in a rackmount enclosure using provided rack mounts, or it can be placed on the desktop. Use a Phillips screwdriver to attach rackmount ears on both sides of the device if designated use is for rackmount enclosure:

![Rackmount ear attached to the side of the device with four screws](../img/worddavdcbcfbfbb5384f30180de01126c4ad1d.webp)

- Attach rack ears to both sides of the device and tighten four screws to secure them in place, as shown on the picture to the right;
- Place the device in rackmount enclosure and align with the holes so that the device fits conveniently;
- Tighten screws to secure it in place.

 The device has no protection from water contamination. Install it in a dry and ventilated environment. Use Cat6 cables.

## LEDs

The device has four LED lights. PWR1/2 indicates which power supply is being used. FAULT indicates a problem with the cooling fans. USER can be configured in software.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | CCR1036-8G-2S+ / CCR1036-8G-2S+EM |
| **Architecture** | TILE |
| **CPU** | TLR4-03680, 36 cores, 1.2 GHz |
| **Operating system** | RouterOS, license 6 |
| **RAM** | 4 GB (CCR1036-8G-2S+), 8 GB (CCR1036-8G-2S+EM) |
| **Storage** | 1 GB, NAND |
| **MTBF** | Approximately 200,000 hours at 25 °C |
| **10/100/1000 Ethernet ports** | 8 |
| **SFP+ ports** | 2 |
| **Serial console port** | RJ45 |
| **Memory card** | microSD |
| **Number of AC inputs** | 2 |
| **AC input range** | 100-240 V |
| **Max power consumption** | 73 W |
| **Cooling type** | 2 fans |
| **Dimensions** | 443 × 193 × 44 mm |
| **Operating temperature** | -20 °C to +60 °C |

For more information about this product, specification and pictures please visit our web page: https://mikrotik.com/product/CCR1036-8G-2Splus

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## PCIe usage

M.2 Slot PCIe 4x, to install SSD please follow instructions:

1. Turn off device (unplug power cords);2. Unscrew 6 screws which hold CCR upper lid;
2. Open lid;
3. Unscrew screw which will hold SSD;
4. Insert SSD in m.2 slot;
5. Attach power cords and check does SSD properly initializing;
6. Screw back 6 lid screws.
Also please note, that by default you should use m.2 2280 form factor SSD.

The CCR1036 models have PCIe Gen 2.0 x4 connection to the M.2 slot.
Recommended are NVMe M.2 2280mm M key SSD disks with a capacity of up to 1TB.

![Electric shock hazard warning symbol](../img/worddavf8766f69b74dff1d087a9fa824cd1a00.badge.webp)

## Safety notice

Electric shock hazard. This equipment is to be serviced by trained personnel only.

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Federal Communication Commission Interference Statement

![FCC logo](../img/fcc.badge.webp)

This equipment has been tested and found to comply with the limits for a Class A digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a commercial installation.

This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instruction manual, may cause harmful interference to radio communications. Operation of this equipment in a residential area is likely to cause harmful interference in which case the user will be required to correct the interference at his own expense.

FCC Caution: Any changes or modifications not expressly approved by the party responsible for compliance could void the user's authority to operate this equipment.
This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation.
Note: This unit was tested with shielded cables on the peripheral devices. Shielded cables must be used with the unit to ensure compliance.

## Innovation, Science and Economic Development Canada

This device complies with Industry Canada's license-exempt RSS standard(s). Operation is subject to the following two conditions: (1) this device may not cause interference, and (2) this device must accept any interference, including interference that may cause undesired operation of the device.
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes: (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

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

Manufacturer: MikroTikls SIA, Unijas iela 2, Riga, Latvia, LV1039.

The full text of the EU Declaration of Conformity is available at the following internet address: https://mikrotik.com/products
