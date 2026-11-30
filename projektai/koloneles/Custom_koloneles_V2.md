# Custom kolonėlės V2.0

**Aktyvi stereo 2.5-way sistema | 2026-11-29**

Statusas: atnaujinta savarankiška projekto specifikacija ir prototipo planas. Ne patvirtintas gamybinis projektas. V1.0 išsaugota atskirame archyve. V2.0 išlaiko pasirinktų garsiakalbių ir elektronikos koncepciją, taiso nustatytas klaidas ir nurodo sprendimus, kurie dar turi būti patvirtinti bandymais.

## 1. Tikslai ir projekto ribos

1. Muzika – svarbiausias prioritetas: natūralūs instrumentų tembrai, vientisas vidurys, tolygi sklaida, maži iškraipymai, kokybiškas bosas.
2. TV – aiškūs dialogai, stabilus fantominis centras, vieningas garsumo valdymas ir tinkama garso bei vaizdo sinchronizacija.
3. Filmai – pakankamas žemų dažnių rezervas, tačiau ekstremalus kino SPL nėra tikslas. Subwooferis neprivalomas.
4. Stand-mount: kolonėlės ant stovų arba baldo; ne grindiniai bokštai. Pradinis 460 × 220 × 320 mm apribojimas atšaukiamas kaip fiziškai nesuderinamas su pasirinkta vertikalia garsiakalbių konfigūracija. Nauji gabaritai – pasiūlymas, ne vartotojo patvirtintas maksimumas.
5. Aktyvus DSP, po vieną stiprintuvo modulį kiekvienai kolonėlei, trys nepriklausomai valdomi garsiakalbiai. Natūralios medienos estetika. Gamintojas – Wood4Sound arba pats vartotojas.
6. Racionali kaina. Nekeisti pasirinkto komponento vien dėl kitų modelių populiarumo; alternatyvas nagrinėti tik įrodžius konkrečią problemą. Siekiama konkuruoti su CSS Criton 1TD-X, JBL 4309, ADAM T8V ir Arendal 1723 Monitor/Tower THX pagal vartotojo prioritetus, bet pranašumas dar neįrodytas.

Terminai: **patvirtinta** – šaltiniu pagrįstas faktas arba išlaikomas projekto sprendimas; **estimated** – skaičiavimas ar prielaida; **TBD** – reikia patikrinti arba nuspręsti. Patvirtintas komponento modelis nereiškia patvirtinto visos sistemos našumo ar prekių likučio.

## 2. V1.0 → V2.0 sprendimų registras

| Sritis | V1.0 | V2.0 |
|---|---|---|
| Garsiakalbiai | 2 × MW16P-4 + SB26ADC vienai kolonėlei | Išlaikomi |
| Waveguide | Klaidingai įvardytas kaip SB Acoustics WG148R | Visaton WG 148 R, art. 5176; realūs DIY pavyzdžiai yra, bet reikia adapterio / mechaninės bei akustinės patikros |
| Architektūra | 2.5-way | Išlaikoma; papildoma žemų dažnių šaka nėra be fazės ir sklaidos kompromisų |
| Stiprintuvas | KABD-4100, neaiškus tiltavimas | 4 kanalų režimas, trys atskiri 4 Ω garsiakalbiai, ketvirtas kanalas nutildytas |
| Maitinimas | LRS-350-36 integruotas | Išlaikomas prototipui, išorėje saugiame korpuse; galutinė integracija tik po triukšmo ir šilumos bandymų |
| Stereo signalas | Neišspręstas | Vienas bendras stereo šaltinis su reguliuojamu analoginiu L/R išėjimu, po vieną mono signalą kiekvienai kolonėlei |
| Korpusas | 460 × 220 × 320; vėliau R01 580 × 220 × 320 | 580 × 240 × 350 mm pradinis modeliavimo kandidatas; neto tūris ir fizinis išdėstymas dar optimizuojami |
| Portas | Ø68 × 160 mm, 42 Hz | Skersmuo, ilgis, vieta ir derinimas parenkami modeliuojant; ankstesnis portas nepatvirtintas |
| Sąramos | Persikertančios su komponentais | Tikros langinės sąramos su kiaurymėmis; CAD susikirtimų patikra |
| Tweeter kapsulė | Papildoma medinė dėžutė | Pašalinama; tweeteris turi galinę kamerą |
| DSP | Iš anksto fiksuoti filtrai, EQ ir delay | Matavimais optimizuoti akustiniai filtrai, ribotuvai, HP apsauga ir atskiras kambario EQ |
| Gamyba | Brėžiniai prieš akustinį modeliavimą | Modeliavimas → CAD → vienas prototipas → matavimai → galutinė pora |

## 3. Komponentų sąrašas (stereo porai)

