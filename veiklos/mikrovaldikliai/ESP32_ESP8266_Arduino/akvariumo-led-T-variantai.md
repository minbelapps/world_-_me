# Akvariumo LED – tikrai minimalūs variantai (T)

Parengta 2026-11-29. Mini projekto idėja, darbai dar nepradėti.
Platesni (su laiku, kalendoriumi, WiFi) variantai – [akvariumo-led-pasiulymai.md](akvariumo-led-pasiulymai.md).

**Reikalavimas:** jungiklis (arba esamas laikmatis) įjungia šviesą – ji per **10–30 s** tolygiai įsižiebia. Išjungus – tolygiai užgęsta. Be laiko, tinklo ir kalendoriaus.
**Spalvos:** būtinai **balta ir mėlyna**, pageidautina ir **raudona**. Geriausia – kai spalvas galima maišyti.
Korpuso dydis mažiau svarbus.

---

## 1. Pagrindai: kokios būna mikroschemos ir plokštės

### 1.1 Trys sąvokos, kurias lengva supainioti

| Sąvoka | Kas tai | Pavyzdys |
|---|---|---|
| **Mikrovaldiklis (lustas)** | Pati mikroschema: procesorius, atmintis, išvadai | ATmega328P, ESP8266EX, ESP32, RP2040 |
| **Plokštė** | Lustas + USB jungtis, maitinimo stabilizatorius, kontaktai – kad būtų patogu naudoti | Arduino UNO, Arduino Nano, ESP32 DevKit, Raspberry Pi Pico |
| **„Arduino“** | Vienu metu: **įmonė**, jos **plokštės**, **programa kompiuteryje** (Arduino IDE) ir **programavimo būdas** (C++ su paprastomis komandomis, pvz., `digitalWrite`, `analogWrite`) | „Arduino suderinama“ (clone) = kitos įmonės plokštė, kuri veikia su ta pačia programa |

Svarbiausia: **Arduino programavimo būdas veikia ne tik su Arduino plokštėmis.** Įdiegus papildomą paketą, tą pačią Arduino IDE ir beveik tas pačias komandas galima naudoti ESP8266, ESP32, RP2040 ir kitiems lustams.

### 1.2 Mikrovaldiklių šeimos

| Šeima | Gamintojas | Lustai | Tipinės plokštės | Savybės | Kuo programuoti |
|---|---|---|---|---|---|
| **AVR („klasikinis Arduino“)** | Microchip (anksčiau Atmel) | ATmega328P, ATmega2560, ATtiny85 | UNO, **Nano**, Mega, Digispark | 8 bitų, 16 MHz, **5 V** logika, mažai atminties, **be WiFi**. Paprasti, patikimi, gerai dokumentuoti | **Arduino IDE (C++)**; pažengusiems – grynas C (avr-gcc) |
| **ESP** | Espressif | **ESP8266**, **ESP32** (ir ESP32-S3, -C3, -C6 ir kt.) | NodeMCU, Wemos D1 mini, ESP32 DevKit | 32 bitų, 80–240 MHz, **3,3 V** logika, **WiFi** (ESP32 – dar ir **Bluetooth**), daug atminties | **Arduino IDE (C++)**; ESP-IDF (C, gamintojo įrankiai); MicroPython; paruošta programa (pvz., WLED) |
| **RP2040 / RP2350** | Raspberry Pi | RP2040, RP2350 | Raspberry Pi Pico, Pico W (su WiFi) | 32 bitų, 133 MHz, 3,3 V, PWM visuose išvaduose, unikalūs PIO blokai | **MicroPython** (Python), C/C++ SDK, Arduino IDE |
| **STM32 ir kt. ARM** | ST ir kiti | STM32F103 ir kt. | „Blue Pill“, Nucleo | 32 bitų, daug galimybių, sudėtingiau pradedančiam | STM32CubeIDE (C), Arduino IDE |

### 1.3 Kaip programa patenka į lustą

