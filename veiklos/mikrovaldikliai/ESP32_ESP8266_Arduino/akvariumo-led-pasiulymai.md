# Akvariumo LED: 4 pasiūlymai sklandžiam įsijungimui ir išsijungimui

Parengta 2026-11-29. Mini projekto idėja, darbai dar nepradėti.

**Problema:** akvariumo šviesa įsijungia staiga ir gąsdina žuvis.
**Minimalus tikslas:** šviesa palaipsniui įsižiebia ir palaipsniui užgęsta.
**Maksimalus tikslas:** nuotolinis valdymas (WiFi, Bluetooth, web) ir kalendorinis tvarkaraštis. Svarbiausia čia – išmokti.

> **Tikrai minimalūs variantai** (tik sklandus įjungimas ir išjungimas per 10–30 s, be laiko ir kalendoriaus) perkelti į atskirą failą [akvariumo-led-T-variantai.md](akvariumo-led-T-variantai.md): 10 variantų su spalvomis (balta, mėlyna, raudona, mišrios), paruošti ir programuojami, bei mikrovaldiklių šeimų paaiškinimas.

## Bendra visiems pasiūlymams

Dabartinė lempa, tikėtina **Aquael Leddy Smart 4.8 W**, jungiama tiesiai į **230 V**, o maitinimo blokas įmontuotas jos viduje. Jos sklandžiai pritemdyti negalima, o ardyti nesiūlau (žr. pokalbio išvadą). Todėl **visi pasiūlymai keičia šviesos šaltinį**. Dalis valdiklio elektronikos ir kodo kiekviename variante skiriasi. Aquael lempa lieka atsarginė.

Šviesos šaltiniai, kurie tinka **3 iš 4** pasiūlymų:

