# Pagalbinė atmintinė (Helper Wiki) – Arduino ir `K1` rinkinys

Sudaryta 2026-12-01. Trumpa praktinė atmintinė darbui su turimomis Arduino plokštėmis ([R1-turima-iranga.md](../R1-turima-iranga.md)): kur rasti `5V` ir `GND`, kaip atpažinti detalių kojeles, kaip veikia maketinė plokštė ir ko saugotis jungiant laidus.

Skirta naudoti šalia [lestplay.md](lestplay.md) ir [pratybos-judesys-garsas.md](pratybos-judesys-garsas.md).

---

## 1. Kur ant tavo Arduino plokštės yra `5V` ir `GND`

Padėk plokštę (UNO, mėlyną P1 Mega ar juodą P2 Mega) prieš save taip, kad **USB jungtis ir juodas apvalus maitinimo (DC) lizdas būtų KAIRĖJE**. Visų lizdų pavadinimai užrašyti baltomis raidėmis tiesiai šalia juodų skylučių:

```
       [AREF][GND][13][12][11][10][9][8]  [7][6][5][4][3][2][1][0]
  ┌────────────────────────────────────────────────────────────────┐
  │ [USB]                          DIGITAL (PWM~)                  │
  │                                                                │
  │ [DC lizdas]          POWER                   ANALOG IN         │
  └────────────────────────────────────────────────────────────────┘
           [IOREF][RST][3.3V][5V][GND][GND][VIN]  [A0][A1][A2][A3][A4][A5]
                              ▲    ▲    ▲
                         pliusas  minusai
```