| | AVR (UNO, Nano, Mega) | ESP8266 / ESP32 | RP2040 (Pico) |
|---|---|---|---|
| Kalba | C++ (Arduino) | C++ (Arduino) arba MicroPython | MicroPython arba C++ |
| USB lustas plokštėje | CH340 (kopijos) arba ATmega16U2 (originalai) | CH340, CP2102 arba integruotas USB | integruotas USB |
| Įkėlimo būdas | **Bootloader** – maža programa lusto pradžioje, kuri per USB–serial priima naują programą (įrankis `avrdude`) | Lusto **ROM įkrovos režimas**, įjungiamas per GPIO0 / BOOT mygtuką (įrankis `esptool`). Daugelis plokščių tai daro automatiškai | Laikant BOOTSEL mygtuką Pico tampa „USB atmintuke“ – failas tiesiog nukopijuojamas |
| Įkėlimas per WiFi (OTA) | Ne | **Taip** | Tik Pico W |

**Išvada:** ESP ir Arduino lustai skiriasi **aparatūra** (įtampa, greitis, WiFi) ir **įkėlimo protokolu**, bet **kalba ir dauguma komandų gali būti tos pačios**. Dažniausias skirtumas kode: išvadų numeracija, PWM nustatymai ir 3,3 V vs 5 V.

### 1.4 Arduino Nano iš Anodas.lt – kas tai

