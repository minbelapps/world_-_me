[user]
Man truksta kokybisku laidu, turimi laidai rinkinyje labai prasti ir nepatogus, laidai su adatom is abieju pusiu.

Galvoju uzsisakyti:
https://www.duino.lt/moduliu-jungimui/13544-arduino-mot-vyr-laidai-montavimui-40vnt-20cm.html
arba
https://www.anodas.lt/jungiamuju-laidu-rinkinys-justpi-20cm-3-x-40-vnt-l-l-k-k-l-k-120-vnt

Klausimas, gali dar ka nors uzsisakyti tuo paciu uzsakymu:
1. kas butu naudinga mokintis
2. kas butu naudinga ateities projektams
3. kad kazkas butu is "akvariumo-led-T-variantai.md" (bus daromas pirkimo uzsakymas atskirai,bet jei kazkas bus uzsakyta dabar - gerai)
4. kad kazkas butu is "akvariumo-led-pasiulymai.md" (bus daromas pirkimo uzsakymas atskirai,bet jei kazkas bus uzsakyta dabar - gerai)

Papildoma parduotuve is kurios galima siulyti: https://hobitronika.lt/mikrovaldikliai/


P.S. Tiesa, patogiausia, kad viskas vienoje parduotuveje
P.S  gali buti ir kitos (nenurodytos) parduotuves
[/user]


[Codex]

## Ką dėčiau į vieną užsakymą

Rinkčiausi **Anodas.lt: justPi laidai + multimetras, jei jo dar neturi + IRLZ44N rinkinys**, jei nori išbandyti analoginės LED juostos valdymą. Vien laidų tipų problemai išspręsti pakanka justPi. Pagal [turimos įrangos sąrašą](../../R1-turima-iranga.md) jau turi UNO, dvi Mega plokštes (vieną su ESP8266) ir rinkinyje numatytą 400 skylių maketinę plokštę.

