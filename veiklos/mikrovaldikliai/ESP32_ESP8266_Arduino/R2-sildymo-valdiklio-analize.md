# R2. Šildymo sistemos valdiklio projekto analizė

Analizuota 2026-11-29 pagal 4 portfolio puslapius aplanke [`starting_with/kateline/`](starting_with/kateline/) („Šildymo sistemos valdiklis V2“). Įrenginio nuotraukos darytos 2023-11-08, vartotojo vaizdo nuotrauka – 2023-11-12.

**Šaltinių ribos.** Turime aprašą, nuotraukas, sąsajos langų ekrano kopijas ir **vieną ESP8266 kodo fragmentą** (~45 eilutės iš `main.cpp`). Nėra viso šaltinio kodo, **nėra ATmega2560 valdymo kodo**, elektrinės schemos ir jutiklių specifikacijų. Todėl skyriuje „Kas matyti“ aprašyti tik nuotraukose ir tekste matomi faktai, o skyriuje „Išvados“ – pagrįstos, bet nepatikrintos prielaidos. Kiekviena prielaida pažymėta.

---

## 1. Bendras vaizdas

**Paskirtis:** valdyti **grindinio šildymo** temperatūrą namuose, kuriuos šildo **kieto kuro katilas**, ir atskirai ruošti **buitinį karštą vandenį**.

**Kaip tai daroma:** keturių eigų maišymo vožtuvas su elektrine pavara maišo karštą katilo vandenį su grįžtančiu iš grindų. Valdiklis suka vožtuvą pagal katilo, šildymo sistemos ir lauko temperatūras. Karštas vanduo ruošiamas pagal nustatytą temperatūrą ir histerezę.

**Sudėtis viena eilute:** 4 temperatūros jutikliai → **ATmega2560** (valdymo logika, relės) ⇄ UART ⇄ **ESP8266** (WiFi, web serveris) → naršyklė telefone ar kompiuteryje.

```
 Jutikliai (4)                      Relės (4) / 230 V
 ─ lauko t°                         ─ cirkuliacinis siurblys
 ─ katilo t°           ┌─────────┐  ─ karšto vandens šildymas (KVC)
 ─ šildymo sist. t° ──►│ATmega   │─►─ pavara: atidaryti (šildyti daugiau)
 ─ karšto vandens t°   │2560     │  ─ pavara: uždaryti (šildyti mažiau)
                       │valdymas │             │
                       └───┬─────┘             ▼
                    UART (tekstinės        MUT 230 V vožtuvo
                     komandos)             pavara → 4 eigų vožtuvas
                       ┌───┴─────┐
                       │ESP8266  │  LittleFS: HTML puslapiai
                       │web serv.│  ESPAsyncWebServer, JSON
                       └───┬─────┘
                           │ WiFi (AP sąrankai / kliento režimas su statiniu IP)
                     Naršyklė: /control1, /settings
```

---

## 2. Kas matyti (faktai)

### 2.1 Fizinė įranga katilinėje (1 psl.)

| Elementas | Kas matyti |
|---|---|
| **Projekto valdiklis** | Pilkas modulinis korpusas ant **DIN bėgio**. Viršuje žalios kištukinės varžtinės gnybtų eilės. Kairėje matyti ~4 relės, dešinėje 2–3 valdiklių / sąsajų moduliai, šviečia žalias LED. Laidai: 230 V tinklo laidai sujungti WAGO tipo jungtimis, jutiklių ar duomenų laidas yra daugiagyslis vytos poros (UTP tipo), ant vieno laido yra feritinis žiedas. |
| **Vožtuvo pavara** | Mėlyna rotacinė pavara su raudona rodykle. Etiketė iš dalies įskaitoma: **MUT Meccanica Tovo**, MOD. V70/…/230/…, 230 V, IP40, Made in Italy. 230 V pavara reiškia **trijų taškų** (atidaryti / stop / uždaryti) valdymą, kurį patvirtina ir dvi atskiros relės sąsajoje. |
| **Katilas ir jo valdiklis** | Šalia yra juodas **OPOP** valdiklis su mygtukais SET, ▲▼, ON/OFF / RESET ALARM. Tai atskiras gamyklinis katilo (degiklio) valdiklis, ne šio projekto dalis. Raudonas vamzdis su sraigtu ir nuotraukoje matomos granulės rodo, kad katilas **granulinis** – irgi kietas kuras. |
| **Hidraulika** | Izoliuoti vamzdžiai, rutuliniai ventiliai, manometras, maišymo mazgas su pavara. |