| Daiktas | Pastaba | Kur pirkti |
|---|---|---|
| 12 V IP67 LED juosta, 2835 diodai | Rinktis **neutralią ar šaltą baltą (5000–6500 K)**. Aquael ilgiui pakanka 20–30 cm (~3 W). Klijuoti ant aliuminio profilio virš vandens | LT: [Varle – LUXSONN 12 W/m, Samsung 2835, IP67](https://www.varle.lt/led-sviesos-juostos-profiliai/12-wm-led-juosta-luxsonn-samsung-diodai-2835-120--26300418.html) (~10 €/m, šiame variante 3000 K – rinktis kitą spalvą) |
| 12 V maitinimo blokas, 1–2 A, kištukas 5,5/2,1 mm | Tas pats kištukas tinka P2 ir P1 plokščių DC lizdui | LT: [Varle – ESPE 12 V 2 A](https://www.varle.lt/elektros-maitinimo-saltiniai/ikroviklis-kistukas-espe-12v-2a-24w-tiesus-kistukas--45608247.html) (~13 €) |

Kainos – 2026-11-29 paieškos duomenimis. Prieš perkant jas reikia patikrinti.

---

## Apžvalga

| | Tipas | Esmė | Ką reikia pirkti | Apytikslė kaina | Ką išmoksite |
|---|---|---|---|---|---|
| **M1** | Minimalus | Paruošta lempa su saulėtekiu | Lempą | 30–100 € | Nieko |
| **M2** | Minimalus, **⭐ maksimaliai iš to, ką turite** | UNO arba Mega + rinkinio tranzistorius + IR pultelis | Tik LED juostą ir 12 V maitinimą | ~20 € | PWM, gama kreivė, IR |
| **L1** | Mokymuisi | P2 (Mega + ESP8266): WiFi, laikas iš interneto, web kalendorius | LED + maitinimą, pageidautina MOSFET | ~25 € | Dviejų lustų architektūra, UART protokolas, web serveris – kaip šildymo projekte |
| **L2** | Mokymuisi, perspektyvus | ESP32: WiFi + Bluetooth, laikrodžio modulis, savas kodas arba WLED | ESP32, MOSFET, DS3231, LED, maitinimą | ~40 € | ESP32, BLE, tikslus PWM, Home Assistant / MQTT |

---

## M1 – Paruošta lempa su saulėtekio ir saulėlydžio režimu (minimalus)

**Esmė:** Aquael lempą pakeisti lempa, kuri jau turi sklandaus įsižiebimo, dienos ir nakties ciklą.

- Darbo – nulis, elektros saugumas užtikrintas gamintojo.
- Pavyzdžiai: **Hygger** lempos su 24/7 režimu (oranžinis saulėtekis, dienos šviesa, mėlyna naktis, laikmatis 3–12 val.). **Chihiros WRGB II** (Bluetooth, programėlė, galima pasidaryti spalvotą saulėtekį) – brangesnė ir didesniems akvariumams.
- Alternatyva su 12 V LED juosta: paruoštas **NICREW** laikmatis su reguliatoriumi (1–100 %, saulėtekis ir saulėlydis, nustatymai išlieka dingus elektrai).

| Kur pirkti | Nuoroda |
|---|---|
| Ne LT | [Hygger Pro Timer Aquarium Light (gamintojo parduotuvė)](https://www.hygger-online.com/product/hygger-pro-timer-aquarium-light/) |
| LT | Konkrečios LT parduotuvės su patvirtintu saulėtekio režimu nerasta. Skelbiu.lt pasitaiko naudotų Chihiros ar Aquael Sunny lempų. Ieškoti pigu.lt / kaina24.lt pagal „sunrise“ |

**Prieš perkant:** pasitikrinti lempos ilgį (pagal akvariumą) ir ar saulėtekis tikrai sklandus, o ne tik keli ryškumo laipteliai.

---

## M2 – ⭐ Maksimaliai iš turimų priemonių (minimalus)

**Esmė:** rinkinio UNO R3 (arba P1 Mega) sklandžiai valdo 12 V LED juostą per rinkinio tranzistorių. Šviesą įjungiate ir išjungiate IR pulteliu arba ją valdo paprastas paros laikmatis.

**Iš turimų daiktų (R1):** UNO R3 arba P1, **2N2222A** tranzistorius, rezistoriai, **IR imtuvas ir pultelis**, maketinė plokštė, laidai. Pasirinktinai: **potenciometras** didžiausiam ryškumui ir **1602 LCD** būsenai.
**Pirkti:** tik LED juostą ir 12 V maitinimo bloką (žr. lentelę viršuje).

**Sujungimas:**
```
 12 V (+) ───────────────► LED juostos (+)
                           LED juostos (−) ──► 2N2222A kolektorius (C)
 Arduino PWM pin ──[330 Ω]──► 2N2222A bazė (B)
 12 V (−) = GND ──────────► 2N2222A emiteris (E) ──► Arduino GND (bendra masė!)
 12 V kištukas taip pat → Arduino DC lizdas (maitina ir plokštę)
```

**Ribojimas:** 2N2222A, valdomas tiesiai iš Arduino išvado, patikimai atlaiko apie **0,3 A** (~3,5 W prie 12 V), t. y. ~25–30 cm juostos. To užtenka Aquael dydžio (4,8 W) lempai pakeisti. Ilgesnei juostai reikės MOSFET (žr. L1 ir L2).

**Funkcijos:**
- IR mygtukas „rytas“: šviesa per 20–30 min. kyla iki maksimumo pagal **gama kreivę**. Mygtukas „vakaras“: tokiu pat būdu gęsta.
- Pasirinktinai – automatinis 24 val. ciklas, pradedamas mygtuko paspaudimu. Laikas per parą pasislenka keliomis minutėmis, todėl kas kelias dienas reikia paspausti iš naujo.
- P1 Mega turi 16 bitų laikmačius, todėl tamsiausioje dalyje ryškumas kinta sklandžiau nei su UNO.

**Kur pirkti:** reikia tik šviesos šaltinio (žr. viršuje). Elektronika jau yra.

---

## L1 – P2 (Mega + ESP8266): WiFi, laikas iš interneto ir web kalendorius (mokymuisi)

**Esmė:** ta pati architektūra kaip [šildymo valdiklio projekte (R2)](R2-sildymo-valdiklio-analize.md). **Mega** atsako už ryškumą (16 bitų PWM, gama kreivė, perėjimai), **ESP8266** – už WiFi, laiką ir web sąsają. Tarp jų – jūsų pačių sukurtas UART protokolas.

**Iš turimų daiktų:** **P2 plokštė**, IR pultelis (atsarginis valdymas be tinklo), 1602 LCD, rinkinio 2N2222A (iki ~0,3 A).
**Pirkti:** LED juostą ir 12 V maitinimą. Pageidautina **MOSFET modulis**, kad juostos ilgis nebūtų ribojamas.

| Daiktas | Kur pirkti |
|---|---|
| MOSFET modulis (D4184 / AOD4184, 40 V, ~10 A, valdomas 3,3 ar 5 V) | Ne LT: [Gotronik.pl – MOSFET jungiklis su izoliacija](https://www.gotronik.pl/sterownik-mosfet-klucz-tranzystorowy-z-izolacja-kartapdf-8020.html); duomenys: [ProtoSupplies – D4184 modulis](https://protosupplies.com/product/d4184-mosfet-control-module/). LT parduotuvės paieška nerado – verta tiesiogiai patikrinti hobitronika.lt, anodas.lt, rcl.lt |

Modulyje esantis optronas lėtina perjungimą, todėl PWM dažnį laikyti apie **1–2 kHz**. Tai vis tiek gerokai virš to, ką mato žuvys.

**Funkcijos (pagal sudėtingumą):**
1. ESP8266 iš interneto laiko serverio (NTP) gauna tikslų laiką, atsižvelgiama į Lietuvos vasaros ir žiemos laiką.
2. Web puslapis telefone: įjungimo ir išjungimo laikas, perėjimo trukmė, didžiausias ryškumas, rankinis valdymas.
3. **Kalendorius:** skirtingi laikai darbo dienomis ir savaitgaliais, sezoniškai kintanti trukmė, „atostogų“ režimas, naktinė „mėnulio“ šviesa (1–2 %).
4. Nustatymai išlieka dingus elektrai (EEPROM ar LittleFS). Atkūrus elektrą įsijungiama sklandžiai, ne staiga.

**Kur pirkti:** P2 jau turite. LED, maitinimas ir MOSFET – žr. aukščiau.

---

## L2 – ESP32: WiFi + Bluetooth, laikrodžio modulis, platesnės galimybės (mokymuisi)

**Esmė:** vienas modernus lustas vietoj dviejų. ESP32 turi aparatinį PWM su didele raiška (iki 16 bitų), WiFi ir **Bluetooth**. Atskiras laikrodžio modulis (DS3231) leidžia tvarkaraščiui veikti ir be interneto.

**Iš turimų daiktų:** rinkinio maketinė plokštė, laidai, mygtukai, 1602 LCD (per I2C keitiklį – jo rinkinyje nėra).
**Pirkti:**

| Daiktas | LT | Ne LT |
|---|---|---|
| ESP32 DevKit (WROOM-32) | [RCL.lt – ESP32 WiFi + BT 4.2](https://rcl.lt/en/products/abesp32-esp32-wifi-bt-4-2-platform-with-module-esp-wroom-32-compatible-with-esp32-devkit) (~17 €) | [Botland – ESP32 WiFi + BT 4.2](https://botland.com.pl/en/wifi-modules/8893-esp32-wifi-bt-42-platform-with-module-esp-wroom-32-compatible-with-esp32-devkit.html) (~12 €) |
| DS3231 laikrodžio modulis | [Anodas.lt – DS3231 AT24C32](https://www.anodas.lt/ds3231-at24c32-realaus-laiko-modulis) (~7,50 €) | [Adafruit – DS3231 Precision RTC](https://www.adafruit.com/products/3013) |
| MOSFET modulis | žr. L1 | [Gotronik.pl](https://www.gotronik.pl/sterownik-mosfet-klucz-tranzystorowy-z-izolacja-kartapdf-8020.html) |
| LED juosta ir 12 V maitinimas | žr. viršuje | – |
| 12 V → 5 V keitiklis ESP32 maitinti (arba atskiras USB maitinimas) | patikslinti perkant | – |

**Du keliai:**
- **Greitas startas – WLED** (atvirojo kodo programa, įrašoma per naršyklę). Palaiko vienos spalvos PWM juostas, laiką iš interneto, tvarkaraščius, saulėtekio režimą, programėlę telefonui ir Home Assistant. Viską gaunate be programavimo. Tai tarpinis variantas tarp M ir L.
- **Savas kodas (PlatformIO)** – didžiausia mokymosi vertė:
  - Bluetooth (BLE) valdymas iš telefono, kai WiFi nėra;
  - WiFi + web sąsaja + kalendorius (kaip L1, bet viename luste);
  - saulėtekio ir saulėlydžio laikai, apskaičiuoti pagal datą ir vietovę (šviesa seka tikrą sezoną);
  - MQTT / Home Assistant integracija, ryškumo istorijos grafikai;
  - programinės įrangos atnaujinimas per WiFi (OTA).

---

## Saugumas (visiems DIY variantams)

- Dirbama tik su **12 V**. 230 V pusę jungia tik paruoštas maitinimo blokas.
- Elektronika – korpuse, toliau nuo vandens. LED juosta – IP67 ir virš vandens, ne jame.
- Visų dalių GND turi būti bendras: Arduino ar ESP ir 12 V maitinimo „−“.
- Prie maitinimo bloko verta įdėti 1–2 A saugiklį.

## Siūloma eiga

1. **M2 bandymas ant stalo:** rinkinio LED + 2N2222A + IR, sklandus įsižiebimas su gama kreive. Nieko pirkti nereikia.
2. Nupirkti LED juostą ir 12 V maitinimą – M2 tampa veikiančiu akvariumo sprendimu (minimalus tikslas pasiektas).
3. Plėsti į **L1** su ta pačia juosta (P2, NTP, web, kalendorius).
4. Jei norėsis Bluetooth ar daugiau – **L2** su ESP32.

M1 – tik jei norisi sprendimo be jokio darbo.