Nurodomi konkretūs išlaikomi modeliai, o ne biudžetinių pakaitalų katalogas. Nuorodos į gamintojus ir ankstesnius tiekėjus nėra likučių ar galutinio pristatymo į Lietuvą patvirtinimas. Pirmajam prototipui užtenka pusės garsiakalbių, stiprintuvų ir maitinimo blokų kiekio.

| Komponentas | Modelis / specifikacija | Kiekis | Sprendimas / nuoroda |
|---|---|---:|---|
| Midwoofer | SB Acoustics Satori MW16P-4, 4 Ω | 4 | Palikti; [gamintojas](https://sbacoustics.com/product/6%C2%BDin-satori-mw16p-4/) |
| Tweeter | SB Acoustics SB26ADC-C000-4 | 2 | Palikti; [gamintojas](https://sbacoustics.com/product/sb26adc-c000-4/) |
| Waveguide | Visaton WG 148 R, art. 5176 | 2 | Kandidatas, patikrinti adapterį; [gamintojas](https://www.visaton.de/en/products/accessories/waveguides-and-horns/waveguide-wg-148-r) |
| WG adapteris / tarpinė | SB26ADC ir WG148R pritaikymas | 2 | TBD, pagal realias dalis; ne užsakyti atsitiktinio adapterio |
| DSP stiprintuvas | Dayton Audio KABD-4100 | 2 | Palikti prototipui; [SoundImports](https://www.soundimports.eu/en/dayton-audio-kabd-4100.html) |
| Maitinimas | Mean Well LRS-350-36, 36 V, 9,7 A | 2 | Palikti prototipui; [Lemona](https://www.lemona.lt/impulsinis-maitinimo-saltinis-36v-9-7a-uzdaras-mean-well.html) |
| DSP programatorius | Dayton KPX arba ICP1, pagal gamintojo instrukciją | 1 | Nauja būtina įranga abiem plokštėms programuoti |
| Garso šaltinis / preamp | HDMI ARC, reguliuojamas analoginis stereo išėjimas, pvz. WiiM Ultra | 1 | Naujas sistemos reikalavimas; konkretus modelis dar nepatvirtintas |
| Bass-reflex portas | Flared, Ø68–80 mm tiriamas vidinis skersmuo | 2 | TBD po modeliavimo; nepirkti pagal V1 ilgį |
| Akustinis slopinimas | Veltinis ir polyfill | Pagal poreikį | Palikti; kiekis ir išdėstymas derinami |
| Sandarinimo juosta | Speaker gasket tape | 1 rulonas | Palikti |
| Korpusas | Beržinė fanera, medienos apdaila, klijai | 2 | Po CAD; prototipui be brangios apdailos |
| Montavimas | Įvorės, varžtai, kabelių fiksavimas, vidiniai laidai | 2 rinkiniai | Pagal patvirtintus komponentus |
| Signalas / maitinimo jungtys | Line-level įėjimas, saugi DC jungtis arba kvalifikuotai įrengta AC dalis | 2 rinkiniai | Aktyviai sistemai; įprasti binding posts nereikalingi |
| Tweeter apsauga | Nuoseklus apsauginis kondensatorius ir DSP apsauga | 2 | Vertė, įtampa ir įtaka akustinei fazei TBD |
| Matavimo įranga | Kalibruotas UMIK-1, stovas, REW; impedanso matavimo įranga | 1 rinkinys | Nauja projekto įranga, galima skolintis |

Pirkimo seka: patvirtinti WG suderinamumą ir tikslius modelius → įsigyti vieno prototipo dalis → patikrinti → tik tada likusią poros dalį. Jei perkama po vieną, įvertinti galimus gamybos partijų skirtumus. Pasyviai aušinamas PSU ar kitas stiprintuvas svarstomi tik jeigu dabartinė elektronika neįvykdo bandymų kriterijų.

## 4. Akustinė architektūra ir garsiakalbiai

Vienoje kolonėlėje viršuje montuojamas SB26ADC su waveguide, po juo pagrindinis MW16P-4, dar žemiau papildomas MW16P-4. Abu wooferiai dirba vienoje bendroje bass-reflex kameroje. Pagrindinis wooferis groja nuo boso iki aukštųjų šakos kirtimo; papildomas palaipsniui slopinamas ties keliais šimtais Hz. Jis neperima boso iš pagrindinio, o papildo jį. Portas yra akustinė anga, ne ketvirtas garsiakalbis.

| MW16P-4 parametras | Gamintojo nominali reikšmė |
|---|---:|
| Nominali varža | 4 Ω |
| Fs | 28 Hz |
| Qts | 0,27 |
| Vas | 50,2 l |
| Jautrumas | 90,5 dB / 2,83 V / 1 m |
| Sd | 119 cm² |
| Linijinė eiga viena kryptimi | 6 mm |
| Nominali galia | 60 W |
| Ritės induktyvumas | 0,15 mH |

Šaltiniai [S1], [S2]. Jautrumas prie 2,83 V nėra 1 W jautrumas 4 Ω apkrovai. 165 mm flanšas ir ~140 mm išpjova – ankstesnės peržiūros duomenys, prieš frezuojant tikrinti aktualų techninį brėžinį ir realų vienetą. T/S tolerancijas įtraukti į modeliavimo analizę.

Du vienodi wooferiai turi 238 cm² bendrą membranų plotą ir 142,8 cm³ teorinį vienkryptį linijinį išstumiamą tūrį, palyginti su vieno 71,4 cm³. Esant koherentiniam sumavimuisi ir vienodai kiekvienos membranos eigai, teorinis boso SPL prieaugis iki 6 dB. Tai nėra garantija realiame korpuse. Esant tam pačiam SPL mažesnė eiga gali mažinti nelinijinius iškraipymus. Tuo pačiu apatinis wooferis didina kainą ir korpusą, o jo fazė bei vertikali sklaida turi būti kontroliuojamos. Aktyvus 2-way bandymas tame pačiame prototipe su nutildyta apatine šaka yra diagnostinis A/B bandymas, ne naujas produktų variantas; bendroje kameroje neveikiantis wooferis mechaniškai sąveikauja su aktyviu, todėl tai nėra tikslus vieno wooferio korpuso palyginimas.

SB26ADC – 4 Ω aliuminio kupolo tweeteris su galine kamera. Jo kaina nėra kokybės apribojimo įrodymas; svarbiau iškraipymai ir sklaidos suderinimas kirtimo zonoje. Nereikia papildomos medinės kapsulės. Žemas kirtimas galimas tik patvirtinus tweeterio eigą, iškraipymus ir waveguide rezultatą.

### Waveguide: esminė V2.0 pataisa

WG 148 R yra Visaton gaminys, art. 5176, 148 mm skersmens, skirtas 25 mm kupolams [S3]. Rasti realūs SB26ADC ir WG148R derinio DIY projektai [S4, S5]. Vienas 2026 m. projekto autorius aprašo papildomas tvirtinimo angas bei tarpelį, kurį pašalinus pagerėjo matavimai. Tai pagrindžia koncepcijos įgyvendinamumą, tačiau nėra oficialus mechaninio suderinamumo sertifikatas ar mūsų projekto matavimas.

Privaloma: patikrinti flanšą, tvirtinimo geometriją, akustinio kaklelio perėjimą ir adapterį; nedaryti negrįžtamų pakeitimų tweeteriui, kol nepatikrinta konstrukcija. Išmatuoti tweeterį su WG ir be jo ant numatytos priekinės panelės 0–60° kampais, taip pat iškraipymus. Nustatyti, ar galima gauti tolygų wooferio ir tweeterio sklaidos perėjimą. Jei nepavyksta, sustabdyti šį etapą ir tik tada nagrinėti pakaitalą.

## 5. Korpusas: modeliavimo ir CAD specifikacija

### 5.1. Tūris ir gabaritai

Pradinis kandidatų intervalas: 25–30 l grynojo akustinio tūrio abiem wooferiams, Fb 38–42 Hz. Papildomai modeliuoti mažesnį ~20 l ir didesnį ~35 l variantus kaip kontrolinius taškus. Intervalas yra inžinerinė hipotezė, ne optimizavimo išvada.

| Variantas | Išorė A × P × G, mm | Bendras vidinis tūris | Neto, atėmus 3,5 l (estimated) |
|---|---|---:|---:|
| V1 pradžia | 460 × 220 × 320 | 18,60 l | 15,10 l |
| R01 | 580 × 220 × 320 | 23,96 l | 20,46 l |
| V2 kandidatas | 580 × 240 × 350 | 29,84 l | 26,34 l |

Skaičiavimas: 22 mm sienos, 44 mm priekis, 22 mm galas. V2 vidus 536 × 196 × 284 mm. 3,5 l atimtis nėra išmatuota: į ją turi patekti garsiakalbių, porto, sąramų, adapterių ir kitų akustinėje kameroje esančių detalių tūriai. Elektronikos kamera, jei atsiras, atimama papildomai, jei užima šį tūrį; būtina išlaikyti galutinį pasirinktą neto tūrį. V2 kandidatas iš pradžių numatytas su išorine elektronika.

### 5.2. Medinė konstrukcija

Siūloma 22 mm beržinė fanera, 44 mm laminuota priekinė plokštė, nuimamas sandarus galas prototipui (jei CAD ir tvirtinimas leidžia), viena ar dvi horizontalios langinės sąramos. Apdaila, briaunų užapvalinimas ir frezavimas tik patvirtinus geometriją. Sąramų funkcija – mechaniškai susieti sienas, ne padalyti kamerą į uždarus tūrius. Naudoti išpjautą vientisą rėmą, ne pilną lentą. Nuožulniai išfrezuoti wooferių angų vidines briaunas ten, kur tai netrukdo varžtams ir tvirtumui.

Principinė priekinė projekcija (ne masteliu):

```
       240 mm
   ┌───────────────┐
   │      (HF)     │  waveguide
   │               │
   │     (MID)     │  pirmas MW16P
   │               │
   │     (LOW)     │  antras MW16P
   │               │
   └───────────────┘  580 mm aukštis
   Portas gale: vieta TBD.
```

Langinės sąramos pavyzdys, žiūrint statmenai į jos plokštumą (ne masteliu):

```
     284 mm gylis
   ┌─────────────────────┐
   │  ┌───────────────┐  │
   │  │               │  │
   │  │    KIAURAI    │  │  196 mm plotis
   │  │               │  │
   │  └───────────────┘  │
   └─────────────────────┘
```

Jei naudojama 22 mm fanera ir 25 mm rėmo briaunos, teorinė 196 × 284 mm sąrama su 146 × 234 mm kiauryme užimtų ~0,47 l. Tai tik geometriškai nuoseklus ruošinio pavyzdys, ne patvirtintas sąramos dydis ar vieta; tikrinti, ar nesikerta su krepšiais, magnetais, portu ir jų aptarnavimo erdve.

### 5.3. Preliminarūs faneros ruošiniai (vienai kolonėlei)

Vienas nuoseklus sujungimo būdas: pilno aukščio ir pločio priekinė bei galinė plokštės, tarp jų viršus ir dugnas visu pločiu, šonai tarp viršaus ir dugno. Matmenys iki apdirbimo, be frezavimo, užlaidų ar faneruotės.

| Detalė | Matmenys, mm | Storis | Kiekis |
|---|---|---:|---:|
| Priekinė plokštė | 580 × 240 | 22 | 2 (laminuoti) |
| Galinė plokštė | 580 × 240 | 22 | 1 |
| Viršus ir dugnas | 240 × 284 | 22 | 2 |
| Šoninės sienos | 536 × 284 | 22 | 2 |
| Langinė sąrama | 196 × 284 | 22 | 1–2 (TBD) |

**Nepjauti pagal šią lentelę**, kol nepatvirtinti akustiniai parametrai, realūs komponentai, sujungimo metodas ir visas CAD modelis. Lentelė skirta parodyti, kaip tiksliai susidaro nurodyti gabaritai, o ne išduoti gamybos leidimą.

Priekinės panelės geometrijos patikrai galima pradėti nuo X = 120 mm visiems garsiakalbiams, Y nuo viršaus 95 / 260 / 445 mm. Darant prielaidą, kad diametrai 148 / 165 / 165 mm, atitinkami tarpai tarp flanšų būtų 8,5 ir 20 mm, viršuje 21 mm, apačioje 52,5 mm. Tai patikrina tik apskritimų nesikirtimą; ne varžtus, adapterį, įleidimus, sklaidą ar sąramų vietas. Galutinį tweeterio ir pagrindinio wooferio atstumą minimizuoti pagal mechaninę bei akustinę patikrą. Korpusą derinti prie stovų / baldų taip, kad klausymo ašis atitiktų ausų aukštį.

### 5.4. Bass-reflex portas

Modeliuoti Ø68, 75 ir 80 mm vidinius diametrus, ne išorinius flanšus. Didesnis diametras mažina oro greitį, bet didina ilgį, užimamą tūrį ir gali sukelti vamzdžio rezonansus. Pirmenybė galiniam portui kaip geometriškai paprastesniam, jeigu už kolonėlės pakanka vietos. Jei baldas to neleidžia, reikia perprojektuoti porto vietą, o ne daryti persikertančias skyles priekyje. Priekinis portas pats savaime nepašalina sienų sukeliamos žemųjų korekcijos.

Pirminis Helmholtz įvertis (ne simuliacija): L_eff = c²S / ((2πFb)²Vb), c = 343 m/s, Vb = 26,3 l, Fb = 40 Hz, S = πd²/4. Apytikslė fizinė reikšmė, atėmus 0,73d kaip galų korekciją:

| Vidinis diametras | Plotas | Efektyvus ilgis | Fizinis ilgis (estimated) |
|---|---:|---:|---:|
| 68 mm | 36,3 cm² | 257 mm | 207 mm |
| 75 mm | 44,2 cm² | 313 mm | 258 mm |
| 80 mm | 50,3 cm² | 356 mm | 298 mm |

Realūs flared galai, montavimo siena ir artimos kliūtys pakeičia korekciją. 284 mm vidinis gylis neleidžia automatiškai sutalpinti ilgo Ø80 mm tiesaus porto su būtinu tarpu. Net Ø68 mm tikrinti pagal tikrą portą, magnetus ir oro įėjimo erdvę. Jei modelis reikalauja didesnio diametro, nagrinėti realų ilgesnio porto išdėstymą ar geometrijos korekciją, ne aklai jį trumpinti. Portas turi būti keičiamo ilgio prototipe. Derinimą patikrinti impedanso ir near-field matavimais. V1 nurodytas 160 mm nėra V2 specifikacija.

### 5.5. Modeliavimas prieš CAD užšaldymą

Naudoti VituixCAD Enclosure arba kitą įrankį, palaikantį bass-reflex ir kelių garsiakalbių modelius. Žemuose dažniuose abu vienodi garsiakalbiai turi bendrą tūrį ir atskirą elektrinį valdymą. Vieno garsiakalbio ekvivalentas tinka tik identiškam koherentiniam sužadinimui; kai 0.5-way filtras pradeda veikti, naudoti abiejų šakų modelį. Modeliuoti impedansą, FR, membranų eigą, porto greitį, grupinį vėlinimą, galios ribas ir jautrumą T/S tolerancijoms. Atskirai vertinti vertikalią/horizontalią sklaidą naudojant realius FRD/ZMA ir akustinius centrus. Nenaudoti vien gamintojo tiesinės ašies kreivės kaip pilnos kolonėlės modelio.

## 6. Elektronika ir stereo signalas

```
 TV (HDMI ARC, PCM stereo) ─┐
                           ├─ Bendras preamp / streamer ─ L line out → Kairė KABD
 Muzika / tinklo šaltinis ───┘                            └ R line out → Dešinė KABD

 Kiekvienoje kolonėlėje:
  36 V PSU → KABD-4100 → CH1 tweeter (apsauga)
                      ├→ CH2 pagrindinis MW16P-4
                      ├→ CH3 papildomas MW16P-4
                      └→ CH4 nutildytas, neprijungtas
```

CH numeriai yra siūlomas loginis priskyrimas, tikrinti konkrečios plokštės jungčių bei DSP maršrutizavimo schemą. Analoginis mono signalas paskirstomas trims DSP šakoms. L ir R garsumas keičiamas vienoje vietoje; atskirų kolonėlių gain vienodas ir sukalibruotas. Neprojektuoti dviejų savarankiškai veikiančių Bluetooth imtuvų kaip sinchroninės stereo poros. Bluetooth gali būti bendro šaltinio papildoma funkcija. Vidinis Dayton Bluetooth 5.0 aptX HD nėra HDMI ARC pakaitalas ir negarantuoja mažos TV delsos.

KABD-4100 turi ADAU1701 DSP, 4 kanalus, deklaruojamą 4 × 100 W prie 6 Ω ir 36 V, leistiną 4–8 Ω apkrovą, rekomenduojamą 36 V / 5–10 A maitinimą, darbinį 10–39 V diapazoną [S6, S7]. Deklaruojamas SNR 97 dB konkrečiomis gamintojo bandymo sąlygomis; THD+N 0,07 % prie 10 W, 6 Ω, 1 kHz [S7]. Tai nėra visų režimų iškraipymų ar akustinio triukšmo garantija. Nenaudoti tiltavimo. Gamintojo 2.1 režimas yra 2 × 100 + 1 × 200 W, o ne V1 minėtas 2 × 200 + 1 × 100 W. Aktyvioje 2.5-way sistemoje kiekvienas garsiakalbis jungiamas prie atskiro kanalo; klasės D diferencialinių išėjimų minusų tarpusavyje ar su korpusu nejungti.

Mean Well 36 V / 9,7 A / 349,2 W su ventiliatoriumi [S8]. Prototipe laikyti išorėje, atskirame saugiame korpuse, su tinkama DC jungtimi ir kabeliu. 230 V dalį įrengia kvalifikuotas specialistas: liesti neleidžiantys gnybtų gaubtai, tinkamas įžeminimas, įvado apsauga, įtampos pasirinkimas pagal tinklą, kabelių fiksavimas, tinkamas aušinimas. Patikrinti 36 V išėjimą ir transientus; neviršyti Dayton 39 V ribos. Galutinė aktyvi kolonėlė gali turėti atskirą ventiliuojamą elektronikos kamerą, sandariai atskirtą nuo bass-reflex tūrio, jei ji nekliudo neto tūriui ir patvirtinama temperatūra bei triukšmas. Niekada nedaryti aušinimo angų tiesiai į akustinę kamerą.

## 7. DSP specifikacija

Naudoti SigmaStudio ir suderinamą KPX/ICP1 pagal gamintojo instrukciją [S6]. Išsaugoti šaltinio projektą, kanalų map, plokštės reviziją, gain struktūrą, filtrų ir saugaus paleidimo dokumentaciją. Programuoti ir patikrinti su saugia apkrova prieš prijungiant tweeterį. Apsaugos kondensatorius nėra pasyvus crossoveris; vertę pasirinkti ir įtraukti į akustinį projektavimą. DSP turi saugiai startuoti ir po maitinimo perkrovimo.

| DSP sritis | Pradinis bandymo tikslas (ne galutinis presetas) |
|---|---|
| HF ↔ MID | Akustinis LR4 apie 1,8–2,0 kHz, jei WG, iškraipymų ir sklaidos matavimai leidžia; tirti ~1,6–2,2 kHz |
| LOW papildoma šaka | Pradėti tirti LP ~250–500 Hz; nuolydis, gain ir fazė pagal baffle step bei vertikalią sklaidą |
| Bass apsauga | HP žemiau derinimo, dažnis ir nuolydis pagal eigą; preliminariai tirti 30–35 Hz |
| Baffle step | Suderinti papildomo wooferio lygį ir filtrą; nepridėti automatiškai V1 +3 dB lentynos |
| Delay / polarity | Nustatyti iš su laiko atskaita atliktų matavimų ir akustinės sumos; ne fiksuotas +0,2 ms tweeteriui |
| Garsiakalbių apsauga | Peak/excursion ir šiluminis RMS ribojimas pagal įtampą, impedansą, matavimus ir galią; patikrinti klipavimą |
| EQ | Pirma laisvo lauko / gated derinimas, tik po to atskiras kambario EQ; nekoreguoti gilių kambario nulinių taškų dideliu boost |

Akustinis LR4 yra galutinis garsiakalbio su korpusu ir filtru nuolydis, ne vien elektrinis ketvirtos eilės blokas. Aplink kirtimą vertinti individualias amplitudes ir fazes, normalią sumą bei invertuoto poliškumo kontrolinį matavimą. Nustatyti, kad abu wooferiai tinkamai sumuotųsi žemame diapazone. Apatinės šakos nebuvimas virš kirtimo nėra absoliutus: filtrai slopina palaipsniui. Aktyvus DSP nesumažina būtinų matavimų kiekio iki nulio.

Muzikos profilis: neutralus bazinis atsakas, vartotojo skonio korekcija atskirai. TV profilis: dialogų suprantamumą vertinti klausant, tik jei reikia švelni EQ ar dinamikos korekcija. Filmų profilis: apsaugoti nuo per didelės žemo boso eigos. Režimų pakeitimas negali išjungti apsaugų. Patikrinti TV lip-sync ir garsumo valdymą realiame šaltinyje.

## 8. Matavimo, bandymų ir priėmimo planas

| Bandymas | Siūlomas priėmimo kriterijus / tikslas (ne esamas rezultatas) |
|---|---|
| Mechanika | CAD nėra susikirtimų, visos angos ir varžtai patikrinti realiomis dalimis, sąramos turi kiaurymes, pakanka oro tarpų |
| Tūris ir portas | Patvirtintas neto tūris, išmatuotas Fb artimas modelio tikslui; prie numatyto SPL negirdimas porto švilpimas |
| Amplitudė | Siekti ±2,5 dB ~100 Hz–16 kHz gated/near-field sujungtame atsake, atskirai nurodyti matavimo langą ir žemųjų metodą |
| Bosas | Siekti F3 apie 40 Hz, jei eiga ir porto greitis leidžia; neaukoti švaraus boso dėl dirbtinai gilaus skaičiaus |
| Kryptinė sklaida | Horizontalūs 0°, ±15°, ±30°, ±45°, ±60°; vertikalūs 0°, ±10°, ±20°; be ryškaus kirtimo zonos sklaidos lūžio klausymo lange |
| Iškraipymai / SPL | 76, 86, 96 dB / 1 m lygiai, jei saugu; atskirai THD, H2/H3, kompresija, maksimalus naudingas SPL su nurodytu dažniu ir slenksčiu |
| Triukšmas | Tyliame kambaryje įvertinti tweeterio šnypštimą ir ventiliatorius 1 m bei klausymo vietoje; dokumentuoti aplinkos foną, su signalu ir be jo |
| Šiluma / elektra | Ilgesnis reprezentatyvus muzikos bandymas ir apkrovos testas pagal komponentų ribas; be neleistinos temperatūros, klipavimo ar apsaugos trigerių normaliai klausant |
| Stereo / TV | Teisingi L/R kanalai, fantominis centras, abiejų kanalų lygiai sutampa, nėra girdimo vėlavimo ar ground-loop triukšmo |
| Klausymas | Muzika ir dialogai tyliu bei įprastu garsumu; palyginti vienodai suvienodinus lygį; patikrinti kelias klausymo vietas ir pastatymą ant baldo / stovų |

Matavimai: REW ir individualus mikrofono kalibravimo failas; pastovi mikrofono vieta, laiko atskaita, tinkamas gating, wooferių ir porto near-field su mastelio ir fazės korekcija. Jei įmanoma, pilnas kampinis matavimų rinkinys ir VituixCAD sklaidos grafikai. Saugus lygis svarbiau už bandymo skaičius. Pakartoti galutinei porai, nes gamybos tolerancijos ir elektronikos integracija gali pakeisti rezultatą.

## 9. Kainos ir vertės vertinimas

V1 ankstesni orientaciniai įverčiai nėra dabartinė patvirtinta sąmata. Naudojant paskutinės V1 lentelės orientyrus, 4 × 175 € wooferiai, 2 × 55 € tweeteriai, 2 × 129 € KABD, 2 × 25 € PSU sudaro apie 1 118 € dar iki WG, porto, korpuso, DSP programatoriaus, matavimo įrangos, preamp ir darbo. Šie skaičiai yra istoriniai estimated, ne dabartiniai pasiūlymai. Visaton WG148R gamintojo parduotuvėje paieškoje matyta 22,75 €/vnt. kaina [S9], tačiau siuntimas, likutis, PVM ir galutinė kaina nepatvirtinti.

V2 biudžetą sudaryti iš atskirų eilučių: garsiakalbiai + WG/adapteris; DSP/PSU; mediena ir mechaninės dalys; signalo įranga; apsauga ir saugus elektronikos korpusas; matavimo/programavimo įranga; prototipo mediena; galutinė apdaila ir darbas. Nelyginti pliko DIY BOM su paruoštų komercinių kolonėlių kaina: įtraukti šaltinį, darbo laiką, galimų nesėkmingų prototipų kainą ir garantijos skirtumus. Tiksli V2 sąmata TBD. Pirmas prototipas mažina riziką išleisti visą biudžetą dar neįrodžius rezultato.

## 10. Darbų eiliškumas ir taisyklės agentams

1. **Patvirtinti komponentus.** Gauti gamintojų brėžinius, realių komponentų matmenis ir WG adapterio koncepciją. Surinkti aktualias pirkimo nuorodas bei kainas, tikrinti kiekius, ne siūlyti atsitiktinių alternatyvų.
2. **Akustinis modeliavimas.** Užfiksuoti T/S, apkrovas ir galios prielaidas; palyginti tūrius, Fb ir portus. Išsaugoti modelį, grafikus ir išvadą. Jei nėra modeliavimo įrankio arba patikimų duomenų, pažymėti blocker, ne sukurti išgalvotą grafiką.
3. **CAD ir mechanika.** Sukurti parametrinį 3D modelį su realiomis dalimis, sąramomis ir portu. Patikrinti susikirtimus, neto tūrį, varžtų erdvę, frezavimo gylį, klijavimo ir įdėjimo eiliškumą. Tik tada parengti ortografinius, pjūvio, izometrinius ir išskleistus brėžinius bei cut-list.
4. **Vienos kolonėlės prototipas.** Neapdailinta fanera, išorinė saugi elektronika, keičiama porto konfigūracija. Sausas surinkimas prieš klijavimą, sandarinimas, montavimas, fizinis patikrinimas.
5. **Matavimai ir DSP.** Atskirų šakų matavimai, akustinio crossoverio optimizacija, apsaugos, triukšmas ir temperatūra. Užfiksuoti preseto versiją bei žalius matavimo failus.
6. **Klausymo patikra.** Vartotojo prioritetų tvarka; jei reikia, keisti tik parametrą, kurio problema identifikuota. Registruoti prieš/po rezultatus.
7. **Galutinė stereo pora.** Tik patvirtinus prototipą, elektronikos integraciją ir naują neto tūrį. Pakartoti matavimus, parengti eksploatavimo instrukciją, saugų jungimą ir galutinę sąmatą.

Agentas turi laikytis plano: orkestravimas, duomenų surinkimas, validavimas, modeliavimas ir gamybinių failų sudarymas – atskiri etapai. Nespręsti trūkstamų duomenų išgalvojant skaičius. Nepereiti prie gamybos ar nekeisti pagrindinių komponentų be aiškiai užfiksuotos priežasties ir vartotojo patvirtinimo, jei keičiasi sutarta architektūra. Galutiniuose brėžiniuose turi būti aiškiai matomos medinės sienos, jų storis ir tikros kiaurymės; ne persidengiantys permatomi blokai. Pateikti detalės vaizdą iš visų reikalingų pusių ir surinkimo žingsnius kaip baldų instrukcijoje. Patikrinti, kad kiekvieno gamybinio brėžinio matmenys sutampa su CAD ir BOM. Nevadinti eskizo CNC failu.

## 11. Kritinis įvertinimas ir likę kompromisai

Stiprybės: aukštos klasės Satori, racionalus SB26ADC, didesnis 2.5-way žemųjų rezervas, individuali DSP kontrolė, galimybė pritaikyti kambariui bei klausymo įpročiams. WG koncepcijai rasti realūs precedentai; nereikia pirkti egzotinių komponentų vien dėl kainos. Vieno prototipo metodas leidžia pašalinti daug rizikos prieš galutinę porą.

Silpnybės: du brangūs vienodi midwooferiai vienoje kolonėlėje, nemažas korpusas, sudėtingesnė vertikali sklaida, potencialus bendros kameros sąveikos poveikis, ilgas portas, nepatvirtintas adapteris, ventiliatorių ir foninio triukšmo rizika, išorinio šaltinio bei matavimo įrangos kaina. Integravus elektroniką gali tekti didinti korpusą arba pakeisti jos išdėstymą. 2.5-way nebūtinai geresnė už kokybišką 2-way; tai sąmoningas kompromisas dėl boso ir dinamikos be atskiro subwooferio. Gerai realizuota 3-way taip pat nebūtinai blogesnė dėl papildomo crossoverio.

Konkurentų atžvilgiu: V2 turi potencialą konkuruoti su CSS Criton 1TD-X ir JBL 4309 vidutinių dažnių kokybe, tačiau be suderinamų matavimų to negalima teigti kaip fakto. Arendal 1723 turi didesnių garsiakalbių ir akustinio rezervo pranašumą; ADAM T8V jau yra gamykliškai suderinta aktyvi sistema. V2 stiprybė būtų individualus DSP ir pritaikymas, ne automatinė pergalė prieš visus konkurentus. Ankstesnis 9/10 potencialo balas buvo subjektyvus, ne laboratorinis. Naujų kokybės balų be prototipo nepriskiriame.

**Atviri vartai prieš gamybą:** WG mechanika ir matavimai; patikimas T/S modelis; galutinė neto kamera ir porto geometrija; patvirtintas CAD bei cut-list; KABD triukšmas ir apsauga; saugus PSU ir galutinė integracija; realus stereo šaltinis; matavimais patvirtinti DSP filtrai ir galutinės poros bandymas. Kol šie klausimai neuždaryti, V2.0 yra projektas prototipui, o ne pagaminti paruoštas komercinis produktas.

## 12. Šaltiniai ir tikrinimo ribos

Pagrindas: `Custom_koloneles_V1.md`, ankstesnės R01 korpuso instrukcijos ir projekto pokalbyje atlikta kritinė peržiūra. Papildomai 2026-11-29 patikrinti šie vieši šaltiniai:

- [S1] [SB Acoustics – MW16P-4 gaminio puslapis ir techninė specifikacija](https://sbacoustics.com/product/6%C2%BDin-satori-mw16p-4/).
- [S2] [HiFiCompass – MW16P-4 nepriklausomų matavimų puslapis](https://hificompass.com/en/speakers/measurements/satori/satori-mw16p-4).
- [S3] [Visaton – WG 148 R, art. 5176](https://www.visaton.de/en/products/accessories/waveguides-and-horns/waveguide-wg-148-r).
- [S4] [diyAudio – SB26ADC + WG148R projektas, 2026 m.](https://www.diyaudio.com/community/threads/sb26adc-c0004-wg-148r-sb20pfcr30-4.437825/) – praktinis montavimo ir tarpo problemos pavyzdys, ne gamintojo rekomendacija.
- [S5] [diyAudio – SB26ADC ir Visaton WG148 adapterio projektas](https://www.diyaudio.com/community/threads/a-try-to-build-a-studio-monitor-like-speaker.378842/page-4) – bendruomenės projektas.
- [S6] [Dayton Audio – KABD-4100](https://www.daytonaudio.com/product/1870/kabd-4100-4-x-100w-all-in-one-amplifier-board-with-dsp-and-bluetooth-5-0-aptx-hd), [naudojimo instrukcija](https://www.daytonaudio.com/images/resources/325-434--dayton-audio-kabd-4100-user-manual-v1.pdf).
- [S7] [SoundImports – KABD-4100 specifikacijos](https://www.soundimports.eu/en/dayton-audio-kabd-4100.html).
- [S8] [Mean Well – LRS-350 serijos specifikacija](https://www.meanwell.eu/Upload/PDF/LRS-350/LRS-350-SPEC.PDF).
- [S9] [Visaton – gamintojo parduotuvės katalogas](https://www.visaton.de/index.php/en/online_shop).
- [S10] [SB Acoustics – SB26ADC-C000-4 gaminio puslapis](https://sbacoustics.com/product/sb26adc-c000-4/), [techninė specifikacija](https://sbacoustics.com/wp-content/uploads/2020/02/SB26ADC-C000-4.pdf).

Techninės specifikacijos ir DIY precedentai patikrinti tiek, kiek leido viešai prieinami puslapiai; gamintojo SB26ADC puslapio pilnas atidarymas nepavyko, todėl jo galutinį techninį brėžinį dar reikia sutikrinti. Neatlikta pilna prekybos likučių patikra, akustinė simuliacija, CAD susikirtimų patikra, realių komponentų ar prototipo matavimai. Tūrio, sąramos, geometrinių tarpų ir Helmholtz įverčiai yra skaičiavimai iš nurodytų prielaidų. Jie nėra patvirtinti gamybiniai matmenys.