### 2.2 Programinė įranga (2 psl.)

Ekrano kopijoje matyti **VS Code + PlatformIO**. Projektas vadinasi `Heating-actuator-controller-HMI`, naudojama git (šaka `main`), OS – Linux.

Projekto struktūra: `.pio/`, `.vscode/`, `data/`, `include/`, `lib/`, `src/main.cpp`, `test/`, `.gitignore`, `platformio.ini`, `README.md`.

Matomos kodo eilutės (~337–379) rodo:

| Faktas | Ką reiškia |
|---|---|
| `AsyncWebServerRequest`, `server.on(...)` | Biblioteka **ESPAsyncWebServer** (asinchroninis web serveris) |
| `request->send(LittleFS, "/index.html", "text/html", false, processor)` | HTML failai laikomi ESP Flash atmintyje (**LittleFS**, aplankas `data/`). `processor` funkcija prieš išsiunčiant įrašo reikšmes į `%ŽYMES%` |
| `DynamicJsonDocument doc(1024); deserializeJson(...)` | **ArduinoJson** 6 versija |
| `WiFi.gatewayIP()`, `WiFi.localIP()`, `log(...)` | WiFi kliento režimas, savas žurnalo įrašymas |

**HTTP maršrutai (API):**

| Maršrutas | Metodas | Veiksmas |
|---|---|---|
| `/` | GET | `index.html` – tikėtina, tinklo sąranka (AP režimas) |
| `/settings` | GET | `settings.html` – IP keitimas, konfigūracijos trynimas |
| `/control1` | GET | `control1.html` – pagrindinis valdymo langas |
| `/control2` | GET | `control2.html` – antras valdymo langas; ekrano kopijų nėra |
| `/getAllData` | GET | grąžina visus duomenis JSON formatu (`responseAllDataJson()`) |
| `/loadDefParams` | GET | per UART į Mega siunčia `R,255,6` + `\r` (CR, 13) – numatytųjų parametrų įkėlimas |
| `/sendData` | POST (kūnas JSON) | priima JSON su lauku `checked`. `switch(doc["checked"][0])` skirsto komandas pagal kodą. Komentare išvardyti kodai `20,21,22,30,31,32,33,37` |
| `/getData` | – | užkomentuotas, sena versija |

**ESP ↔ Mega protokolas:** paprastas tekstinis, **kableliais atskirtos reikšmės, užbaigiamos CR**. Pvz., `R,255,6`. Raidė greičiausiai yra komandos tipas, skaičiai – parametro adresas ar ID ir reikšmė. Tikslios reikšmės be Mega kodo nežinomos.

### 2.3 Vartotojo sąsaja (2–4 psl.)

Puslapio pavadinimas „Superijus Smart“, poraštėje „ERA®“. Meniu: „Tinklo nustatymai“, „Šildymo sistemos katilo pavaros valdymas“.

**a) Tinklo sąranka (AP režimas).** Įrenginys sukuria savo WiFi prieigos tašką, o naršyklėje atidaromas puslapis su laukais: SSID, slaptažodis, IP adresas, numatytasis šliuzas, mygtukas „Submit“. Taip nustatomas **statinis IP** namų tinkle.

**b) Tinklo nustatymai (`/settings`).** Galima pakeisti IP („Change IP“ + „Save“) ir ištrinti konfigūraciją („Delete configuration“ – grąžina į AP sąranką).

**c) Pagrindinis langas (`/control1`)** – trys blokai:

*Temperatūros* (pavyzdinės reikšmės iš ekrano kopijos):

| Matavimas | Reikšmė |
|---|---|
| Lauko temperatūra | +3,20 |
| Buitinio karšto vandens temperatūra | 48,56 |
| Šildymo katilo temperatūra | 58,82 |
| Šildymo sistemos vandens temperatūra | 26,10 |

*Dabartinė relių būsena:* cirkuliacinis šildymo sistemos siurbliukas – ON; karšto vandens šildymas (KVC) – OFF; pavaros sukimas šildymui didinti – OFF; pavaros sukimas šildymui mažinti – OFF.

