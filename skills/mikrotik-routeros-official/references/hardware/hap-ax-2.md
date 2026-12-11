# hAP ax²

> User manual for the MikroTik hAP ax² (C52iG-5HaxD2HaxD-TC): first-time setup, powering, ports, configuration, buttons, specifications, safety warnings and regulatory compliance. The Wi-Fi 6 (802.11ax) successor to...

![hAP ax²](./img/api_c52ig-5haxd2haxd-tc.jpg)

## [hAP ax²](https://mikrotik.com/product/hap_ax2) (C52iG-5HaxD2HaxD-TC)

The Wi-Fi 6 (802.11ax) successor to the hAP ac². It has PoE-in and PoE-out, dual-band 2x2 MIMO radios, 1 GB of RAM, a quad-core ARM CPU and five Gigabit Ethernet ports in a compact case. See the [hAP ax² product page](https://mikrotik.com/product/hap_ax2) for full specifications and brochures.

## Safety Warnings

- Before you work on any equipment, be aware of the hazards involved with electrical circuitry, and be familiar with standard practices for preventing accidents.
- Ultimate disposal of this product should be handled according to all national laws and regulations.
- The Installation of the equipment must comply with local and national electrical codes.
- This unit is intended to be installed in the rackmount. Please read the mounting instructions carefully before beginning installation. Failure to use the correct hardware or to follow the correct procedures could result in a hazardous situation to people and damage to the system.
- This product is intended to be installed indoors. Keep this product away from water, fire, humidity, or hot environments.
- Use only the power supply and accessories approved by the manufacturer, which can be found in the original packaging of this product.
- Read the installation instructions before connecting the system to the power source.
- We cannot guarantee that no accidents or damage will occur due to the improper use of the device. Please use this product with care and operate at your own risk!
- In the case of device failure, please disconnect it from power. The fastest way to do so is by unplugging the power plug from the power outlet.
- It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed.

**Exposure to Radio Frequency Radiation:** This MikroTik equipment complies with the FCC, IC, and European Union radiation exposure limits set forth for an uncontrolled environment. This MikroTik device should be installed and operated no closer than 20 centimeters from your body, occupational user, or the general public.

## Powering

- Number of DC inputs 2 (PoE-in, DC jack)
- PoE-in input Voltage 18-28 V
- DC jack input Voltage 12-28 V
- PoE-out Passive PoE Ether1, max out per port output (input &lt; 30 V): 600 mA
- Max total out 0.6 A
- Total output power 16.8 W
- Power adapter nominal voltage 24 V
- Power adapter nominal current 1.2 A
- Max power consumption (without attachments) 12 W
- Max power consumption 27 W

## Quickstart

- Ensure your Internet Service Provider (ISP) allows hardware changes and automatically assigns an IP address;
- Connect the ISP cable to the Ethernet1 port;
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
- Set up your wireless network password in the left field;
- Set up your router password in the bottom field.

## Configuration

RouterOS includes many configuration options in addition to what is described in this document. See the [RouterOS documentation](https://mt.lv/help) for an overview. If an IP connection is not available, use the **WinBox** tool (https://mt.lv/winbox) to connect to the MAC address of the device from the LAN side. All access from the Internet port is blocked by default.

For recovery, boot the device from the network, see [Buttons and jumpers](#buttons-and-jumpers).

## Extension slots and ports

- 5 individual 10/100/1000 Gigabit Ethernet ports, supporting automatic cross/straight cable correction (Auto MDI/X), so you can use either straight or cross-over cables for connecting to other network devices.

## Buttons and jumpers

The reset button has three functions:

- Hold this button during boot time until the green LED light starts flashing, release the button to reset RouterOS configuration.
- Keep holding the reset button until the LED turns solid, then release it to enable CAP mode. The device will then start searching for a CAPsMAN server.
- To reinstall RouterOS using the [Netinstall](../../docs/tags/netinstall/) utility, enter the device into BOOTP mode. Two booter options are available: the **Regular Booter** and the **Backup Booter**. It is recommended to verify both options in case one does not work.
  - **Regular Booter:** To enter etherboot mode, press the **Reset** button after powering on the device and waiting 1–2 seconds.
  - **Backup Booter:** Power off the device. Press and hold the **Reset** button, then power on the device. Wait for the **LED** sequence (blinking → steady → off), then release the button. The device will boot into **BOOTP** mode, ready for RouterOS reinstallation with **Netinstall**. Depending on the model, this may be indicated by the **USR, USER, System**, or **ACT** LED, or by the SFP port LED.

Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | C52iG-5HaxD2HaxD-TC |
| **Architecture** | ARM 64bit |
| **CPU** | IPQ-6010, 4 cores, 864 MHz |
| **Switch chip model** | IPQ-6010 |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 1 GB |
| **Storage** | 128 MB NAND |
| **MTBF** | Approximately 100'000 hours at 25 °C |
| **Wi-Fi speed** | AX1800 |
| **Wireless 2.4 GHz** | 802.11b/g/n/ax, 2x2, 4 dBi, Wi-Fi 6, 574 Mbit/s |
| **Wireless 5 GHz** | 802.11a/n/ac/ax, 2x2, 4.5 dBi, Wi-Fi 6, 1200 Mbit/s |
| **Ethernet** | 5 × 1G |
| **DC inputs** | 2 (DC jack, PoE-IN) |
| **DC jack input voltage** | 12-28 V |
| **PoE in** | Passive PoE |
| **PoE in voltage** | 18-28 V |
| **PoE-out ports** | Ether 1 |
| **PoE-out** | Passive PoE |
| **PoE-out max current** | 0.6 A |
| **PoE-out total power** | 16.8 W |
| **Max power consumption** | 27 W |
| **Max power consumption without attachments** | 12 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +50 °C |
| **IP rating** | IP20 |
| **Mode button** | Yes |
| **CPU temperature monitor** | Yes |
| **Certification** | CE, FCC, IC, EAC, ROHS |

For more information about this product, specifications and pictures please visit our web page: https://mikrotik.com/product/hap_ax2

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

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| C52iG-5HaxD2HaxD-TC-US | TV7C52-5AXD2AXD |

![FCC logo](../img/fcc.badge.webp)

This equipment has been tested and found to comply with the limits for a Class A digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a commercial installation.

This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instruction manual, may cause harmful interference to radio communications. Operation of this equipment in a residential area is likely to cause harmful interference in which case the user will be required to correct the interference at his own expense.

FCC Caution: Any changes or modifications not expressly approved by the party responsible for compliance could void the user’s authority to operate this equipment.

This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation.

Note: This unit was tested with shielded cables on the peripheral devices. Shielded cables must be used with the unit to ensure compliance.

**Exposure to Radio Frequency Radiation:** This MikroTik equipment complies with the FCC radiation exposure limits set forth for an uncontrolled environment. This MikroTik device should be installed and operated no closer than 38 centimeters from your body, occupational user, or the general public.

**FCC regulations restrict operation to indoor use only.**

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| C52iG-5HaxD2HaxD-TC-US | 7442A-C52AX |

This device contains license-exempt transmitter(s)/receiver(s) that comply with Innovation, Science, and Economic Development Canada’s license-exempt RSS(s). Operation is subject to the following two conditions: (1) This device may not cause interference. (2) This device must accept any interference, including interference that may cause undesired operation of the device.

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes: 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

This Class A digital apparatus complies with Canadian ICES-003.

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

The device for operation in the band 5150–5250 MHz is only for indoor use to reduce the potential for harmful interference to co-channel mobile satellite systems.

Les dispositifs fonctionnant dans la bande de 5 150 à 5 250 MHz sont réservés uniquement pour une utilisation à l'intérieur afin de réduire les risques de brouillage préjudiciable aux systèmes de satellites mobiles utilisant les mêmes canaux.

**Exposure to Radio Frequency Radiation:** This MikroTik equipment complies with the IC radiation exposure limits set forth for an uncontrolled environment. This MikroTik device should be installed and operated no closer than 38 centimeters from your body, occupational user, or the general public.

**Exposition aux rayonnements de radiofréquence :** cet équipement MikroTik est conforme aux limites d'exposition aux rayonnements IC définies pour un environnement non contrôlé. Cet appareil MikroTik doit être installé et utilisé à moins de 38 centimètres de votre corps, de l'utilisateur professionnel ou du grand public.

## UKCA marking

![UKCA mark](../img/ukca.badge.gif)

## CE Declaration of Conformity

| BG | С настоящото Mikrotīkls SIA декларира, че този тип радиосъоръжение C52iG-5HaxD2HaxD-TC е в съответствие с Директива 2014/53/ЕС. Цялостният текст на ЕС декларацията за съответствие може да се намери на следния интернет адрес: https://mikrotik.com/products |
| --- | --- |
| CS | Tímto Mikrotīkls SIA prohlašuje, že typ rádiového zařízení C52iG-5HaxD2HaxD-TC je v souladu se směrnicí 2014/53/EU. Úplné znění EU prohlášení o shodě je k dispozici na této internetové adrese: https://mikrotik.com/products |
| DA | Hermed erklærer Mikrotīkls SIA, at radioudstyrstypen C52iG-5HaxD2HaxD-TC er i overensstemmelse med direktiv 2014/53/EU. EU-overensstemmelseserklæringens fulde tekst kan findes på følgende internetadresse: https://mikrotik.com/products |
| DE | Hiermit erklärt Mikrotīkls SIA, dass der Funkanlagentyp C52iG-5HaxD2HaxD-TC der Richtlinie 2014/53/EU entspricht. Der vollständige Text der EU-Konformitätserklärung ist unter der folgenden Internetadresse verfügbar: https://mikrotik.com/products |
| EL | Με την παρούσα ο/η Mikrotīkls SIA, δηλώνει ότι ο ραδιοεξοπλισμός C52iG-5HaxD2HaxD-TC πληροί την οδηγία 2014/53/ΕΕ. Το πλήρες κείμενο της δήλωσης συμμόρφωσης ΕΕ διατίθεται στην ακόλουθη ιστοσελίδα στο διαδίκτυο: https://mikrotik.com/products |
| EN | Hereby, Mikrotīkls SIA declares that the radio equipment type C52iG-5HaxD2HaxD-TC is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products |
| ES | Por la presente, Mikrotīkls SIA declara que el tipo de equipo radioeléctrico C52iG-5HaxD2HaxD-TC es conforme con la Directiva 2014/53/UE. El texto completo de la declaración UE de conformidad está disponible en la dirección Internet siguiente: https://mikrotik.com/products |
| ET | Käesolevaga deklareerib Mikrotīkls SIA, et käesolev raadioseadme tüüp C52iG-5HaxD2HaxD-TC vastab direktiivi 2014/53/EL nõuetele. ELi vastavusdeklaratsiooni täielik tekst on kättesaadav järgmisel internetiaadressil: https://mikrotik.com/products |
| FI | Mikrotīkls SIA vakuuttaa, että radiolaitetyyppi C52iG-5HaxD2HaxD-TC on direktiivin 2014/53/EU mukainen. EU-vaatimustenmukaisuusvakuutuksen täysimittainen teksti on saatavilla seuraavassa internetosoitteessa: https://mikrotik.com/products |
| FR | Le soussigné, Mikrotīkls SIA, déclare que l'équipement radioélectrique du type C52iG-5HaxD2HaxD-TC est conforme à la directive 2014/53/UE. Le texte complet de la déclaration UE de conformité est disponible à l'adresse internet suivante: https://mikrotik.com/products |
| HR | Mikrotīkls SIA ovime izjavljuje da je radijska oprema tipa C52iG-5HaxD2HaxD-TC u skladu s Direktivom 2014/53/EU. Cjeloviti tekst EU izjave o sukladnosti dostupan je na sljedećoj internetskoj adresi: https://mikrotik.com/products |
| HU | Mikrotīkls SIA igazolja, hogy a C52iG-5HaxD2HaxD-TC típusú rádióberendezés megfelel a 2014/53/EU irányelvnek. Az EU-megfelelőségi nyilatkozat teljes szövege elérhető a következő internetes címen: https://mikrotik.com/products |
| IT | Il fabbricante, Mikrotīkls SIA, dichiara che il tipo di apparecchiatura radio C52iG-5HaxD2HaxD-TC è conforme alla direttiva 2014/53/UE. Il testo completo della dichiarazione di conformità UE è disponibile al seguente indirizzo Internet: https://mikrotik.com/products |
| IS | Hér með lýsir Mikrotīkls SIA því yfir að C52iG-5HaxD2HaxD-TC er í samræmi við grunnkröfur og aðrar kröfur, sem gerðar eru í tilskipun 2014/53/EU. Fullur texti ESB samræmisyfirlýsingar er að finna á eftirfarandi veffangi: https://mikrotik.com/products |
| LT | Aš, Mikrotīkls SIA, patvirtinu, kad radijo įrenginių tipas C52iG-5HaxD2HaxD-TC atitinka Direktyvą 2014/53/ES. Visas ES atitikties deklaracijos tekstas prieinamas šiuo interneto adresu: https://mikrotik.com/products |
| LV | Ar šo Mikrotīkls SIA deklarē, ka radioiekārta C52iG-5HaxD2HaxD-TC atbilst Direktīvai 2014/53/ES. Pilns ES atbilstības deklarācijas teksts ir pieejams šādā interneta vietnē: https://mikrotik.com/products |
| MT | B'dan, Mikrotīkls SIA, niddikjara li dan it-tip ta' tagħmir tar-radju C52iG-5HaxD2HaxD-TC huwa konformi mad-Direttiva 2014/53/UE. It-test kollu tad-dikjarazzjoni ta' konformità tal-UE huwa disponibbli f'dan l-indirizz tal-Internet li ġej: https://mikrotik.com/products |
| NL | Hierbij verklaar ik, Mikrotīkls SIA, dat het type radioapparatuur C52iG-5HaxD2HaxD-TC conform is met Richtlijn 2014/53/EU. De volledige tekst van de EU-conformiteitsverklaring kan worden geraadpleegd op het volgende internetadres: https://mikrotik.com/products |
| NO | Mikrotīkls SIA erklærer herved at utstyret C52iG-5HaxD2HaxD-TC er i samsvar med de grunnleggende krav og øvrige relevante krav i direktiv 2014/53/EU. Den fulle teksten til EU-samsvarserklæringen er tilgjengelig på følgende internettadresse: https://mikrotik.com/products |
| PL | Mikrotīkls SIA niniejszym oświadcza, że typ urządzenia radiowego C52iG-5HaxD2HaxD-TC jest zgodny z dyrektywą 2014/53/UE. Pełny tekst deklaracji zgodności UE jest dostępny pod następującym adresem internetowym: https://mikrotik.com/products |
| PT | O(a) abaixo assinado(a) Mikrotīkls SIA declara que o presente tipo de equipamento de rádio C52iG-5HaxD2HaxD-TC está em conformidade com a Diretiva 2014/53/UE. O texto integral da declaração de conformidade está disponível no seguinte endereço de Internet: https://mikrotik.com/products |
| RO | Prin prezenta, Mikrotīkls SIA declară că tipul de echipamente radio C52iG-5HaxD2HaxD-TC este în conformitate cu Directiva 2014/53/UE. Textul integral al declarației UE de conformitate este disponibil la următoarea adresă internet: https://mikrotik.com/products |
| SK | Mikrotīkls SIA týmto vyhlasuje, že rádiové zariadenie typu C52iG-5HaxD2HaxD-TC je v súlade so smernicou 2014/53/EÚ. Úplné EÚ vyhlásenie o zhode je k dispozícii na tejto internetovej adrese: https://mikrotik.com/products |
| SL | Mikrotīkls SIA potrjuje, da je tip radijske opreme C52iG-5HaxD2HaxD-TC skladen z Direktivo 2014/53/EU. Celotno besedilo izjave EU o skladnosti je na voljo na naslednjem spletnem naslovu: https://mikrotik.com/products |
| SV | Härmed försäkrar Mikrotīkls SIA att denna typ av radioutrustning C52iG-5HaxD2HaxD-TC överensstämmer med direktiv 2014/53/EU. Den fullständiga texten till EU-försäkran om överensstämmelse finns på följande webbadress: https://mikrotik.com/products |

## WLAN

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | WLAN | 2400-2483.5 MHz / 20dBm |
| --- | --- | --- |
| WLAN | 5150-5250 MHz / 23 dBm | |
| WLAN | 5250-5350 MHz / 20 dBm | |
| WLAN | 5470-5725 MHz / 27 dBm | |
| WLAN | 5725-5850 MHz / 14 dBm | |
| WLAN | 5850-5895 MHz / 14 dBm | |

:::warning
This MikroTik device meets Maximum TX power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen Sendeleistungsgrenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben in der Konformitätserklärung. Nähere Informationen finden Sie oben in der Konformitätserklärung / Cet appareil MikroTik respecte les limites de puissance TX maximale via les réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik soddisfa i limiti di potenza massima TX tramite le normative ETSI. Per informazioni più dettagliate consultare la Dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia TX a través de las normas ETSI. Para obtener información más detallada, consulte la Declaración de conformidad anterior / Это устройство MikroTik соответствует ограничениям максимальной мощности передачи согласно правилам ETSI. Для получения более подробной информации см. Декларацию соответствия выше.

The WLAN function for this device is restricted to indoor use only when operating in the 5150 to 5350 MHz frequency range. / Die WLAN-Funktion dieses Geräts ist nur für die Verwendung in Innenräumen im Frequenzbereich 5150 bis 5350 MHz beschränkt. / La fonction WLAN de cet appareil est limitée à une utilisation en intérieur uniquement lorsqu'il fonctionne dans la gamme de fréquences 5150 à 5350 MHz. / La funzione WLAN per questo dispositivo è limitata all'uso interno solo quando si opera nella gamma di frequenza da 5150 a 5350 MHz. / La función WLAN para este dispositivo está restringida al uso en interiores solo cuando se opera en el rango de frecuencia de 5150 a 5350 MHz. / Функция WLAN для этого устройства ограничена использованием внутри помещения только при работе в диапазоне частот от 5150 до 5350 МГц.
:::

![Table of country codes with a book icon marked with an exclamation mark](../img/picto.webp)

Restrictions to 5 GHz only

(EN) Technical Specifications / (DE) Technische Spezifikationen / (FR) Spécifications techniques / (IT) Specifiche tecniche / (ES) Especificaciones técnicas / (RU) Технические характеристики:

(EN) Product Power Input Options(DE) Produkt Stromquellen Optionen(FR) Options d'entrée d'alimentation du produit(IT) Opzioni di ingresso alimentazione del prodotto(ES) Opciones de entrada de energía del producto(RU) Параметры входной мощности продукта
(EN) DC Adapter Output Specification(DE) Ausgangsspezifikationen des Gleichstromadapters(FR) Spécifications de sortie de l'adaptateur de courant continu(IT) Specifiche di uscita dell'adattatore di corrente continua(ES) Especificaciones de salida del adaptador de corriente continua(RU) Выходные характеристики адаптера постоянного тока
(EN) IP class of the enclosure(DE) IP-Klasse des Gehäuses(FR) Classe IP du boîtier(IT) Classe IP della custodia(ES) Clase de IP del recinto(RU) Класс защиты корпуса IP
(EN) Operating Temperature(DE) Betriebstemperatur(FR) température de fonctionnement(IT) temperatura di esercizio(ES) Temperatura de funcionamiento(RU) Рабочая Температура

Voltage, V
Current, A

DC Jack (12 - 28 V DC) PoE in Ethernet (18 - 28 V DC)
24
1.2
IP20
-40°..+50°C
