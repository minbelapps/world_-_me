# Custom kolonėlės V2.1 – pasyviai aušinamas maitinimas

Data: 2026-11-29. Statusas: V2.0 techninė revizija, prototipo kandidatas; ne gamybos leidimas.

## 1. Revizijos ribos

Baziniai dokumentai: `Custom_koloneles_V2.md`, `Custom_V1_R01_vs_V2_korpusai_R02.pdf` ir `Custom_koloneles_V2_vertinimo_metodika.md`. Šis dokumentas yra jų papildymas: maitinimo srityje V2.1 turi pirmenybę, kitose srityse galioja V2.0 ir R02. Ankstesni dokumentai nekeičiami.

Tikslas – pašalinti maitinimo bloko ventiliatorių, sumažinti šilumos išskyrimą ir išlaikyti 36 V maitinimo bei galios rezervą. Muzika > TV dialogai > filmai. Nekeisti akustinės architektūros ar stiprintuvo vien dėl šios revizijos.

## 2. Atnaujintas pagrindinių dalių sąrašas stereo porai

| Komponentas | Modelis | Kiekis | Statusas |
|---|---|---:|---|
| Midwoofer | SB Acoustics Satori MW16P-4 | 4 | Nepakeistas |
| Tweeter | SB26ADC-C000-4 | 2 | Nepakeistas |
| Waveguide | Visaton WG 148 R | 2 | Nepakeistas kandidatas; adapteris TBD |
| Stiprintuvas / DSP | Dayton KABD-4100 | 2 | Nepakeistas; po tris atskirus kanalus |
| PSU | Mean Well UHP-350-36 | 2 | Naujas V2.1 kandidatas |
| Bass-reflex | Flared Ø68–80 mm | 2 | TBD po modeliavimo |
| Slopinimas, sandarinimas, laidai | Pagal V2.0 | 2 rinkiniai | Nepakeista |
| Elektronikos kamera | R02 sandari pertvara, išorinis aušinimas | 2 | Patikslinti tvirtinimą ir šilumos valdymą |
| DSP programatorius, mikrofonas, preamp | Pagal V2.0 | 1 rinkinys | Nepakeista |

## 3. Maitinimo parametrų palyginimas

| Parametras | V2.0 LRS-350-36 | V2.1 UHP-350-36 |
|---|---:|---:|
| DC išėjimas | 36 V | 36 V |
| Nominali srovė | 9,7 A | 9,75 A |
| Nominali galia | 349,2 W | 351 W |
| Tipinis efektyvumas | ~88 % | 94 % |
| Ripple & noise, max | 200 mV p-p | 240 mV p-p |
| Įtampos reguliavimas | 32,4–39,6 V | 34,2–37,8 V |
| Aktyvus PFC | Ne | Taip |
| Aušinimas | Ventiliatorius | Natūrali konvekcija |
| Korpuso matmenys | 215 × 115 × 30 mm | 220 × 62 × 31 mm |
| Orientacinė kaina/vnt. | 25 EUR (istorinis įvertis) | 83,52 EUR (Reichelt IE, su vietiniu PVM) |

Šaltiniai [1–4]. Dayton rekomenduoja 36 V, 5–10 A; UHP nominali srovė atitinka. Nenaudoti virš 39 V. UHP viršįtampio apsaugos slenkstis 39,6–46,8 V, todėl ji negarantuoja Dayton apsaugos nuo visų viršįtampių. Kvalifikuotas specialistas turi įvertinti suderintos apsaugos poreikį. Nominali PSU galia nėra stiprintuvo kanalų suminė išėjimo galia.

## 4. Ką iš tikrųjų pageriname