*Nustatymai – jungikliai (įj. / išj. ekrano kopijoje):*

| Jungiklis | Būsena | Paaiškinimas |
|---|---|---|
| Šildymo sistemos kontrolė įjungta | ON | pagrindinis įjungimas |
| Valdoma pagal lauko temperatūrą | ON | oro kompensacija |
| Ar ruošiamas karštas buitinis vanduo | ON | |
| Komforto režimas | ON | |
| Ekonominis režimas | OFF | temperatūra sumažinama |
| Rankinis (manual) režimas | OFF | relės ar pavara valdomos ranka |
| Katilo valdymas įjungtas | OFF | valdiklis gali įjungti ar išjungti katilą |
| KVC_valdo_KKK | OFF | karšto vandens poreikis gali paleisti kieto kuro katilą |

*Nustatymai – skaičiai:*

| Parametras | Reikšmė | Tikėtina prasmė (prielaida) |
|---|---|---|
| KVC_nustatyta_temp | 50 | karšto vandens tikslo temperatūra, °C |
| KVC_histereze | 10 | karštas vanduo vėl šildomas nukritus iki ~40 °C |
| GRN_nustatoma_temp | 26 | grindinio šildymo paduodamo vandens tikslas, °C |
| Minimali_GRN_temp | 20 | žemutinė grindinio šildymo riba |
| Temp_pazeminimas eko režimui | 2 | ekonominiu režimu tikslas mažinamas 2 °C |
| GRN_pavaros_sukimo_periodas | 120 | pavaros valdymo ciklas arba pilnas pasukimas, tikėtina sekundėmis |
| GRN_KVC_valdymo_start_temp | 50 | katilo temperatūra, nuo kurios leidžiama šildyti grindis ar karštą vandenį |
| GRN_KVC_valdymo_stop_temp | 35 | katilo temperatūra, žemiau kurios šildymas iš katilo stabdomas (kad nevėsintų katilo) |
| Lauko_temp_KKK_startui | 13 | lauko temperatūra, žemiau kurios reikia kūrenti katilą |
| KKK_valdymo_histereze | 3 | katilo valdymo histerezė |

Mygtukas „load Default parameters“ iškviečia `/loadDefParams`.

**d) Vartotojo vaizdas.** Tas pats `/control1` langas atidarytas nešiojamo kompiuterio naršyklėje vietiniame tinkle (IP 192.168.8.235).

---

## 3. Išvados (detaliai → bendrai)

### 3.1 Sutrumpinimai

**KVC** – karšto vandens (šildymo) ciklas / talpa. **GRN** – grindinis šildymas. **KKK** – kieto kuro katilas. **HMI** – žmogaus ir mašinos sąsaja (čia web puslapiai).

### 3.2 Darbų pasidalijimas tarp lustų (prielaida, gerai pagrįsta)

- **ATmega2560** – „realaus laiko“ dalis: matuoja temperatūras, vykdo valdymo logiką, valdo relės, saugo parametrus (tikėtina EEPROM). Jis turi veikti ir tada, kai WiFi nėra.
- **ESP8266** – tik sąsaja: WiFi, web puslapiai, JSON API ir komandų vertimas į UART žinutes Mega valdikliui. Portfolio taip ir aprašo darbo apimtį: ESP8266 programavimas (front end ir back end) bei komunikacija su ATmega2560.