**Ką reiškia pagrindinės sritys:**
- **`5V`** – maitinimo **pliusas (+)** tavo jutikliams, servo ar moduliams. UNO plokštėje jis yra tik **vienas**.
- **`GND`** – maitinimo **minusas (− / žemė)**. UNO turi **tris** `GND` lizdus (du apačioje šalia `5V` ir vieną viršuje šalia `13`). Visi `GND` tarpusavyje vienodi – gali naudoti bet kurį.
- **`3.3V` ir `VIN`** – pradiniuose pratimuose **nenaudojame** (`3.3V` per silpna 5 V moduliams, o `VIN` yra tiesioginė įvestis iš DC lizdo).
- **`0–13` (viršuje)** – skaitmeniniai išvadai. Instrukcijose dažnai rašoma **`D7`, `D8`, `D9`**, bet ant pačios plokštės raidės `D` nėra – ten tiesiog skaičiai **`7`, `8`, `9`** (`D` reiškia *Digital*, kad nesupainiotum su `A0–A5`). Prie `13` prijungta ir pati plokštės lemputė **`L`**. Išvadų `0` ir `1` (`RX`/`TX`) geriau nenaudoti, nes jais plokštė kalbasi su kompiuteriu per USB.
- **`A0–A5` (apačioje dešinėje)** – analoginiai įėjimai (potenciometrui, *joystick'ui*, fotorezistoriui).

---

## 2. Kaip atpažinti `5V` (`+`) ir `GND` (`−`) ant `K1` detalių

| Detalė | Kaip atpažinti `5V` (pliusą) | Kaip atpažinti `GND` (minusą) | Svarbi pastaba |
|---|---|---|---|
| **SG90 servo** (mėlynas varikliukas) | **Raudonas** laidas (visada vidurinis) | **Rudas** (arba juodas) kraštinis laidas | Užrašų nėra – atpažįstama tik pagal spalvas. Trečias (oranžinis/geltonas) yra signalas (`D9`). |
| **HC-SR04** (ultragarsinis „akytės“) | Užrašas **`VCC`** ant plokštelės | Užrašas **`GND`** ant plokštelės | Kiti du (`Trig`, `Echo`) – signalai į skaitmeninius išvadus. |
| ***Joystick'as*** | Užrašas **`+5V`** (arba `VCC`) | Užrašas **`GND`** | `VRx`, `VRy`, `SW` – signalai. |
| **Pasyvus zumeris** (juodas cilindriukas) | Jam **`5V` nereikia.** Ant viršaus pažymėtas **`+`** (ilgesnė kojelė) jungiasi į signalą (pvz., `D8`) | Trumpesnė kojelė (be `+`) jungiasi į **`GND`** | Pasyvaus apačioje matosi žalia plokštelė; aktyvaus – užlieta juodai. |
| **Paprastas LED** | **Ilgesnė kojelė** = `+` (**visada per 220 Ω arba 330 Ω rezistorių!**) | **Trumpesnė kojelė** (toje pusėje plastiko kraštelis šiek tiek plokščias) = `GND` | Sukeitus kojeles LED tiesiog nešvies, bet nesuges. Be rezistoriaus – gali perdegti. |
| **Mygtukas** | Neturi `+` ir `−` | Viena kojelė į `GND`, kita įstrižai esanti – į `D2` | Jungiama su `INPUT_PULLUP`. **Niekada nejungti mygtuko tiesiai tarp `5V` ir `GND`!** |
| **Relė** | Žr. perspėjimą žemiau! | Žr. perspėjimą žemiau! | Priklauso, ar dėžėje yra modulis ant plokštelės, ar grynas kubelis. |

### Svarbi pastaba apie relę tavo `K1` rinkinyje
Dėžės dangčio nuotraukoje ([20261129_144545.jpg](../starting_with/20261129_144545.jpg)) prie `Relay` nupieštas **grynas mėlynas relės kubelis (5 kojelės apačioje)**, o ne paruošta 3 kojelių relės plokštelė. Prieš jungiant pažiūrėk į dėžę:
- **Jei relė yra ant mažos plokštelės** su užrašais `VCC`, `GND`, `IN` (ir maža LED lempute) – galima jungti tiesiai į UNO (`5V`, `GND`, `D7`).
- **Jei tai tik grynas mėlynas kubelis be plokštelės** – jo **negalima jungti tiesiai į UNO išvadą (`D7`)**, nes relės ritė ima per didelę srovę (~70 mA) ir išjungiant sukuria įtampos šuolį, kuris be papildomo tranzistoriaus (`2N2222A`) ir diodo (`1N4007`) gali sugadinti plokštės išvadą.

---

## 3. Kaip veikia maketinė plokštė (breadboard)

Maketinėje plokštėje **jokios elektros nėra**, kol pats į ją neatvedi laidų iš UNO. Jos viduje paslėptos metalinės juostelės, jungiančios skylutes:

```
  Ilgos šoninės juostos (maitinimui): sujungtos VISOS išilgai
  (+)  ●──●──●──●──●──●──●──●──●──●──●──●──●   ← čia atvedi 5V
  (−)  ●──●──●──●──●──●──●──●──●──●──●──●──●   ← čia atvedi GND

  Vidurinė dalis: sujungta po 5 skylutes SKERSAI
       a  b  c  d  e     f  g  h  i  j
  1    ●──●──●──●──●  │  ●──●──●──●──●
  2    ●──●──●──●──●  │  ●──●──●──●──●
  3    ●──●──●──●──●  │  ●──●──●──●──●
                      ▲
             vidurinis griovelis
             (kairė ir dešinė NESUJUNGTOS)
```

- **Kaip padalinti vienintelį UNO `5V` dviem detalėms:** atvesk laidą iš `UNO 5V` į vieną tuščią 5 skylių eilutę (arba į raudoną `+` šoninę juostą) – dabar visos kitos tos pačios eilutės skylutės irgi turi `5V`.
- **Kaip įstatyti modulį (pvz., `HC-SR04`):** statyk taip, kad kiekviena jo kojelė patektų į **atskirą** 5 skylių eilutę (1, 2, 3, 4), o ne visos į tą pačią eilutę.

---

## 4. Kas yra trumpasis jungimas (`5V` tiesiai į `GND`) ir kaip jo išvengti

`5V` yra „pliusas“, o `GND` – „minusas“. Kai tarp jų stovi įrenginys (jutiklis, servo, LED su rezistoriumi), srovė būna maža ir saugi. Jei `5V` ir `GND` susiliečia **tiesiogiai be nieko tarp jų**, srovė šokteli maksimaliai kiek tik gali duoti maitinimas – tai ir yra **trumpasis jungimas**.

### 5 dažniausios netyčinės klaidos
1. **Ta pati maketinės plokštės eilutė:** `5V` ir `GND` laidai įkišti į tą pačią 5 skylių eilutę (viduje jos sujungtos metalu).
2. **Gretimi lizdai ant UNO:** `5V` ir `GND` yra iš karto šalia vienas kito – lengva pataikyti per vieną skylutę į šoną.
3. **Sukeisti `+` ir `−` ant modulio:** `5V` prijungtas prie `GND`, o `GND` prie `VCC` – modulis gali įkaisti ir sugesti.
4. **Palaidas metalinis laido galas:** laidas įkištas į `5V`, o kitas jo galas paliktas „ore“ ir netyčia paliečia metalinį UNO USB korpusą (kuris yra sujungtas su `GND`).
5. **Mygtukas tarp `5V` ir `GND`:** paspaudus mygtuką, pliusas ir minusas tiesiogiai susijungia.

### Kas nutinka, jei visgi taip atsitinka?
- **Per USB:** ir UNO, ir kompiuterio USB prievadas dažniausiai turi apsaugas – plokštė užgęsta, Windows gali trumpam atjungti USB prievadą. Greitai ištraukus USB ir pataisius laidą, dažniausiai viskas vėl veikia be žalos.
- **Pavojingiau** palikti ilgiau arba maitinti iš 9 V / 12 V bloko – tada gali perkaisti plokštės reguliatorius, apsvilti laidas arba sugesti modulis / USB prievadas.

---

## 5. Greitos praktinės pastabos prieš kiekvieną bandymą

1. **Laidus junginėti tik ištraukus USB.**
2. **5 sekundžių patikra prieš kišant USB:** akimis pažiūrėk tik į `5V` (raudoną) ir `GND` (juodą/rudą) laidus – ar jie niekur ne toje pačioje maketinės plokštės eilutėje ir nesukeisti vietomis ant modulio.
3. **230 V šiuose bandymuose nenaudojama visai.**
4. **Kiekvienas paprastas LED – tik su rezistoriumi** (220 Ω arba 330 Ω).
5. **Jei pritrūksta M–F laidų** (kai modulis turi kyšančias adatėles, o UNO – skylutes): įstatyk modulį į maketinę plokštę ir junk M–M laidais, arba sujunk `F–F` laidą su `M–M` laidu.
6. **Jei pajudėjus servo plokštė persikrauna:** pajunk rinkinio 9 V maitinimo bloką į juodą apvalų UNO DC lizdą (USB tuo metu galima palikti prijungtą).