- Pašalinamas vienas mechaninis ventiliatorius kiekvienoje kolonėlėje. Dayton ventiliatorius lieka; visa kolonėlė dar nėra fanless. Galimas ritės cypimas taip pat neatmetamas.
- Esant vienodai 100 W DC apkrovai ir darant prielaidą, kad efektyvumas lygus deklaruojamam tipiniam, PSU šilumos nuostoliai būtų apie 13,6 W (LRS) ir 6,4 W (UHP). Tai iliustracinis skaičiavimas, ne dalinės apkrovos matavimas.
- Aktyvus PFC gerina įėjimo galios koeficientą, bet savaime neįrodo geresnio garso.
- UHP korpuso geometrinis tūris apie 0,423 l, LRS apie 0,742 l. Tai apie 43 % sumažėjimas, ne elektronikos kameros tūrio sumažinimas.
- Elektrinis triukšmas nėra patvirtintas pagerėjimas: UHP deklaruojama pulsacijų riba didesnė 20 %. Reikia matuoti realų stiprintuvo išėjimą, foninį šnypštimą ir trikdžius. Specifikacijos ripple nėra tiesioginė akustinio triukšmo prognozė.

## 5. Integravimas į R02 korpusą

Kol kas išlaikyti 580 × 240 × 470 mm išorinius gabaritus. Nekeisti akustinės kameros dėl mažesnio PSU, kol nėra galutinio CAD, šilumos ir porto patikros.

Gylio grandinė, mm: 44 (priekis) + 284 (akustinė kamera) + 22 (sandari pertvara) + 98 (elektronikos kamera) + 22 (galas) = 470.

Vidiniai kameros matmenys: akustinė 536 × 196 × 284 mm, elektronikos 536 × 196 × 98 mm. Bruto tūriai atitinkamai 29,84 ir 10,30 l. Akustinis neto 26,34 l yra preliminarus, atėmus 3,5 l; realų porto, sąramų ir garsiakalbių tūrį dar išmatuoti.

```text
PRIEKIS                                      GALAS
┌───────────────────────────────┬──────────────────┐
│                               │   Išorinė oro    │
│  Tweeter                      │   išėjimo anga   │
│  Bass-reflex sandarus kanalas ├─────────────────→│
│                               │   Dayton DSP/AMP │
│  Viršutinis MW16P             │                  │
│                               │   Laidų įvadas   │
│  Langinė sąrama               │   (sandarus)     │
│                               │                  │
│  Apatinis MW16P               │   UHP-350-36     │
│                               │   Oro įėjimas    │
└───────────────────────────────┴──────────────────┘
  Akustinė kamera                 Elektronikos kamera
                      Vientisa 22 mm faneros pertvara
```

Schema principinė, ne mastelinė. PSU montuoti ant tinkamo metalinio laikiklio / šilumą sklaidančios plokštės pagal gamintojo montavimo reikalavimus, ne uždaryti į neventiliuojamą medinę dėžę. Apsaugoti gnybtus nuo prisilietimo; numatyti aptarnavimo prieigą, kabelių lenkimo erdvę ir šilumos kelią. Galinės angos jungiasi tik su elektronikos kamera, o portas, jei išlaikomas galinis, eina sandariu vamzdžiu per ją. Ventiliacijos plotas ir montavimo orientacija TBD po derating kreivių bei bandymų. PSU korpusas nominaliai telpa, tačiau tai neįrodo pilno montavimo suderinamumo.

230 V dalį įrengia kvalifikuotas specialistas: įžeminimas, įvado apsauga, gnybtų gaubtai, kabelių fiksavimas, tinkamas atstumas nuo signalo grandinių, galutinio įrenginio saugos ir EMC patikra. Prototipe naudoti išorinį saugų elektronikos korpusą.

## 6. Kainos pokytis

V2.0 ankstesnė orientacinė poros sąmata 1662 EUR (be darbo, įrankių, preamp ir prototipų). LRS pora 50 EUR. UHP pora pagal Reichelt IE kainą 167,04 EUR. Vien PSU pakeitimas +117,04 EUR. Nauja bazinė suma 1779,04 EUR, dar be galimų papildomų montavimo ir šilumos valdymo detalių, siuntimo ir vietinio PVM skirtumo. Rezervas šiems mechanikos pakeitimams 20–50 EUR porai (estimated); V2.1 planavimo sąmata apie 1800–1830 EUR pagal šią bazę. Senų komponentų kainos iš naujo netikrintos.

