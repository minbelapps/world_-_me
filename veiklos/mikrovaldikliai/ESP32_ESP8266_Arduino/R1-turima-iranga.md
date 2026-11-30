# R1. Turima įranga: plokštės ir Arduino rinkinys

Įvertinta 2026-11-29 pagal nuotraukas ir failus aplanke [`starting_with/`](starting_with/). Daiktai fiziškai netikrinti, plokštės prie kompiuterio nejungtos. Todėl nuotraukose matomi užrašai laikomi įrodymu, o veikimas – dar ne.

## Santrauka

| Nr. | Daiktas | Kaip atpažinti iš karto | Nuotraukos |
|---|---|---|---|
| **P1** | Arduino Mega 2560 R3 (mėlyna) | Mėlyna plokštė, didelis **USB-B** (kvadratinis) lizdas, užrašas „MEGA 2560“, „MADE IN ITALY“; WiFi nėra | `20261129_144238.jpg` (priekis), `20261129_144243.jpg` (galas) |
| **P2** | Mega 2560 R3 + ESP8266 WiFi (juoda) | Juoda plokštė, mažas **micro-USB** lizdas, užrašas „WiFi“, 8 geltonų jungiklių blokas, antenos jungtis kampe | `20261129_144251.jpg` (priekis), `20261129_144256.jpg` (galas) |
| **K1** | Arduino UNO R3 pradinis rinkinys (~45 rūšių dalys) | Permatoma dėžė su sudėtinių dalių lentele | `20261129_144545.jpg` |

**ESP32 tarp turimų daiktų nėra.** Failas `Untitled document.docx` yra DI atsakymas apie tai, kokią ESP32 plokštę *pirkti* (ESP32 DevKit V1, ESP32-S3 DevKitC, D1 R32 ir išplėtimo plokštės). Tai pirkimo idėja, ne turimos įrangos aprašas. Failas `Untitled document(1).docx` turi tik vieną eilutę: „Arduino Mega 2560 microcontroller board (likely a Rev3 model)“.

---

## R1.1 Plokštės

### P1 – Arduino Mega 2560 R3 (mėlyna)

**Kaip atskirti:** mėlyna spalva, **USB-B** jungtis (spausdintuvo tipo), šalia jos juodas maitinimo lizdas. ESP lusto, jungiklių bloko ir antenos nėra.

| Savybė | Kas matyti |
|---|---|
| Pagrindinis lustas | Atmel **ATmega2560-16U-TH** (žymėjimas „2317“ – tikėtina, 2023 m. 17 sav.) |
| USB–serial | Mažas kvadratinis lustas šalia USB, tikėtina **ATmega16U2**, kaip originaliame R3 dizaine |
| Kvarcas | 16 MHz, metalinis HC-49 korpusas |
| Jungtys | 54 skaitmeniniai I/O (15 su PWM), 16 analoginių (A0–A15), 4 UART (Serial0–3), I2C (SDA20/SCL21), ICSP |
| Maitinimas | USB 5 V arba DC lizdas (rekomenduojama 7–12 V) |
| Logikos įtampa | **5 V** |

**Būklė.** USB-B jungties metalas ir kvarco korpusas atrodo **paveikti korozijos arba nešvarūs**. Galinėje pusėje prie USB matyti rudų dėmių. Prieš naudojant verta apžiūrėti ir pabandyti prijungti per USB. Jei jungtis nestabili, plokštę galima programuoti per ICSP arba maitinti per DC lizdą.

**Originalumas nepatvirtintas.** Užrašai „MADE IN ITALY“ ir „arduino.cc“ būna ir ant kopijų. Neįprasta tai, kad galinė pusė iš dalies balta arba pilka. Tikrinti apsimoka tik tada, jei originalumas svarbus. Darbui tai įtakos neturi.

### P2 – Mega 2560 R3 + ESP8266 WiFi (juoda)

**Kaip atskirti:** juoda spalva, **micro-USB** jungtis, užrašas „WiFi“, 8 geltonų DIP jungiklių blokas, slankusis jungiklis „RXD0/TXD0 ↔ RXD3/TXD3“, mygtukas „MODE“ ir mažas U.FL antenos lizdas viršutiniame kampe.