Tai sutampa su turimos [P2 plokštės](R1-turima-iranga.md#p2--mega-2560-r3--esp8266-wifi-juoda) architektūra. Galima pakartoti tą pačią schemą.

### 3.3 Tikėtina valdymo logika (prielaida, Mega kodo nėra)

1. **Oro kompensacija:** iš lauko temperatūros apskaičiuojamas grindinio šildymo tikslas, ribojamas `Minimali_GRN_temp`. Komforto režimu naudojamas `GRN_nustatoma_temp`, ekonominiu – sumažintas per `Temp_pazeminimas`.
2. **Pavaros valdymas (3 taškų):** kas `GRN_pavaros_sukimo_periodas` lyginama šildymo sistemos temperatūra su tikslu. Jei per šalta, trumpam įjungiama relė „didinti“, jei per karšta – „mažinti“. Tai paprastas impulsinis (P ar PI tipo) reguliavimas be padėties grįžtamojo ryšio.
3. **Katilo apsauga:** jei katilas šaltesnis nei `stop` (35 °C), šildymas iš jo stabdomas, nes kitaip vėsinamas katilas ir kaupiasi kondensatas. Šildymas vėl leidžiamas, kai katilas viršija `start` (50 °C).
4. **Karštas vanduo:** įjungiamas, kai t° < 50 − 10, išjungiamas pasiekus 50.
5. **Siurblys:** įjungtas, kai šildymo kontrolė aktyvi ir katilas pakankamai šiltas.

### 3.4 Pastebėjimai apie jutiklius

Temperatūros rodomos dviejų skaitmenų po kablelio tikslumu (pvz., 26,10; 58,82). DS18B20 12 bitų režimu duoda 0,0625 °C žingsnius, todėl 26,10 ir 58,82 tokiu žingsniu negaunamos. Tai **silpnas ženklas**, kad naudojami analoginiai jutikliai (NTC, PT1000) arba vidurkinimas. Jutiklių tipas nežinomas.

### 3.5 Stiprybės

- Aiškus atsakomybių atskyrimas: valdymas ant AVR, sąsaja ant ESP.
- Tvarkinga aplinka: PlatformIO, git, `data/` web failams, `test/` aplankas.
- Sąranka be programavimo: AP režimas, statinis IP, konfigūracijos trynimas.
- Parametrus galima keisti per naršyklę, yra „gamyklinių“ parametrų atkūrimas.
- Profesionalesnis montavimas: DIN bėgis, kištukiniai gnybtai, WAGO jungtys.

### 3.6 Rizikos ir trūkumai

| Rizika | Kodėl svarbu |
|---|---|
| **Kieto kuro katilo saugumas** | Jei valdiklis užstrigtų ir išjungtų siurblį ar uždarytų vožtuvą, katilas gali perkaisti. Būtina **nepriklausoma techninė apsauga**: avarinis termostatas, kuris tiesiogiai įjungia siurblį, terminis vožtuvas, apsauginis vožtuvas. Iš medžiagos nematyti, ar ji yra. |
| Web sąsaja be autentifikacijos | Iš nuotraukų nematyti prisijungimo. Bet kas namų tinkle gali keisti parametrus. HTTP nešifruotas. |
| Pavaros padėtis nežinoma | 3 taškų pavara be grįžtamojo ryšio: po maitinimo dingimo tikra vožtuvo padėtis nežinoma, kol nepasukama iki galo. |
| Klaidos be pranešimų | Nematyti jutiklio gedimo, ryšio su Mega praradimo ar aliarmų rodymo. |
| 230 V ir silpnos srovės laidai šalia | Matyti atviri WAGO sujungimai. Būtina tinkama izoliacija, korpusas ir saugikliai. |
| Dokumentacija | Be schemos ir viso kodo projektą sunku prižiūrėti ar pakartoti. |

### 3.7 Bendra išvada

Tai **veikiantis, realioje katilinėje išbandytas** šildymo maišymo mazgo valdiklis: Arduino Mega valdymo logika + ESP8266 web sąsaja, prieinama per naršyklę vietiniame tinkle. Sumanymas ir architektūra tinka mokytis ir plėtoti toliau (pvz., ESP32, MQTT ar Home Assistant integracija, istorijos grafikai, aliarmai). Tačiau kaip šaltinis ši medžiaga yra **tik portfolio**: norint projektą pakartoti ar perimti, reikia viso abiejų lustų kodo ir sujungimų schemos.

## Ko reikėtų tęsiant

1. Gauti visą repozitoriją `Heating-actuator-controller-HMI` (ESP8266 dalis) ir **ATmega2560 programos kodą**, jei galima.
2. Gauti sujungimų schemą: kurie Mega išvadai jungia jutiklius ir relės, kokie jutikliai, maitinimas.
3. Išsiaiškinti UART komandų sąrašą (`R,255,6`, kodai 20–37).
4. Patikrinti, kokia nepriklausoma katilo perkaitimo apsauga įrengta.
5. Jei projektą kartojame savo įranga: maketą galima surinkti su P2 plokšte ir K1 rinkinio dalimis (žr. [R1](R1-turima-iranga.md)), pavarą imituojant žingsniniu varikliu.