Tiekėjai: [Reichelt](https://www.reichelt.com/ie/en/shop/product/switching_power_supply_pfc_351w_36v_9_75a-256082) rodė ribotą likutį ir 4–5 darbo dienas; [TME](https://www.tme.eu/en/details/uhp-350-36/built-in-power-supplies/mean-well/) paieškos duomenyse rodė 50 vnt., tačiau tai nėra realaus laiko likučio ar LT galutinės kainos patvirtinimas. [Mouser](https://eu.mouser.com/en/ProductDetail/MEAN-WELL/UHP-350-36) nurodo apribojimą ES privatiems vartotojams. Pirma pirkti vieną prototipui.

## 7. Priėmimo kriterijai ir agento instrukcija

1. Patikrinti tikslų UHP modelį, aktualų datasheet, montavimo orientaciją, temperatūrinį galios mažinimą ir realius modulių matmenis.
2. Kvalifikuotai įrengtame prototipe patikrinti 36 V DC, paleidimo/išjungimo šuolius, apkrovos pokyčius bei apsaugų sąveiką. Neviršyti Dayton 39 V darbinės ribos.
3. Išmatuoti stiprintuvo išėjimo triukšmą su tinkama apkrova ir matavimo įranga; palyginti vienodą gain, apkrovą ir DSP su LRS, jei turimas. Klasės D diferencialinių išėjimų nejungti su matavimo įrangos žeme be tinkamo diferencialinio matavimo sprendimo.
4. Patikrinti akustinį šnypštimą ir mechaninį triukšmą 1 m bei klausymo vietoje tylos metu. Atskirai įvertinti Dayton ventiliatorių.
5. Atlikti temperatūros bandymą uždarytoje elektronikos kameroje, realia ilgalaike apkrova ir blogiausiomis numatomomis sąlygomis; patikrinti gamintojo derating ribas. Nevadinti 351 W garantuota galia bet kokioje temperatūroje.
6. Tik po bandymų optimizuoti kameros gylį, jeigu prasminga. Išlaikyti neto akustinį tūrį ir nepažeisti sandaraus porto bei laidų perėjimo.
7. Jeigu UHP padidina girdimą triukšmą ar neįvykdo šilumos/saugos kriterijų, stabdyti revizijos patvirtinimą ir analizuoti konkretų pakaitalą. Kitų komponentų nekeisti.

## 8. Vertinimas pagal sutartą metodiką

Techninis potencialas: pagerėja mechaninio triukšmo ir šilumos valdymo galimybės, nepakeičiamas akustinis garsiakalbių potencialas. Konstrukciniai kompromisai: didesnė kaina, konvekcinio aušinimo ir apsaugos poreikis, didesnė deklaruojama ripple riba. Inžinerinis išbaigtumas: pasirinktas konkretus PSU kandidatas, tačiau nei elektriniai, nei akustiniai, nei terminiai bandymai neatlikti. V2.1 nėra patvirtintas visiškai tylus ar geriau skambantis produktas.

## 9. Šaltiniai

- [1] [Mean Well UHP-350 specifikacija](https://www.meanwell.co.uk/assets/pdf/UHP-350-spec-sheet.pdf), 2024-09-25 revizija.
- [2] [Mean Well LRS-350 specifikacija](https://www.meanwell.eu/Upload/PDF/LRS-350/LRS-350-SPEC.PDF).
- [3] [Dayton KABD-4100 gamintojo puslapis](https://www.daytonaudio.com/product/1870/kabd-4100-4-x-100w-all-in-one-amplifier-board-with-dsp-and-bluetooth-5-0-aptx-hd).
- [4] [Reichelt UHP-350-36](https://www.reichelt.com/ie/en/shop/product/switching_power_supply_pfc_351w_36v_9_75a-256082).

Šaltiniai peržiūrėti 2026-11-29. Techniniai duomenys iš specifikacijų, šilumos bei kainų skaičiai – inžineriniai įverčiai; realių matavimų nėra.