Tai ta plokštė, kurią nurodo nuoroda faile [`shops.txt`](starting_with/shops.txt): [Hobitronika „Arduino Mega2560 R3 plokštė su ESP8266 WiFi“](https://hobitronika.lt/mikrovaldikliai/626-arduino-mega2560-r3-plokste-su-esp8266-wifi.html), kodas HB1V000, 2026-11-29 kaina 23,20 €. Dizainas sutampa su plačiai paplitusiu „Mega + WiFi R3“ (RobotDyn tipo).

Viena plokštė, du atskiri mikrovaldikliai:

| Dalis | Duomenys (nuotrauka + parduotuvės aprašas) |
|---|---|
| **MCU 1: ATmega2560** | Lustas pažymėtas „ATMEGA2560 16U-TH 2313BTR“ (parduotuvėje parašyta „16AU“ – ta pati šeima). 16 MHz, 256 kB Flash (8 kB užima bootloader), 8 kB SRAM, 4 kB EEPROM, **5 V** logika |
| **MCU 2: ESP8266EX** | Pažymėtas „ESP8266EX“, šalia yra atskiras Flash lustas (**4 MB** pagal parduotuvę). WiFi 2,4 GHz, **3,3 V** logika. Antena PCB arba išorinė per U.FL |
| USB–serial | **CH340G** – Windows sistemai gali prireikti CH340 tvarkyklės |
| Maitinimas | DC lizdas **7–16 V**; išėjimai 5 V iki 1,6 A ir 3,3 V iki 1 A (užrašas galinėje pusėje) |
| ESP išvadai | Galinėje pusėje 7×2 kontaktų laukas: VCC, RST, CH_PD, TXD, RXD, GPIO0, GPIO2, GPIO4, GPIO5, GPIO12, GPIO16, TOUT, GND. Kai kurie užrašai neryškūs |
| Kitos Mega jungtys | Tokios pačios kaip P1: 54 D, 16 A, Serial0–3, I2C, ICSP |

**Režimų jungikliai (DIP 1–8).** Jais pasirenkama, kas su kuo sujungta. Lentelė sudaryta pagal šio plokštės tipo gamintojo dokumentaciją, užrašytą iš atminties. Parduotuvėje lentelės nėra, todėl prieš pirmą naudojimą ją reikia patikrinti:

| Režimas | Įjungti (ON) |
|---|---|
| ATmega2560 ↔ ESP8266 (normalus darbas kartu) | 1, 2 |
| USB ↔ ATmega2560 (įkelti Mega programą) | 3, 4 |
| USB ↔ ESP8266 (įkelti ESP programą) | 5, 6, 7 – ir paspausti **MODE** |
| USB ↔ ESP8266 (stebėti ESP Serial) | 5, 6 |
| USB ↔ ATmega2560 ↔ ESP8266 | 1, 2, 3, 4 |
| Visi nepriklausomi | visi OFF |

Slankusis jungiklis RXD0/TXD0 ↔ RXD3/TXD3 parenka, per kurį Mega UART bendrauja su ESP. Paprastai naudojamas **Serial3**, kad Serial0 liktų laisvas USB derinimui.

**Svarbu:** būtent ATmega2560 + ESP8266 architektūra naudota ir šildymo valdiklio projekte (žr. [R2](R2-sildymo-valdiklio-analize.md)). Tikėtina, kad šis plokštės tipas tame projekte ir buvo panaudotas. Iš nuotraukų to patvirtinti negalima.

---

## R1.2 Arduino rinkinys (K1)

Nuotraukoje matyti dėžės dangtyje esanti sudėtinių dalių lentelė (pažymėta „T11“). Tai tipinis **UNO R3 „Starter / Learning Kit“**. Ar dėžėje yra visos dalys, nepatikrinta: aprašyta tai, kas nurodyta lentelėje.

| Grupė | Dalys (kiekis, jei nurodytas) |
|---|---|
| **Valdiklis** | UNO R3 (ATmega328P, 5 V), USB laidas |
| **Prototipavimas** | Prototipų išplėtimo plokštė (Expansion / Proto Shield), mini maketinė plokštė, 400 skylių maketinė plokštė, ~65 jungiamieji laidai, F–F 4 kontaktų Dupont laidai, 2,54 mm kontaktų juosta |
| **Maitinimas** | 9 V maitinimo blokas, 9 V baterijos jungtis / dėklas |
| **Varikliai ir pavaros** | 5 V žingsninis variklis (tikėtina 28BYJ-48), jo valdiklio plokštė (tikėtina ULN2003), DC variklis, SG90 servo, L293D variklių tiltelio lustas, relės modulis |
| **Ekranai** | 1602 LCD, 1 skaitmens 7 segmentų indikatorius, 4 skaitmenų 7 segmentų indikatorius, 8×8 LED matrica, MAX7219 (matricos / indikatorių valdiklis), 74HC595 (poslinkio registras) |
| **Jutikliai** | HC-SR04 (ultragarsinis atstumo), MPU-6050 (akselerometras + giroskopas), termistorius, 2 fotorezistoriai (CdS), IR imtuvas + IR pultelis, kreipiamoji svirtelė (joystick), 10 kΩ potenciometras |
| **Įvestys / garsas** | 5 mygtukų, pasyvus zumeris |
| **LED** | Raudoni, žali, geltoni, mėlyni, balti – po 5; RGB LED |
| **Diskretiniai komponentai** | Tranzistoriai BC547 ×5, BC557 ×5, 2N2222A ×5; diodai 1N4007 ×5; kondensatoriai 22 pF ×5, 100 nF (104) ×5, 10 µF 50 V ×2, 100 µF 50 V ×2; rezistorių rinkinys; rezistorių spalvų kodų kortelė |

**Ką rinkinys duoda:** pagrindus (LED, mygtukai, PWM, analoginiai jutikliai), ekranus, variklių ir relių valdymą. Su juo galima pasidaryti ir šildymo valdiklio maketą: termistorius vietoj temperatūros jutiklio, relė, žingsninis variklis vietoj vožtuvo pavaros, 1602 LCD.

**Ko rinkinyje nėra:** WiFi (jį turi P2), skaitmeninių temperatūros jutiklių (pvz., DS18B20), realiai šildymo sistemai tinkamų relių su apsauga ir korpusų.

## Atviri klausimai

- Ar P1 ir P2 veikia: prijungti per USB ir įkelti „Blink“. Patikrinti P1 USB jungties būklę.
- Ar K1 dėžėje yra visos lentelėje išvardytos dalys?
- Ar ESP32 tikrai reikia pirkti, ar pradžiai pakanka P2 ESP8266?
