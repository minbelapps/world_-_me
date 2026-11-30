# Custom kolonėlės V1.0

**Originalaus projekto archyvas | 2026-11-29**

Statusas: užbaigta istorinio projekto specifikacija, ne patvirtintas gamybinis projektas. Dokumentas apima pradinę 460 mm konstrukciją ir vėlesnę R01 reviziją. Skaičiai iš ankstesnio pokalbio išsaugoti net tada, kai jie prieštaringi; kritinis vertinimas pateiktas gale.

## 1. Užduotis ir koncepcija

Aktyvi stereo 2.5-way sistema prie TV, statoma ant stovų arba baldų. Prioritetai: muzika, TV dialogai, filmai (tokia tvarka). Dydis tarp ADAM T7V/T8V ir didesnių Arendal monitorių; siekiama konkuruoti su CSS Criton 1TD-X, JBL 4309 ir Arendal 1723 THX, tačiau tai nėra patvirtintas našumas. Korpusą gamintų Wood4Sound arba pats vartotojas. Natūralios medienos estetika, racionali kaina, be perteklinių alternatyvų. Aktyvi elektronika pageidaujama labiau už pasyvią.

Vienoje kolonėlėje: tweeteris su waveguide, du fiziškai vienodi Satori wooferiai ir bass-reflex portas (ne ketvirtas garsiakalbis). Viršutinis wooferis groja bosą ir vidurius, apatinis papildo žemus dažnius. Tweeteris perima aukštuosius. Atskiras DSP ir stiprintuvas kiekvienoje kolonėlėje.

## 2. Originalus užsakymo sąrašas (stereo porai)