| Ką pirkti | Kam pravers | Puslapyje matyta kaina |
| --- | --- | --- |
| [justPi, 20 cm, 3 × 40 laidų](https://www.anodas.lt/jungiamuju-laidu-rinkinys-justpi-20cm-3-x-40-vnt-l-l-k-k-l-k-120-vnt) | Gauni po 40 kiekvieno tipo. Kištukas–lizdas iš UNO lizdo į relės ar HC-SR04 išsikišusį kontaktą, kištukas–kištukas iš UNO į maketinę plokštę, lizdas–lizdas tarp dviejų išsikišusių kontaktų. | 7,40 € |
| [UNI-T UT33D+ multimetras](https://www.anodas.lt/universalus-multimetras-uni-t-ut33d-740150513) | Jeigu dar neturi. Pirmi darbai: išjungtoje grandinėje tikrinti įtartiną laidą ir maketinės plokštės jungtis, įjungtoje USB grandinėje matuoti 5 V tarp „5V“ ir „GND“ (bendro atskaitos taško). | 15,50 € |
| [IRLZ44N, 5 vnt.](https://www.anodas.lt/tranzistorius-n-mosfet-irlz44n-tht-5-vnt) | MOSFET yra tranzistorius, kuriuo UNO arba Mega 5 V signalas valdo atskirą LED apkrovą. Keturi vienetai keturiems analoginės RGBW juostos kanalams ir vienas atsarginis. Pradėčiau nuo vieno kanalo. | 10,10–11,50 € |
| [DS18B20 zondas, 1 m](https://www.anodas.lt/ds18b20-skaitmeninis-temperaturos-jutiklis-atsparus-vandeniui-1m) | Pasirinktinai ateities projektams. Skaitmeninės temperatūros nuskaitymas ir registravimas per USB, vėliau – akvariumo temperatūros stebėjimas, patikrinus zondo tinkamumą ilgalaikiam panardinimui. Arduino bandymui pravers 4,7 kΩ rezistorius tarp duomenų kontakto ir 5 V, jei tokio nėra K1. | 4,00 € |
| [MB-102, 830 skylių](https://www.anodas.lt/maxi-maketavimo-plokstele-830-lauku-skirtas-arduino-mb-102) | Pasirinktinai, jei K1 plokštėje ankšta arba kontaktai kliba ir su gerais laidais. | 2,90 € |

Pirmos trys eilutės sudaro **33,00–34,40 €** be pristatymo. Kainos iš pasiekiamų prekių puslapių ir katalogo, kuriuose kai kurios kainos bei gavimo datos skiriasi. Galutinę kainą ir bendrą pristatymo terminą tikrink krepšelyje, ypač pridėjęs MOSFET arba zondą.

[Duino 40 × 20 cm](https://www.duino.lt/moduliu-jungimui/13544-arduino-mot-vyr-laidai-montavimui-40vnt-20cm.html) būtų tikslesnis pasirinkimas, jei reikia tik kištuko–lizdo laidų. justPi patogesnis dėl visų trijų tipų. Abiejų rinkinių kontaktų tvirtumą ir laidų lankstumą patvirtintų tik bandymas. Pradėčiau nuo kelių laidų: išjungus USB patikrink tęstinumą iš galo į galą ir stebėk, ar kontaktas nedingsta lengvai judinant laidą ties antgaliu. „Hobitronika“ katalogo šioje peržiūroje nepavyko atverti.

### Kas persikelia į akvariumo projektą

- **[T variantai](../../akvariumo-led-T-variantai.md).** IRLZ44N rinkinys tinka **T5** su turima Mega kaip keturių atskirų tranzistorių alternatyva moduliams, o vėliau ir **T6**, jei prireiktų mažesnės 5 V Nano plokštės. Šiam pasirinkimui svarbi maža įjungto tranzistoriaus varža prie Arduino valdymo įtampos. Anodas nurodo OEM, todėl galutinei apkrovai patikrink faktiškai gautos detalės gamintojo duomenis. Tiesioginiam valdymui iš ESP 3,3 V išvado rinkis MOSFET, kurio įjungto kanalo varža garantuojama prie 3,3 V ar mažesnės įtampos. [Infineon IRLZ44N duomenys](https://www.infineon.com/part/IRLZ44N)
- **[Keturi pasiūlymai](../../akvariumo-led-pasiulymai.md).** Tas pats tranzistorius tinka **L1** vieno analoginio kanalo maketui, jei juostą valdo P2 plokštės 5 V Mega, o ESP8266 perduoda komandas. **M2** stalo bandymui jau užtenka K1 LED ir rezistorių. **L2** atveju dabar galima pridėti [DS3231 laikrodžio modulį](https://www.anodas.lt/ds3231-at24c32-realaus-laiko-modulis), jei nori išbandyti tvarkaraštį be interneto. Prieš dedant bateriją patikrink, ar konkreti modulio plokštė turi įkrovimo grandinę ir kokiai baterijai ji skirta.
- Juostą, jos maitinimo bloką ir jungtis rinkčiausi per atskirą užsakymą, kai apsispręsi dėl analoginės ar adresuojamos RGBW juostos, ilgio ir srovės. Maketinę plokštę bei šiuos jungiamuosius laidus naudok signalams ir mažos srovės bandymams. Galutinės juostos maitinimo srovę vesk atskirais, apkrovai parinktais laidais.

### Papildoma pamoka. Surask blogą kontaktą ir išmatuok vieną LED kanalą

**Tikslas:** per maždaug 30 min. su UNO per USB išmokti atskirti laidų gedimą, neteisingą sujungimą ir valdymo signalo problemą. Užtenka K1 LED ir 330 Ω rezistoriaus, naujų laidų ir multimetro. Su IRLZ44N galima atlikti trečią žingsnį.

1. Atjungęs USB perjunk multimetrą į tęstinumo režimą. Rask, kurios maketinės plokštės skylės elektriškai sujungtos. Patikrink seną ir naują laidą, lengvai judindamas kiekvieną ties abiem galais.
2. Prijunk UNO D9 per 330 Ω rezistorių į LED anodą (ilgesnę kojelę), LED katodą į GND. Per USB paleisk D9 su PWM reikšmėmis 0, 128 ir 255. PWM greitai įjungia ir išjungia išvadą, o reikšmė nustato, kokią ciklo dalį jis įjungtas. Matuok D9 įtampą GND atžvilgiu. Laukiamos vertės yra arti 0 V, tarpinė (priklauso nuo matuoklio) ir arti 5 V.
3. Atjungęs USB perkelk LED apkrovą į MOSFET grandinę: UNO 5V → 330 Ω → LED anodas, LED katodas → MOSFET D (apkrovos srovės įėjimas), MOSFET S (srovės išėjimas) → UNO GND. D9 → 220 Ω → MOSFET G (valdymo kontaktas), o 10 kΩ tarp G ir GND išlaiko tranzistorių išjungtą, kai D9 dar nevaldomas. Kojelių išdėstymą tikrink konkrečios detalės duomenų lape. Paleisk tą patį bandymą. Dabar LED srovė teka per 5V kontaktą ir tranzistorių, o D9 valdo tranzistorių.

**Patikrinamas rezultatas:** gali parodyti, kur eina LED srovė, pamatuoti visas tris D9 būsenas ir užrašyti, ar kuriame nors laide judinant nutrūksta kontaktas. Tada vieno kanalo sklandų įsižiebimą iš [esamų pratybų](../lestplay.md) gali perkelti į tranzistoriumi valdomą grandinę. Tai siūlomas bandymas, fiziškai jo neatlikau.

[/Codex]