[NANO V3.0 16MHz USB – ATmega328P – CH340 – Clone](https://www.anodas.lt/en/nano-v3-0-16mhz-usb-atmega328p-ch340-clone-compatible-with-arduino-1-8) (9,70 €):

- **Šeima:** AVR. **Lustas:** ATmega328P – **tas pats kaip UNO**, tik plokštė mažesnė (~45×18 mm).
- **„Clone“:** ne Arduino įmonės, bet suderinama kopija. Veikia taip pat.
- **CH340:** USB–serial lustas. Windows gali prireikti CH340 tvarkyklės (tas pats kaip P2 plokštei).
- **Programavimas:** Arduino IDE → plokštė „Arduino Nano“, procesorius „ATmega328P“. Jei įkėlimas nepavyksta – rinktis **„ATmega328P (Old Bootloader)“** (dažna kopijų ypatybė).
- **Maitinimas:** per USB (5 V) arba VIN kontaktą (7–12 V – tinka 12 V adapteris).
- **Logika 5 V**, 6 PWM išvadai (D3, D5, D6, D9, D10, D11), iš jų D9 ir D10 – su 16 bitų laikmačiu (sklandžiausias pritemdymas).
- **Kodas iš UNO tinka be pakeitimų.**

### 1.5 Kur šeimos yra jūsų įrangoje

| Turimas daiktas | Šeima |
|---|---|
| UNO R3 (rinkinyje K1) | AVR (ATmega328P) |
| P1 – mėlyna Mega | AVR (ATmega2560) |
| P2 – juoda Mega + WiFi | **Du lustai:** AVR (ATmega2560) **ir** ESP (ESP8266) |
| ESP32 | neturite |

---

## 2. Spalvotos šviesos pasirinkimas

Dabartinė Aquael lempa (230 V, įmontuotas maitinimo blokas) nevaldoma, todėl visi variantai naudoja LED juostas. Yra du iš esmės skirtingi juostų tipai.

### 2.1 Analoginė juosta (12 V arba 24 V) – „kiekviena spalva atskiras laidas“

Juosta turi bendrą „+“ ir po vieną „−“ laidą kiekvienai spalvai (R, G, B, W). Kiekvieną spalvą valdo **atskiras tranzistorius arba MOSFET** ir atskiras PWM išvadas. Visa juosta šviečia viena spalva.

```
 +12 V ─────────────────────► juostos „+“ (bendras)
 juostos R „−“ ─► tranzistorius 1 ◄─ PWM išvadas 1
 juostos G „−“ ─► tranzistorius 2 ◄─ PWM išvadas 2
 juostos B „−“ ─► tranzistorius 3 ◄─ PWM išvadas 3
 juostos W „−“ ─► tranzistorius 4 ◄─ PWM išvadas 4
 visų tranzistorių emiteriai / „source“ ─► GND (bendras su valdikliu)
```

| Variantas | Kur pirkti | Pastaba |
|---|---|---|
| **Š1: 12 V RGB juosta + 12 V balta juosta** (dvi juostos šalia) | LT: [Varle – 12 V RGB IP67](https://www.varle.lt/led-sviesos-juostos-profiliai/12-wm-led-juosta-luxsonn-5050-60-ledm-rgb-ip67--14450882.html) (~15 €/m) + [Varle – 12 V balta IP67](https://www.varle.lt/led-sviesos-juostos-profiliai/12-wm-led-juosta-luxsonn-samsung-diodai-2835-120--26300418.html) (~10 €/m; rinktis 5000–6500 K) | Lengviausia gauti LT, viskas 12 V. 4 kanalai: R, G, B, W |
| **Š2: viena RGBW juosta** | LT: [Varle – RGBW IP67, **24 V**](https://www.varle.lt/led-sviesos-juostos-profiliai/12wm-led-juosta-luxsonn-rgbw-3000k-dc24-ip67--26430549.html) (~24 €/m; W = 3000 K, šilta). Ne LT: [Superlighting – 12 V RGBW 4-in-1, IP67](https://www.superlightingled.com/12v-10mm-72-ledsm-5050-rgbw-4-in-1-led-strip-360-lights-p-6051.html?currency=EUR) | Viena juosta, gražesnis spalvų maišymas. 24 V versijai reikia 24 V maitinimo |

### 2.2 Adresuojama juosta SK6812 RGBW (5 V) – „vienas duomenų laidas“

Kiekviename šviesos diode yra mažas lustas. Valdiklis siunčia skaitmeninius duomenis **vienu laidu**, o kiekvienas diodas gali turėti **savo spalvą**. Tranzistorių nereikia.

```
 5 V maitinimas (+) ─► juostos 5V      (+ 1000 µF kondensatorius tarp 5V ir GND)
 5 V maitinimas (−) ─► juostos GND ─► valdiklio GND
 valdiklio išvadas ──[330 Ω]──► juostos DIN
```

| Kur pirkti | Pastaba |
|---|---|
| LT: [Varle – SK6812 RGBW 5 V, IP65, 5 m](https://www.varle.lt/led-sviesos-juostos-profiliai/oem-rgbw-led-juosta-sk6812-60-ledm-5v-5m--40564106.html) (~86 € už 5 m) | Brangu, nes parduodama tik 5 m ritė |
| Ne LT: [The Pi Hut – RGBW SK6812, 1 m](https://thepihut.com/products/flexible-rgbw-led-strip-neopixel-ws2812-sk6812-compatible-60-led-metre) (~£14) | 1 m – užtenka. Neapsaugota nuo drėgmės, todėl reikia profilio su dangteliu |
| Ne LT: [Botland – SK6812 IP65, 5 m](https://botland.com.pl/en/led-strip-addressed/12488-led-strip-rgbw-sk6812-digital-addressed-ip65-60-ledm-18w-m-5v-5m.html) | Puslapyje spalvų tipas nurodytas nevienodai (RGBW / RGBCW) – patikrinti |

**Maitinimas:** 30 cm (18 diodų) visu ryškumu ~1,3 A → **5 V, 2–3 A** maitinimo blokas. **Daugiau nei 5 V sugadins juostą.**

### 2.3 Palyginimas

| | Analoginė (Š1, Š2) | Adresuojama SK6812 (Š3) |
|---|---|---|
| Laidų nuo valdiklio | 4 PWM + 4 tranzistoriai | 1 duomenų laidas |
| Spalvos | visa juosta viena spalva | kiekvienas diodas atskirai (galima „bangos“, gradientai) |
| Sklandumas tamsoje | iki 16 bitų (labai sklandu) | 8 bitai vienai spalvai – labai mažame ryškume matomi laipteliai |
| Įtampa | 12 V / 24 V | 5 V |
| Kaina LT | pigiau | brangiau (ritės) |
| Tinka paruoštiems valdikliams | taip (Shelly, fade moduliai) | taip (WLED) |

---

## 3. Bendras principas: maitinimas atskirai, komanda atskirai

Jei laikmatis tiesiog nutraukia maitinimą, šviesa gali sklandžiai įsižiebti, bet **sklandžiai užgęsti negali** – nebėra energijos. Todėl visi variantai:

```
 230 V ─► juostos maitinimas (VISADA įjungtas) ─► valdiklis ─► LED juosta
                                                     ▲
                komanda „šviesa ON/OFF“ ─────────────┘
```

**Komandos šaltinis** (pasirinkti vieną):
1. **Jungiklis** – ON: įsižiebia, OFF: užgęsta.
2. **Esamas laikmatis + seno telefono USB įkroviklis:** laikmatis įjungia įkroviklį, jo 5 V – komanda valdikliui. Laikmatis lieka, valdiklis laiko nežino.
3. **Mygtukas** – paspaudimas perjungia ON/OFF.

**Spalvų pasirinkimas** (visiems DIY variantams): mygtukas arba potenciometras perjungia „sceną“ – pvz., *diena* (balta + šiek tiek mėlynos), *tik mėlyna*, *mišri*, *„mėnulis“* (silpna mėlyna).

---

## 4. Variantai

### Apžvalga

| | Tipas | Valdiklis | Šeima | Juosta | Programuoti? | Pirkti | ~Kaina |
|---|---|---|---|---|---|---|---|
| **T1** | Paruoštas | Shelly Plus RGBW PM | (ESP32 viduje) | Š1 / Š2 | Ne | valdiklį + juostą + maitinimą | 45–60 € |
| **T2** | Paruoštas | 2 automobilio „fade“ moduliai | – (analoginis) | balta + mėlyna | Ne | 2 modulius + juostas + maitinimą | 35–60 € |
| **T3** | Paruošta programa | ESP32 + WLED | ESP | Š3 | Ne (tik nustatyti) | ESP32 + SK6812 + 5 V maitinimą | 40–100 € |
| **T4 ⭐** | **Tik Arduino rinkinys (K1)** | UNO + 4 rinkinio tranzistoriai | AVR | Š1 (trumpa) | Taip | tik juostas + 12 V maitinimą | 25–35 € |
| **T5** | Turima plokštė | P1 arba P2 Mega + 4 MOSFET | AVR | Š1 / Š2 | Taip | juostas, maitinimą, MOSFET | 35–45 € |
| **T6** | Kompaktiškas | Nano + 4 MOSFET | AVR | Š1 / Š2 | Taip | Nano, MOSFET, juostas, maitinimą | 40–50 € |
| **T7** | Mažiausiai laidų | Nano arba UNO + SK6812 | AVR | Š3 | Taip | (Nano) + SK6812 + 5 V maitinimą | 25–100 € |
| **T8** | ESP šeima su turima plokšte | P2 plokštės **ESP8266** vienas | ESP | Š1 arba Š3 | Taip | juostas, maitinimą (+MOSFET) | 30–45 € |
| **T9** | Mažiausias lustas | ATtiny85 / Digispark + SK6812 | AVR (mažas) | Š3 | Taip | Digispark + SK6812 + 5 V | 25–100 € |
| **T10** | Kita šeima | Raspberry Pi Pico + SK6812 | RP2040 | Š3 | Taip (**Python**) | Pico + SK6812 + 5 V | 30–100 € |

Kainos – 2026-11-29 paieškos duomenimis, apytikslės. SK6812 variantų kaina labai priklauso nuo to, ar perkama 1 m (užsienyje), ar 5 m ritė (LT).

---

### T1 – Shelly Plus RGBW PM (paruoštas, be programavimo)

**Kas tai:** gamyklinis 4 kanalų LED valdiklis 12/24 V juostoms (R, G, B, W). Turi jungiklio ar mygtuko įėjimus ir programėlę telefonui (Android / iOS), veikia per WiFi.

- **Spalvos:** pilnas RGBW maišymas – balta, mėlyna, raudona, bet koks mišinys.
- **Sklandumas:** programėlėje ir automatizacijose nustatoma **perėjimo trukmė** (*transition duration*). **Patikrinti prieš perkant:** ar sklandus perėjimas veikia ir perjungiant **fiziniu jungikliu** (dokumentacijoje aiškiai aprašytas tik mygtuko laikymo pritemdymo greitis).
- **Ribos:** iki 4 A kanalui, PWM 833 Hz (galima perjungti į 22 kHz).
- **Pirkti:** Ne LT: [Shelly Plus RGBW PM](https://www.shelly.com/en/products/shop/shelly-plus-rgbw-pm) ([dokumentacija](https://www.shelly.com/blogs/documentation/shelly-plus-rgbw-pm)). Taip pat Š1 arba Š2 juostos ir 12 V (arba 24 V) maitinimas.
- **Privalumai:** saugus, tvarkingas, yra programėlė. **Trūkumai:** nieko neišmoksite, yra rizika, kad jungikliu sklandžiai neveiks.

### T2 – Du paruošti „fade“ moduliai: balta ir mėlyna atskirai

**Kas tai:** automobilio salono apšvietimo moduliai – vienas baltai juostai, kitas mėlynai. Abu maitinami nuolat, kiekvieną įjungia savo jungiklis (arba abu – tas pats).

| Modulis | Laikai | Kur pirkti |
|---|---|---|
| A1 – fiksuotas | įsižiebia per 7 s, užgęsta per 14 s, 1 A | Ne LT: [Deselectra](https://deselectra.com/en/mini-car-led-dimming-fade-on-7s-fade-off-14s-module-12v-1a-12w-closed-contact) |
| A2 – Oznium | 13 greičių, 1,5–19,5 s, 2 A | Ne LT: [Oznium](https://www.oznium.com/fade-in-fade-out) |

- **Spalvos:** dvi (balta ir mėlyna), įjungiamos atskirai. Pvz., dieną – abi, vakare – tik mėlyna. **Maišymo nėra.**
- **Juostos:** 12 V balta ir 12 V mėlyna (arba Š1 RGB juostos mėlynas kanalas).
- **Trūkumai:** dvigubas kiekis modulių. Oznium atsiliepimai nevienodi.

### T3 – ESP32 + WLED (paruošta programa, be programavimo)

**Kas tai:** WLED – nemokama atvirojo kodo programa ESP32 ar ESP8266 lustams. Įrašoma per naršyklę (Chrome) vienu mygtuku, o valdoma per web puslapį arba programėlę.

- **Spalvos:** pilnas RGBW, SK6812 juostai – kiekvienas diodas atskirai, daug efektų.
- **Sklandumas:** perėjimo trukmė nustatoma iki **~65 s** ([WLED JSON API](https://kno.wled.ge/interfaces/json-api/)). Galima prijungti fizinį mygtuką ar jungiklį. **Patikrinti:** kai kurie naudotojai pranešė, kad perėjimo trukmė ne visada taikoma įjungiant mygtuku.
- **Pirkti:** ESP32 – LT: [RCL.lt](https://rcl.lt/en/products/abesp32-esp32-wifi-bt-4-2-platform-with-module-esp-wroom-32-compatible-with-esp32-devkit) (~17 €), ne LT: [Botland](https://botland.com.pl/en/wifi-modules/8893-esp32-wifi-bt-42-platform-with-module-esp-wroom-32-compatible-with-esp32-devkit.html) (~12 €). SK6812 juosta (žr. 2.2) ir 5 V 2–3 A maitinimas.
- **Pastaba:** WLED galima įrašyti ir į **P2 plokštės ESP8266** – tada ESP32 pirkti nereikia (išbandyti).

### T4 – ⭐ Tik Arduino rinkinys (K1)

**Kas tai:** viską, kas valdo šviesą, paimame iš rinkinio. Pirkti tik šviesą ir maitinimą.

**Iš rinkinio:**

| Dalis | Kiekis | Paskirtis |
|---|---|---|
| UNO R3 | 1 | valdiklis |
| 2N2222A (arba BC547 silpnesniam kanalui) | 4 | po vieną spalvai: W, B, R, G |
| 330 Ω rezistoriai | 4 | tarp išvado ir tranzistoriaus bazės |
| Mygtukai | 2 | „ON/OFF“ ir „scena“ |
| Potenciometras 10 kΩ | 1 | (nebūtina) didžiausias ryškumas |
| Maketinė plokštė, laidai | – | sujungimui |
| **Bandymui ant stalo:** RGB LED, balti, mėlyni, raudoni LED | – | viską galima išbandyti **nieko nepirkus** |

**Pirkti:** Š1 juostas (po ~25–30 cm) ir 12 V maitinimą. Pradžioje patikrinkite, ar namie nėra 12 V adapterio (≥0,5 A).

**Ribojimas:** 2N2222A, valdomas tiesiai iš UNO, patikimai atlaiko **~0,3 A kanalui** → po ~25–30 cm juostos kiekvienai spalvai. Akvariumui, kurį dabar apšviečia 4,8 W lempa, to pakanka.

**Išvadai:** W → D9, B → D10 (abu 12 bitų – sklandžiausi, nes baltą ir mėlyną naudosite dažniausiai ir mažame ryškume); R → D3, G → D11 (8 bitų). Kodas – 5 skyriuje.

### T5 – Turima Mega (P1 arba P2) + 4 MOSFET

**Kas tai:** tas pats kaip T4, bet Mega turi **keturis 16 bitų laikmačius**, todėl **visos 4 spalvos** keičiasi labai sklandžiai. MOSFET leidžia naudoti ilgesnes juostas.

- **Plokštė:** P1 arba P2 (P2 – DIP jungikliai 3 ir 4 ON programai įkelti).
- **16 bitų išvadai:** pvz., Timer4 – D6, D7, D8 ir Timer3 – D5.
- **MOSFET:** 4 vnt. D4184 modulių – ne LT: [Gotronik.pl](https://www.gotronik.pl/sterownik-mosfet-klucz-tranzystorowy-z-izolacja-kartapdf-8020.html) (duomenys: [ProtoSupplies](https://protosupplies.com/product/d4184-mosfet-control-module/)), arba 4 kanalų plokštė – ne LT: [TinyTronics – 4 kanalų MOSFET 5–20 V, 10 A](https://www.tinytronics.nl/en/switches/mosfets/high-power-mosfet-module-5-20v-10a-4-channels) (patikrinti, ar MOSFET valdomi 5 V signalu).
- **Vengti:** 4 kanalų plokščių su **IRF540** – šis MOSFET nepilnai atsidaro nuo 5 V signalo ir kaista.
- **Kam:** ilgesnei juostai ir sklandžiausiam rezultatui iš turimos įrangos.

### T6 – Arduino Nano + 4 MOSFET (kompaktiškas, nuolatiniam įrengimui)

**Kas tai:** T4 / T5 idėja ant mažos plokštės, kuri lieka prie akvariumo. UNO ir Mega lieka laisvos mokymuisi.

- **Plokštė:** Nano – LT: [Anodas.lt](https://www.anodas.lt/en/nano-v3-0-16mhz-usb-atmega328p-ch340-clone-compatible-with-arduino-1-8) (9,70 €), [RCL.lt (328PB)](https://rcl.lt/en/products/abrnanv3-p-arduino-module-nano-v3-0-analogue-atmega328pb) (7,90 €). Apie plokštę – 1.4 skyriuje.
- **Galios dalis:** 4 MOSFET (kaip T5) arba rinkinio 2N2222A trumpoms juostoms.
- **Maitinimas:** 12 V → Nano VIN.
- **Kodas:** tas pats kaip T4 (tie patys išvadai D9, D10, D3, D11).

### T7 – Nano arba UNO + SK6812 RGBW (mažiausiai laidų)

**Kas tai:** vietoj 4 tranzistorių – vienas duomenų laidas į adresuojamą juostą.

- **Plokštė:** turima UNO (bandymui) arba Nano (nuolat).
- **Pirkti:** SK6812 RGBW juostą (2.2), **5 V 2–3 A** maitinimą, 1000 µF kondensatorių (rinkinyje yra tik 100 µF – bandymui tinka).
- **Biblioteka:** Adafruit NeoPixel (įdiegiama per Arduino IDE bibliotekų tvarkyklę).
- **Ypatybė:** galima ne tik maišyti spalvas, bet ir daryti gradientą (pvz., viename gale šviesesnė balta, kitame – mėlyna) arba „saulėtekį“ iš vieno galo.
- **Trūkumas:** 8 bitai vienai spalvai – patys pirmieji įsižiebimo žingsniai matomi kaip laipteliai. Galima sušvelninti (pvz., pradžioje įjungiant ne visus diodus) – gera mokymosi užduotis.
- Kodas – 5 skyriuje.

### T8 – P2 plokštės ESP8266 be Mega (ESP šeima su turima plokšte)

**Kas tai:** P2 turi du lustus. Šiame variante naudojamas **tik ESP8266**, kad išmoktumėte ESP šeimą nieko nepirkdami.

- **Režimas:** P2 DIP jungikliai **5, 6, 7 ON** (ir MODE mygtukas) – programai įkelti; **5, 6 ON** – darbui ir derinimui.
- **Arduino IDE:** įdiegti „esp8266“ plokščių paketą, plokštė „Generic ESP8266 Module“, 4 MB Flash.
- **Išvadai:** ESP8266 kontaktų laukas P2 galinėje pusėje (GPIO4, GPIO5, GPIO12 ir kt. – patikrinti pagal užrašus).
- **3,3 V logika:** MOSFET moduliai D4184 su 3,3 V veikia. 2N2222A – su ~220 Ω bazės rezistoriumi. SK6812 duomenys nuo 3,3 V dažniausiai veikia, bet tai riba.
- **PWM:** ESP8266 PWM – programinis, 10 bitų (`analogWrite` 0–1023), ~1 kHz.
- **Bonusas:** vėliau galima pridėti WiFi (žr. L variantus) arba įrašyti WLED (T3).

### T9 – ATtiny85 / Digispark + SK6812 (mažiausias lustas)

**Kas tai:** 8 kontaktų AVR lustas ant mažos USB plokštelės. Su SK6812 pakanka vieno išvado duomenims ir vieno – jungikliui.

- **Pirkti:** Digispark – ne LT: [Semageek](https://boutique.semageek.com/en/1429-digispark-usb-with-attiny85.html) (12 €) arba eBay kopijos (~3–6 €). LT parduotuvės paieška nerado.
- **Programavimas:** Arduino IDE + „Digistump“ (arba ATTinyCore) paketas. Įkėlimas ypatingas: pirmiausia paspaudžiate „Upload“, tik tada įjungiate Digispark į USB.
- **Ribos:** 6 kB programai, nedaug išvadų. Adafruit NeoPixel biblioteka ATtiny85 palaiko.
- **Kam:** suprasti, kaip daryti daug su mažai resursų.

### T10 – Raspberry Pi Pico + SK6812 (kita šeima, Python)

**Kas tai:** RP2040 lustas, programuojamas **MicroPython** (Python kalba). Programa – tekstinis failas, kurį galima keisti be kompiliavimo.

- **Pirkti:** Pico – LT: [RCL.lt](https://rcl.lt/en/products/akomrpipi-raspberry-pi-pico-rp2040-arm-cortex-m0) (~7,50 €), ne LT: [Adafruit](https://www.adafruit.com/products/4864). Taip pat SK6812 juosta ir 5 V maitinimas.
- **Programavimas:** įrašyti MicroPython (nukopijuoti UF2 failą laikant BOOTSEL), rašyti kodą programa Thonny. SK6812 valdymui MicroPython turi įmontuotą `neopixel` modulį.
- **Ypatybė:** 3,3 V logika; PWM yra visuose išvaduose, todėl tinka ir Š1 juostoms su MOSFET.
- **Kam:** palyginti Python ir C++ bei pamatyti trečią šeimą.

---

## 5. Kodas (pirmo bandymo pagrindas, dar neišbandytas)

### 5.1 T4 / T6 – UNO arba Nano, 4 spalvos, scenos

```cpp
// Kanalai: W = D9, B = D10 (12 bitų, Timer1); R = D3, G = D11 (8 bitų, Timer2)
// D2 – jungiklis ON/OFF į GND; D4 – mygtukas „scena“ į GND
const uint8_t  CMD_PIN = 2, SCENE_PIN = 4;
const uint32_t FADE_MS = 20000;    // įsižiebimo / užgesimo trukmė: 20 s
const uint16_t TOP = 4095;         // 12 bitų PWM, ~3,9 kHz

struct Scene { float w, b, r, g; };
const Scene SCENES[] = {
  {1.00, 0.30, 0.00, 0.00},        // diena: balta + šiek tiek mėlynos
  {0.00, 1.00, 0.00, 0.00},        // tik mėlyna
  {0.70, 0.60, 0.40, 0.10},        // mišri
  {0.00, 0.10, 0.00, 0.00},        // „mėnulis“
};
const uint8_t N_SCENES = sizeof(SCENES) / sizeof(SCENES[0]);

uint8_t  scene = 0;
float    level = 0;                // 0..1, bendras ryškumas
uint32_t last, lastBtn;
bool     prevBtn = HIGH;

float gam(float x) { return pow(x, 2.2); }   // akies suvokimo korekcija

void setup() {
  pinMode(CMD_PIN, INPUT_PULLUP);
  pinMode(SCENE_PIN, INPUT_PULLUP);
  pinMode(9, OUTPUT); pinMode(10, OUTPUT); pinMode(3, OUTPUT); pinMode(11, OUTPUT);
  TCCR1A = _BV(COM1A1) | _BV(COM1B1) | _BV(WGM11);   // Fast PWM, TOP = ICR1
  TCCR1B = _BV(WGM13) | _BV(WGM12) | _BV(CS10);      // be daliklio
  ICR1 = TOP;
  last = millis();
}

void loop() {
  uint32_t now = millis();
  float step = (now - last) / (float)FADE_MS;
  last = now;

  bool btn = digitalRead(SCENE_PIN);           // scenos keitimas (su 50 ms apsauga nuo „drebėjimo“)
  if (prevBtn == HIGH && btn == LOW && now - lastBtn > 50) {
    scene = (scene + 1) % N_SCENES;
    lastBtn = now;
  }
  prevBtn = btn;

  bool on = digitalRead(CMD_PIN) == LOW;
  level = constrain(level + (on ? step : -step), 0.0, 1.0);

  const Scene &s = SCENES[scene];
  OCR1A = gam(level * s.w) * TOP;              // D9  balta
  OCR1B = gam(level * s.b) * TOP;              // D10 mėlyna
  analogWrite(3,  gam(level * s.r) * 255);     // D3  raudona
  analogWrite(11, gam(level * s.g) * 255);     // D11 žalia
}
```

**Kur pasimokyti toliau:** sklandus perėjimas tarp scenų (dabar scena keičiasi iš karto); potenciometras perėjimo trukmei; scenos išsaugojimas EEPROM, kad išliktų dingus elektrai.

### 5.2 T7 – UNO arba Nano + SK6812 RGBW

```cpp
#include <Adafruit_NeoPixel.h>

const uint8_t  DATA_PIN = 6, CMD_PIN = 2;
const uint16_t N_LEDS = 18;                  // ~30 cm, 60 LED/m
const uint32_t FADE_MS = 20000;

Adafruit_NeoPixel strip(N_LEDS, DATA_PIN, NEO_GRBW + NEO_KHZ800);

// Scena: R, G, B, W (0..255) visu ryškumu
const uint8_t R = 0, G = 0, B = 80, W = 255;  // balta + šiek tiek mėlynos

float level = 0;
uint32_t last;

void setup() {
  pinMode(CMD_PIN, INPUT_PULLUP);
  strip.begin();
  strip.show();                               // visi išjungti
  last = millis();
}

void loop() {
  uint32_t now = millis();
  float step = (now - last) / (float)FADE_MS;
  last = now;

  bool on = digitalRead(CMD_PIN) == LOW;
  level = constrain(level + (on ? step : -step), 0.0, 1.0);

  float k = pow(level, 2.2);                  // gama korekcija
  strip.fill(strip.Color(R * k, G * k, B * k, W * k));
  strip.show();
  delay(10);                                  // ~100 atnaujinimų per sekundę
}
```

---

## 6. Saugumas

- Dirbama tik su **12 V / 24 V / 5 V**. 230 V pusę jungia tik paruoštas maitinimo blokas.
- SK6812 juostas maitinti **tik 5 V** – didesnė įtampa jas sugadins.
- Elektronika – korpuse, toliau nuo vandens. Juosta – IP65 / IP67 arba profilyje su dangteliu, virš vandens.
- Visų dalių GND – bendras. Prie maitinimo bloko verta įdėti saugiklį.

## 7. Rekomendacija

1. **Šiandien, nieko nepirkus:** T4 ant stalo – UNO, rinkinio RGB, balti ir mėlyni LED, jungiklis, mygtukas. Kodas 5.1.
2. **Nusipirkti Š1 juostas ir 12 V maitinimą** → T4 tampa veikiančiu akvariumo apšvietimu.
3. Nuolatiniam įrengimui – **T6 (Nano)**. Norint, kad būtų sklandžiau ir ilgesnė juosta – MOSFET.
4. Mokymuisi lygiagrečiai – **T8** (ESP8266 iš P2) arba **T10** (Pico, Python), kad pamatytumėte kitas šeimas.
5. Jei nenorite programuoti – **T1** (pilnas RGBW, programėlė) arba **T2** (balta + mėlyna).