| Komponentas | Modelis / specifikacija | Kiekis | Tiekėjas / originali nuoroda |
|---|---|---:|---|
| Woofer | SB Acoustics Satori MW16P-4 (6.5″, 4 Ω) | 4 | [SoundImports](https://www.soundimports.eu/en/sb-acoustics-satori-mw16p-4.html) |
| Tweeter | SB Acoustics SB26ADC-C000-4 | 2 | [SoundImports](https://www.soundimports.eu/en/sb-acoustics-sb26adc-c000-4.html) |
| Waveguide | WG148R (148 mm) | 2 | [SoundImports](https://www.soundimports.eu/en/sb-acoustics-wg-148r.html) |
| Stiprintuvas / DSP | Dayton Audio KABD-4100 | 2 | [SoundImports](https://www.soundimports.eu/en/dayton-audio-kabd-4100.html) |
| Maitinimo blokas | MeanWell LRS-350-36 | 2 | [StepperOnline](https://www.omc-stepperonline.com/lrs-350-36-mean-well-350w-36vdc-9-7a-115-230vac-enclosed-switching-power-supply-lrs-350-36) |
| Portas | Precision Port Ø68 mm | 2 | [SoundImports](https://www.soundimports.eu/en/speaker-parts/bass-reflex-ports/) |
| Damping | Akustinis veltinis + polyfill | Pagal poreikį | [SoundImports](https://www.soundimports.eu/en/damping-materials/) |
| Gasket tape | Self-adhesive speaker sealing tape | 1 rulonas | [SoundImports](https://www.soundimports.eu/en/speaker-parts/gasket-tape/) |
| Terminalai | Binding posts / garsiakalbių terminalai | 2 komplektai | [SoundImports](https://www.soundimports.eu/en/speaker-parts/binding-posts/) |

Nuorodos išsaugotos tokios, kokias pateikė vartotojas. Jų veikimas, likučiai ir kainos šio dokumento rengimo metu nepatikrinti.

## 3. Elektronika ir veikimas

KABD-4100: keturi stiprinimo kanalai, reklamuojama 4 × 100 W, ADAU1701 DSP, Bluetooth / aptX HD. Trys kanalai skirti atskiriems garsiakalbiams, ketvirtas laisvas. Maitinimas: vienas LRS-350-36 kiekvienai kolonėlei, 36 V, 9,7 A, apie 350 W. Ankstesnė idėja sujungti kanalus į 2 × 200 W + 1 × 100 W atmesta kaip netinkama keturių kanalų moduliui. Hypex ir kitos ankstyvos alternatyvos nėra pasirinkto BOM dalis.

Pradiniai DSP pasiūlymai (ne išmatuotas presetas):

| Šaka | Pradinis nustatymas |
|---|---|
| Tweeter | HP LR4, 1,85 kHz |
| Viršutinis woofer | LP LR4, 1,85 kHz |
| Apatinis woofer | LP 2 eilės, 350 Hz |
| Baffle step | +3 dB lentyna žemiau 300 Hz |
| Room tilt | −0,5 dB/okt. nuo 1 kHz |
| Delay | Tweeter +0,15–0,25 ms (ankstesnė prielaida) |

Numatytas REW ir UMIK-1 derinimas, atskirų garsiakalbių fazės, lygio ir EQ korekcija. TV signalui svarstytas išorinis ARC / optinis šaltinis; galutinė stereo signalo schema nebuvo pasirinkta.

## 4. Pradinis korpusas (istorinis, negaminti)

Išorė A × P × G: 460 × 220 × 320 mm. Sienelės 22 mm MDF/HDF arba fanera, dvigubas 44 mm priekis. Ankstesnis nurodytas tūris ~18 l. Priekinis portas Ø68 mm, ilgis 160 mm, numatytas Fb ~42 Hz. Veltinis 6–10 mm ant sienų, polyfill viduryje, apie 60 mm laisva zona aplink portą. Horizontali langinė sąrama ir vertikali atrama. Ankstyvame plane papildoma tweeter kapsulė 120 × 30 mm.

| Detalė | Ankstesnio vidinio plano matmenys, mm | Kiekis vienai |
|---|---|---:|
| Šonai | 460 × 320 | 2 |
| Viršus / dugnas | 220 × 276 | 2 |
| Galas | 460 × 220 | 1 |
| Priekis | 460 × 220 | 2 |
| Langinė sąrama | 176 × 220, anga ~120 × 160 | 1 |
| Vertikali sąrama | 22 × 160, koreguojama | 1 |

Ankstesni centrų atstumai nuo viršaus: tweeter 110 mm, viršutinis woofer 270 mm, apatinis 410 mm; porto centras 80 mm nuo apačios. Orientaciniai flanšai / išpjovos: WG 148 / 110 mm, woofer 176 / 146 mm, įleidimas 6 mm. Sąrama ties ~230 mm nuo viršaus. Šie matmenys nesuderinti tarpusavyje ir nėra pjovimo instrukcija.

## 5. R01 – vėlesnė korpuso revizija

R01 pasiūlyta siekiant pašalinti akivaizdų garsiakalbių persidengimą. Išorė 580 × 220 × 320 mm; 22 mm fanera, 44 mm priekis; portas perkeltas į galą. Abu wooferiai bendroje kameroje, viena horizontali langinė sąrama, be papildomos tweeter kapsulės, jei jo galinė kamera uždara. Elektronika prototipe išorėje. Tai buvo pasiūlymai, ne vartotojo patvirtinta galutinė geometrija.

| Ruošinys | Matmenys, mm | Kiekis vienai |
|---|---|---:|
| Priekis | 580 × 220 | 2 |
| Galas | 580 × 220 | 1 |
| Šonai | 536 × 254 | 2 |
| Viršus / dugnas | 220 × 254 | 2 |
| Langinė sąrama | 176 × 254 | 1 |

Sąramos kiaurymė 126 × 204 mm, 25 mm briaunos; apatinė plokštuma 192 mm nuo korpuso apačios. Garsiakalbių centrai nuo viršaus 96, 271, 467 mm. Bendras vidinis tūris 176 × 254 × 536 mm = 23,96 l; sąrama ~0,36 l, papildomai atimami komponentai. Ankstesniame vertinime grynasis tūris ~20,5 l, naudojant bendrą 3,5 l atimtį (estimated).

Brėžinių šaltiniai: `satori_25way_standmount.pdf`, `standmount_internal_plan.pdf`, `Koloneles_korpuso_instrukcija.pdf` (R01). R01 numatytas sausas surinkimas, realių komponentų patikra, sąramos ir sienų klijavimas, sandarinimas, slopinimas, komponentų montavimas, matavimai ir DSP. R01 brėžiniai taip pat nėra CNC leidimas.

## 6. Ankstesni našumo ir kainos lūkesčiai

Numatytas F3 ~40–44 Hz, dažninis atsakas apie 40 Hz–20 kHz ±2,5 dB kambaryje, jautrumas ~87–88 dB, maksimalus SPL ~105 dB porai 1 m atstumu. Visi šie skaičiai yra ankstesnės prognozės, ne matavimai. Tikėtasi natūralių vokalų, mažo nuovargio ir pakankamo boso be subwooferio. Ankstyvas komponentų/korpuso biudžetas ~1 020–1 630 € be darbo, apdaila/darbas +300–800 €; šis įvertis buvo sudarytas dar pasyvaus filtro koncepcijai, todėl nėra galutinė aktyvios sistemos sąmata. Ankstesni orientyrai: Satori ×4 480–600 €, tweeter + WG ×2 160–260 €, KABD kaina pokalbyje svyravo nuo 139 USD iki 200–250 € už vienetą. Nėra patvirtinto galutinio biudžeto.

## 7. Kritinis įvertinimas (archyvo pabaiga)

**Stiprybės:** kokybiški vienodi midwooferiai, racionalus tweeteris, 2.5-way papildomas boso rezervas, individualus DSP valdymas, galimybė koreguoti kambario įtaką ir prototipą. Du wooferiai teoriškai padvigubina išstumiamą oro tūrį ir gali suteikti iki 6 dB daugiau SPL esant vienodai kiekvieno membranos eigai, kai signalai koherentiškai sumuojasi.

**Silpnybės:** 460 mm priekyje netelpa du wooferiai ir waveguide; net naudojant vėliau nurodytą 165 mm flanšą, 2 × 165 + 148 = 478 mm be tarpų. R01 pagerina geometriją, bet neįrodo akustinio tinkamumo. Ankstyvos pjovimo detalės prieštarauja sienelių storiui. WG148R egzistavimas ir suderinamumas nepatvirtinti. Porto ilgis, tūris ir DSP filtrai neoptimizuoti. Tweeter delay kryptis nežinoma; baffle-step lentyna gali dubliuoti antro wooferio kompensaciją. Nepatvirtintas stiprintuvo triukšmas, ventiliatorių garsas, stereo signalo kelias ir apsaugos. Terminalai integruotoje aktyvioje versijoje nereikalingi. Papildoma tweeter kapsulė nereikalinga uždarą galinę kamerą turinčiam modeliui. 230 V dalis reikalauja kvalifikuoto įrengimo.

Ankstesnės peržiūros subjektyvūs balai: wooferiai 9/10, tweeter 8,5/10, koncepcija 8,5/10, stiprintuvas 7/10, DSP 8/10, maitinimas 6,5/10, korpusas 5/10, parengtumas gamybai 4/10. Bendras potencialas 9/10, komponentų pasirinkimas 8,5/10. Tai nėra laboratoriniai rezultatai.

Konkurentai turi patikrintą konstrukciją; negalima teigti, kad V1 juos pranoksta. Projektas perspektyvus, tačiau gamybą stabdyti iki komponentų patvirtinimo, modeliavimo, geometrijos patikros ir prototipo matavimų. Šiame archyve neatlikta naujų internetinių patikrų ar simuliacijų.