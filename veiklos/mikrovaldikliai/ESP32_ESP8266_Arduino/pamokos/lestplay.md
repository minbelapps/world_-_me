# Pratybos be WiFi – kol atkeliauja LED juostos

Sudaryta 2026-12-01. Tikslas – su jau turima įranga kažką užprogramuoti ir **pamatyti arba išgirsti**, kad tai veikia. Pratybos išdėstytos taip, kad paskutinis pratimas būtų mažas akvariumo šviesos modelis ant stalo. Jame naudojami tie patys išvadai ir ta pati logika kaip [T4/T6 variantuose](../akvariumo-led-T-variantai.md). Kai atkeliaus juostos, reikės pakeisti tik išėjimo dalį: vietoj mažų LED prijungti tranzistorius ir juostą.

> Kodas parašytas šioms pratyboms ir **dar neišbandytas su jūsų plokštėmis**. Jei kas nors neveikia, žr. skyrių „Kai neveikia“.

## Kuo treniruojamės

| Plokštė | Ar tinka | Pastaba |
|---|---|---|
| **UNO iš rinkinio (K1)** | ✅ pagrindinė | Visi pratimai parašyti jai |
| **P1 – mėlyna Mega** | ✅ | Pirmiausia patikrinti, ar veikia aprūdijęs USB lizdas. 7 ir 10 pratimuose naudojami kiti išvadai (nurodyti prie pratimo) |
| **P2 – juoda Mega + ESP8266** | ✅ kaip paprasta Mega | DIP jungikliai **3 ir 4 ON**, kiti OFF. Tada USB kalbasi tik su Mega, o ESP8266 ilsisi. Reikia CH340 tvarkyklės |

**Apie „n plokščių“ rinkinyje.** Pagal dėžės lentelę (R1, K1) mikrovaldiklis rinkinyje yra **vienas – UNO**. Kitos plokštelės yra moduliai, kurie patys programos nevykdo: LCD ekranas, relės modulis, žingsninio variklio valdiklis, maketinės plokštės, Proto Shield. Jie prijungiami prie UNO arba Mega. Programuojamos plokštės iš viso yra trys: UNO, P1 ir P2.

## Saugumo taisyklės (visiems pratimams)

1. **Laidus perjunginėti tik ištraukus USB.**
2. **Kiekvienas LED – tik su rezistoriumi** (220 Ω arba 330 Ω). Be jo sugadinsite LED arba plokštės išvadą.
3. Vienas išvadas – **iki 20 mA**, t. y. vienas ar du LED. Daugiau – tik per tranzistorių (8 pratimas).
4. Niekada nejungti 5 V tiesiai į GND (trumpasis jungimas).
5. 230 V šiose pratybose nenaudojama visai. Relės modulį jungti tik su žemos įtampos apkrova.

## Kaip paduoti elektrą plokštėms

### Trumpai

**Pratyboms užtenka to paties USB laido, per kurį įkeliama programa.** Kompiuterio USB prievadas duoda 5 V ir iki 500 mA. Visi šio failo pratimai kartu naudoja iki ~100 mA. Atskiro maitinimo bloko nereikia.

### Visi būdai

| Būdas | Įtampa | Kur jungti | Kada naudoti |
|---|---|---|---|
| **1. USB iš kompiuterio** | 5 V | UNO, P1: USB-B lizdas; P2: micro-USB | ✅ Pratyboms: maitina ir kartu leidžia įkelti programą bei matyti Serial Monitor |
| **2. Telefono USB įkroviklis** | 5 V | Tas pats USB lizdas ir laidas | ✅ Kai programa jau įkelta ir plokštė turi veikti be kompiuterio, pvz., stovėti prie akvariumo |
| **3. Išorinė baterija (power bank)** | 5 V | Tas pats USB lizdas | ⚠️ Veikia, bet dalis baterijų išsijungia, kai srovė labai maža (~50 mA) |
| **4. Maitinimo blokas į apvalų DC lizdą** | UNO, P1: **7–12 V**; P2: **7–16 V** | Juodas apvalus lizdas, 5,5/2,1 mm, **pliusas centre** | ✅ Nuolatiniam įrengimui, ypač kai jau bus 12 V juostos maitinimas |
| **5. Rinkinio 9 V maitinimo blokas** | 9 V | DC lizdas | ✅ Tinka, jei turite tą bloką. Patikrinkite užrašą, ar pliusas centre (⊖–◯–⊕ ženklas) |
| **6. 9 V baterija per rinkinio jungtį** | 9 V | DC lizdas | ⚠️ Tik trumpam išbandymui: 9 V baterija išsikrauna per kelias valandas |
| 7. VIN išvadas | 7–12 V | VIN ir GND kontaktai | Tas pats kaip DC lizdas, tik per laidus. Pradžiai nereikia |
| 8. 5V išvadas | **tiksliai 5 V** | 5V ir GND kontaktai | ❌ Pradedantiesiems nerekomenduojama: plokštės apsauga ir reguliatorius apeinami, viršijus įtampą lustas sugenda |

**Galima jungti USB ir DC lizdą vienu metu.** UNO ir Mega pačios pasirenka DC lizdą, jei jame yra daugiau nei ~6,6 V. Todėl programą galima įkelti ir tada, kai plokštė maitinama iš bloko.

### Ko nedaryti

- **12 V niekada nejungti į 5V ar 3.3V išvadą.** Plokštė sugenda akimirksniu.
- Netiekti daugiau nei 12 V į UNO arba P1 DC lizdą. Plokštės reguliatorius iš perteklinės įtampos gamina šilumą ir perkaista.
- **Juostos srovė niekada neina per plokštę.** Juosta maitinama tiesiai iš 12 V bloko, o plokštė tik valdo tranzistorių (8 pratimas).
- Nekeisti laidų, kai plokštė maitinama.

### Kaip bus akvariume (kai atkeliaus juostos)

```
230 V lizdas ── 12 V blokas ─┬─ (+) ──────────────── juosta (+)
                              │                        juosta (−) ── tranzistorius ── GND
                              ├─ DC lizdas ── UNO/Nano   (valdo tranzistorių per D9/D10)
                              └─ (−) ── GND ─────────── bendras GND
```

- Vienas 12 V blokas maitina ir juostą, ir plokštę per DC lizdą. Plokštė naudoja tik ~50 mA, todėl 12 V jai tinka.
- **Visų dalių GND turi būti sujungti.** Be bendro GND tranzistorius signalo „nesupranta“.
- Kitas būdas: plokštė maitinama iš atskiro telefono įkroviklio per USB, o juosta – iš 12 V bloko. GND vis tiek sujungti.

### P2 (Mega + ESP8266) ypatumai

- Maitinama per micro-USB arba DC lizdą (7–16 V). Plokštėje yra galingesni reguliatoriai: 5 V iki 1,6 A ir 3,3 V iki 1 A.
- Kai ESP8266 naudoja WiFi, srovė trumpam šokteli iki ~300–400 mA. Kompiuterio USB to paprastai užtenka. Jei plokštė pati persikrauna, maitinkite ją per DC lizdą.
- ESP8266 dirba su **3,3 V**. Prie jo išvadų (galinėje plokštės pusėje) nejungti 5 V signalų.

## 0. Pasiruošimas (vieną kartą)

1. Įdiegti **Arduino IDE 2** iš [arduino.cc/en/software](https://www.arduino.cc/en/software).
2. P2 plokštei įdiegti **CH340 tvarkyklę** ([WCH](https://www.wch-ic.com/downloads/CH341SER_EXE.html)). UNO ir P1 tvarkyklės greičiausiai nereikės.
3. Prijungti plokštę USB laidu. **Tools → Board**: „Arduino Uno“ arba „Arduino Mega or Mega 2560“. **Tools → Port**: atsiradęs COM prievadas.
4. Jei prievadas neatsiranda, išbandyti kitą laidą: dalis USB laidų tik krauna ir duomenų neperduoda.

## Pratimų žemėlapis

| Nr. | Pratimas | Ką pamatysite / išgirsite | Naujos dalys | Laikas |
|---|---|---|---|---|
| 1 | Plokštės „Labas“ | Mirksi plokštės LED, kompiuteryje rašomas tekstas | – | 15 min |
| 2 | Išorinis LED | Mirksi jūsų įstatytas LED, SOS signalas | LED, 220 Ω, maketinė plokštė | 20 min |
| 3 | Mygtukas | Paspaudus LED įsijungia ir išsijungia, skaičiuojami paspaudimai | mygtukas | 20 min |
| 4 | Garsas | Melodija paleidžiant, pypsėjimas spaudžiant | pasyvus zumeris | 15 min |
| 5 | **Sklandus įsižiebimas** | LED pamažu įsižiebia ir užgęsta; matosi „gamma“ skirtumas | – | 30 min |
| 6 | Potenciometras | Sukant rankenėlę keičiasi ryškumas, kompiuteryje – grafikas | 10 kΩ potenciometras | 20 min |
| 7 | **Spalvų maišymas** | RGB LED rodo raudoną, mėlyną, „mėnulį“ ir kitas scenas | RGB LED | 30 min |
| 8 | Tranzistorius | Vienas išvadas valdo 3 LED – kaip ateityje juostą | 2N2222A, 1 kΩ | 30 min |
| 9 | IR pultelis | Pultelio mygtukai įjungia ir išjungia LED | IR imtuvas, pultelis | 40 min |
| 10 | **Mini akvariumas** | Balta, mėlyna ir raudona šviesa per 10 s įsižiebia ir užgęsta, pyptelėjimas pabaigoje, valdymas mygtuku ir iš kompiuterio | viskas kartu | 1 val. |

Pratimus 5, 7, 8 ir 10 verta atlikti būtinai, nes jie tiesiogiai ruošia akvariumo projektui. Kitus galima praleisti.

---

## 1. Plokštės „Labas“

**Jungti nieko nereikia.** Plokštėje yra LED, pažymėtas „L“, sujungtas su išvadu 13.

```cpp
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
  Serial.begin(9600);
  Serial.println("Labas! Plokste veikia.");
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  Serial.println("ON");
  delay(500);
  digitalWrite(LED_BUILTIN, LOW);
  Serial.println("OFF");
  delay(500);
}
```

**Ką daryti:** spausti **Upload** (rodyklė →), tada **Tools → Serial Monitor**, greitis 9600.
**Ką pamatysite:** „L“ mirksi kas pusę sekundės, Serial Monitor lange keičiasi ON ir OFF.
**Užduotis sau:** pakeisti `500` į `100`, įkelti iš naujo ir pastebėti, kad mirksi greičiau. Tai ir yra programavimo ciklas: pakeisti, įkelti, stebėti.

## 2. Išorinis LED

**Jungimas:**

```
D9 ──[220 Ω]──►|── GND
              ilga  trumpa
              kojelė kojelė
```

Ilgoji LED kojelė (+, anodas) jungiama per rezistorių prie D9, trumpoji (−, katodas) – prie GND.

Kodas toks pat kaip 1 pratime, tik `LED_BUILTIN` pakeisti į `9`.

**Užduotis sau:** užprogramuoti SOS signalą (3 trumpi, 3 ilgi, 3 trumpi mirksniai). Patarimas: parašykite funkciją `void flash(int ms)`, kuri įjungia LED, palaukia `ms`, išjungia ir palaukia 200 ms.

## 3. Mygtukas

**Jungimas:** LED lieka ant D9. Mygtukas įstatomas per maketinės plokštės vidurio griovelį. **Įstrižai** esančias kojeles sujungti su D2 ir GND – įstrižai jungiant visada pataikoma į skirtingas puses.

Rezistoriaus mygtukui nereikia: `INPUT_PULLUP` įjungia plokštės vidinį rezistorių. Todėl nespaustas mygtukas rodo `HIGH`, o paspaustas – `LOW`.

```cpp
const uint8_t LED = 9, BTN = 2;
bool ledOn = false;
bool lastReading = HIGH, stable = HIGH;
unsigned long lastChange = 0;
unsigned int presses = 0;

void setup() {
  pinMode(LED, OUTPUT);
  pinMode(BTN, INPUT_PULLUP);
  Serial.begin(9600);
}

void loop() {
  bool reading = digitalRead(BTN);
  if (reading != lastReading) {          // signalas pasikeitė – pradedam laukti
    lastChange = millis();
    lastReading = reading;
  }
  if (millis() - lastChange > 50 && reading != stable) {   // 50 ms stabilu – tikras paspaudimas
    stable = reading;
    if (stable == LOW) {
      ledOn = !ledOn;
      digitalWrite(LED, ledOn);
      presses++;
      Serial.print("Paspaudimas Nr. ");
      Serial.print(presses);
      Serial.println(ledOn ? " -> LED ON" : " -> LED OFF");
    }
  }
}
```

**Ką pamatysite:** kiekvienas paspaudimas perjungia LED, o Serial Monitor lange auga paspaudimų skaičius.
**Ką išmoksite:** mechaninis mygtukas spaudžiant „virpa“ ir per kelias milisekundes susijungia ir atsijungia kelis kartus. Pabandykite pakeisti `50` į `0`: kartais vienas paspaudimas bus užskaitytas kaip du.

## 4. Garsas

**Jungimas:** pasyvaus zumerio + kojelę prijungti prie D8, − kojelę – prie GND. Mygtukas lieka ant D2. Pasyvų zumerį nuo aktyvaus atskirsite iš apačios: pasyvaus matosi žalia plokštelė, aktyvusis apačioje užlietas juodai.

```cpp
const uint8_t BUZ = 8, BTN = 2;

void setup() {
  pinMode(BTN, INPUT_PULLUP);
  int notes[] = {262, 330, 392, 523};      // do, mi, sol, aukštasis do
  for (int f : notes) {
    tone(BUZ, f, 150);
    delay(200);
  }
}

void loop() {
  if (digitalRead(BTN) == LOW) tone(BUZ, 880);   // kol laikote – pypsi
  else                         noTone(BUZ);
}
```

**Ką išgirsite:** įkėlus programą – keturių natų melodiją, laikant mygtuką – pypsėjimą.
**Svarbu vėlesniems pratimams:** UNO plokštėje `tone()` naudoja tą patį vidinį laikmatį kaip PWM išvadai **D3 ir D11**, o Mega plokštėje – kaip **D9 ir D10**. Kol skamba garsas, tuose išvaduose ryškumo reguliuoti negalima. Todėl 10 pratime išvadai parinkti taip, kad nesikirstų.

## 5. Sklandus įsižiebimas – akvariumo projekto širdis

**Jungimas:** LED ant D9 (kaip 2 pratime).

`analogWrite(9, x)` labai greitai įjunginėja ir išjunginėja išvadą. Kuo didesnė `x` reikšmė (0–255), tuo ilgiau išvadas būna įjungtas ir tuo ryškiau atrodo LED. Tai vadinama **PWM**.

Programa pakaitomis rodo du įsižiebimo būdus:
- **tiesinis** – PWM reikšmė auga tolygiai;
- **gamma 2.2** – PWM reikšmė iš pradžių auga lėtai, vėliau greičiau.

```cpp
const uint8_t LED = 9;
const unsigned long FADE_MS = 5000;   // vienos krypties trukmė
const int STEPS = 500;
bool useGamma = false;

void setLevel(float x) {               // x: 0.0 ... 1.0
  float y = useGamma ? pow(x, 2.2) : x;
  analogWrite(LED, (int)(y * 255 + 0.5));
}

void fade(bool up) {
  for (int i = 0; i <= STEPS; i++) {
    float x = (float)i / STEPS;
    setLevel(up ? x : 1.0 - x);
    delay(FADE_MS / STEPS);
  }
}

void setup() {
  Serial.begin(9600);
}

void loop() {
  Serial.println(useGamma ? "Rezimas: GAMMA 2.2" : "Rezimas: TIESINIS");
  fade(true);
  delay(1000);
  fade(false);
  delay(1500);
  useGamma = !useGamma;
}
```

**Ką pamatysite:**
- **Tiesinis būdas:** LED labai greitai tampa beveik ryškus, o likusį laiką atrodo, kad niekas nesikeičia. Žuvims tai vis tiek būtų gana staigu.
- **Gamma būdas:** akiai ryškumas didėja tolygiai per visas 5 sekundes. Būtent šis būdas bus naudojamas akvariume.
- **Tamsiausioje dalyje** su gamma galima pastebėti mažus šuoliukus. Taip yra todėl, kad 255 žingsnių akiai neužtenka. Todėl T4 variante balta ir mėlyna valdomos 4096 žingsniais.

**Užduotis sau:** pakeisti `FADE_MS` į `20000` – tai jau tikra akvariumo trukmė.

## 6. Potenciometras ir grafikas

**Jungimas:** potenciometro kraštinės kojelės – prie 5V ir GND, vidurinė – prie A0. LED lieka ant D9.

```cpp
const uint8_t LED = 9;

void setup() {
  Serial.begin(9600);
}

void loop() {
  int raw = analogRead(A0);              // 0 ... 1023
  float x = raw / 1023.0;
  analogWrite(LED, (int)(pow(x, 2.2) * 255 + 0.5));
  Serial.println(raw);
  delay(20);
}
```

**Ką pamatysite:** sukant rankenėlę keičiasi ryškumas. Atidarius **Tools → Serial Plotter** (Serial Monitor prieš tai uždaryti) matosi kylanti ir krintanti linija.
**Papildomai:** vietoj potenciometro galima prijungti fotorezistorių (žr. 7 pratimo pabaigą). Tada LED reaguos į kambario šviesą.

## 7. Spalvų maišymas su RGB LED

**Pirmiausia nustatykite, kokio tipo yra RGB LED.** Ilgiausia kojelė yra bendra visoms spalvoms. Ją prijunkite prie GND, o vieną iš kitų kojelių per 220 Ω – prie 5V.
- Jei LED užsidega, tai **bendras katodas**: `COMMON_ANODE = false`, bendra kojelė lieka ant GND.
- Jei neužsidega, tai **bendras anodas**: `COMMON_ANODE = true`, bendrą kojelę jungti prie 5V.

**Jungimas:** kiekviena spalvos kojelė per atskirą 220 Ω rezistorių: R → D5, G → D6, B → D9. Tie patys išvadai tinka ir Mega plokštei.

```cpp
const uint8_t PIN_R = 5, PIN_G = 6, PIN_B = 9;
const bool COMMON_ANODE = false;       // true, jei bendra kojelė jungiama prie 5V

struct Color { uint8_t r, g, b; const char* name; };
const Color SCENES[] = {
  {255,   0,   0, "raudona"},
  {  0, 255,   0, "zalia"},
  {  0,   0, 255, "melyna"},
  {255, 255, 255, "visos kartu (baltoka)"},
  { 40,  60, 255, "akvariumo vakaras (melsva)"},
  {255,  80,  20, "saulelydis"},
  {  0,   0,  10, "menulis"},
};

void writeRGB(uint8_t r, uint8_t g, uint8_t b) {
  if (COMMON_ANODE) { r = 255 - r; g = 255 - g; b = 255 - b; }
  analogWrite(PIN_R, r);
  analogWrite(PIN_G, g);
  analogWrite(PIN_B, b);
}

void setup() {
  pinMode(PIN_R, OUTPUT);
  pinMode(PIN_G, OUTPUT);
  pinMode(PIN_B, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  for (const Color& c : SCENES) {
    Serial.println(c.name);
    writeRGB(c.r, c.g, c.b);
    delay(2000);
  }
}
```

**Ką pamatysite:** kas 2 sekundes keičiasi spalva, o Serial Monitor lange rodomas jos pavadinimas.
**Ką išmoksite:** sumaišius raudoną, žalią ir mėlyną gaunama tik **baltoka** šviesa, dažnai su atspalviu. Todėl akvariumui siūlomos juostos su **atskiru baltu kanalu** (RGBW arba RGB + balta, žr. T failo Š1–Š3).

**Fotorezistoriaus priedas:** fotorezistorius ir 10 kΩ rezistorius jungiami nuosekliai tarp 5V ir GND, o jų sujungimo taškas – prie A1. `analogRead(A1)` rodys, kiek šviesos yra kambaryje.

## 8. Tranzistorius – vienas išvadas, daug LED

Būsima juosta naudos daug daugiau srovės, nei gali duoti plokštės išvadas (~20 mA). Tranzistorius veikia kaip **čiaupas**: mažas išvado signalas valdo didelę srovę. Šiame pratime tas pats principas išbandomas su trimis LED.

**Pirmiausia patikrinkite kojelių tvarką.** Plokščią tranzistoriaus pusę atsukite į save ir perskaitykite užrašą:
- **P2N2222A**: kojelės iš kairės į dešinę – C (kolektorius), B (bazė), E (emiteris);
- **PN2222A** arba **2N2222A**: dažniausiai E, B, C.

Jei užrašas neįskaitomas, prijunkite kuria nors tvarka. Esant 5 V ir naudojant rezistorius, apversti C ir E tranzistoriaus nesugadins. Jei LED nedega, apverskite kraštines kojeles.

**Jungimas:**

```
5V ──[220 Ω]──►|──┐
5V ──[220 Ω]──►|──┤
5V ──[220 Ω]──►|──┴── C (kolektorius)
                       2N2222A
D9 ──[1 kΩ]────────── B (bazė)
GND ───────────────── E (emiteris)
```

Kiekvienas LED turi turėti **savo** rezistorių.

Kodas – tas pats kaip **5 pratime** (`useGamma` galima nustatyti į `true`).

**Ką pamatysite:** trys LED sklandžiai įsižiebia ir užgęsta kartu, nors jie maitinami iš 5V, o ne iš D9. Tai tiksliai T4 variantas, tik vietoj 12 V juostos naudojami trys LED.

## 9. IR pultelis – nuotolinis valdymas be WiFi

**Biblioteka:** **Tools → Manage Libraries**, surasti „IRremote“ (autorius Armin Joachimsmeyer) ir įdiegti.

**Jungimas:** IR imtuvas su moduliu turi užrašus S (arba OUT), −, +: S → D12, − → GND, + → 5V. Jei imtuvas be modulio (VS1838B), kojelės nuo kupolo pusės yra OUT, GND, VCC. LED lieka ant D9 (Mega plokštėje – perkelti į D6).

**9a žingsnis – sužinoti mygtukų kodus:**

```cpp
#include <IRremote.hpp>
const uint8_t PIN_IR = 12;

void setup() {
  Serial.begin(9600);
  IrReceiver.begin(PIN_IR, ENABLE_LED_FEEDBACK);   // plokštės „L“ mirksi gavus signalą
  Serial.println("Spaudykite pultelio mygtukus");
}

void loop() {
  if (IrReceiver.decode()) {
    if (IrReceiver.decodedIRData.protocol != UNKNOWN) {
      Serial.print("Kodas: 0x");
      Serial.println(IrReceiver.decodedIRData.command, HEX);
    }
    IrReceiver.resume();
  }
}
```

Užsirašykite mygtukų kodus, pvz., „1“ → 0x0C, „2“ → 0x18. Jūsų pultelio kodai gali būti kitokie.

**9b žingsnis – valdyti LED:**

```cpp
#include <IRremote.hpp>
const uint8_t PIN_IR = 12, LED = 9;
const uint8_t KODAS_ON = 0x0C, KODAS_OFF = 0x18;   // ← įrašykite savo kodus iš 9a

void setup() {
  IrReceiver.begin(PIN_IR, ENABLE_LED_FEEDBACK);
  pinMode(LED, OUTPUT);
}

void loop() {
  if (IrReceiver.decode()) {
    uint8_t cmd = IrReceiver.decodedIRData.command;
    if (cmd == KODAS_ON)  analogWrite(LED, 255);
    if (cmd == KODAS_OFF) analogWrite(LED, 0);
    IrReceiver.resume();
  }
}
```

**Ką pamatysite:** pultelio mygtukas „1“ įjungia LED, mygtukas „2“ – išjungia.
**Užduotis sau:** sujungti su 5 pratimu, kad pultelis paleistų sklandų įsižiebimą. Pastaba: IRremote naudoja tą patį laikmatį kaip `tone()`, todėl šioje programoje garso nenaudoti.

## 10. Mini akvariumas ant stalo

Tai mažas būsimo akvariumo valdiklio modelis.

**Jungimas (UNO):**

| Kas | Išvadas | Pastaba |
|---|---|---|
| Baltas LED + 220 Ω | **D9** | Tas pats išvadas kaip T4 balto kanalo |
| Mėlynas LED + 220 Ω | **D10** | Tas pats kaip T4 mėlyno kanalo |
| Raudonas LED + 220 Ω | **D5** | |
| Mygtukas | D2 ir GND | Įjungti ir išjungti |
| Pasyvus zumeris | D8 | Pyptelėjimas, kai baigiasi įsižiebimas arba užgesimas |

**Mega plokštei** išvadus pakeisti į W = 6, B = 7, R = 5, nes Mega plokštėje `tone()` užima D9 ir D10 laikmatį.

Vietoj atskirų LED galima naudoti RGB LED iš 7 pratimo. Taip pat galima balto LED vietoje palikti 8 pratimo tranzistorių su trimis LED.

```cpp
// Mini akvariumo modelis. UNO: W=9, B=10, R=5. Mega: W=6, B=7, R=5.
const uint8_t PIN_W = 9, PIN_B = 10, PIN_R = 5;
const uint8_t PIN_BTN = 2, PIN_BUZ = 8;
unsigned long fadeMs = 10000;          // pratyboms 10 s; akvariumui 20000–30000

struct Scene { float w, b, r; const char* name; };
const Scene SCENES[] = {
  {1.0, 0.3, 0.0, "diena"},
  {0.0, 1.0, 0.0, "tik melyna"},
  {0.7, 0.6, 0.4, "misri"},
  {0.0, 0.1, 0.0, "menulis"},
};
const uint8_t N_SCENES = sizeof(SCENES) / sizeof(SCENES[0]);

uint8_t scene = 0;
float level = 0.0;                     // dabartinis ryškumas 0..1
float target = 0.0;                    // kur einame: 0 arba 1
unsigned long lastStep = 0;
bool lastBtn = HIGH, stableBtn = HIGH;
unsigned long btnChange = 0;

uint8_t gam(float x) { return (uint8_t)(pow(x, 2.2) * 255 + 0.5); }

void apply() {
  const Scene& s = SCENES[scene];
  analogWrite(PIN_W, gam(level * s.w));
  analogWrite(PIN_B, gam(level * s.b));
  analogWrite(PIN_R, gam(level * s.r));
}

void printStatus() {
  Serial.print("Scena: ");       Serial.print(SCENES[scene].name);
  Serial.print(", ryskumas: ");  Serial.print((int)(level * 100));
  Serial.print("%, fade: ");     Serial.print(fadeMs / 1000);
  Serial.println(" s");
}

void setTarget(float t) {
  target = t;
  if (t > 0.5) Serial.println("Isijungia...");
  else         Serial.println("Issijungia...");
}

void handleButton() {
  bool r = digitalRead(PIN_BTN);
  if (r != lastBtn) { btnChange = millis(); lastBtn = r; }
  if (millis() - btnChange > 50 && r != stableBtn) {
    stableBtn = r;
    if (stableBtn == LOW) setTarget(target > 0.5 ? 0.0 : 1.0);
  }
}

void handleSerial() {                  // „nuotolinis“ valdymas iš kompiuterio
  if (!Serial.available()) return;
  char c = Serial.read();
  switch (c) {
    case '1': setTarget(1.0); break;
    case '0': setTarget(0.0); break;
    case 's': scene = (scene + 1) % N_SCENES; printStatus(); break;
    case '+': fadeMs += 5000; printStatus(); break;
    case '-': if (fadeMs > 5000) fadeMs -= 5000; printStatus(); break;
    case '?': printStatus(); break;
  }
}

void setup() {
  pinMode(PIN_W, OUTPUT);
  pinMode(PIN_B, OUTPUT);
  pinMode(PIN_R, OUTPUT);
  pinMode(PIN_BTN, INPUT_PULLUP);
  Serial.begin(9600);
  Serial.println("Komandos: 1=ijungti, 0=isjungti, s=scena, +/-=fade trukme, ?=busena");
  apply();
}

void loop() {
  handleButton();
  handleSerial();

  unsigned long now = millis();
  float step = (float)(now - lastStep) / fadeMs;
  lastStep = now;

  if (level != target) {
    if (level < target) level = min(level + step, target);
    else                level = max(level - step, target);
    if (level == target) {             // pasiekta – pyptelim
      tone(PIN_BUZ, target > 0.5 ? 1320 : 660, 120);
      printStatus();
    }
  }
  apply();
  delay(5);
}
```

**Ką pamatysite ir išgirsite:**
- mygtuko paspaudimas: šviesa per 10 s sklandžiai įsižiebia, pabaigoje pasigirsta aukštas pyptelėjimas;
- antras paspaudimas: šviesa per 10 s užgęsta, pasigirsta žemas pyptelėjimas;
- Serial Monitor lange įvedus `s` ir paspaudus Enter, perjungiama scena: diena, tik mėlyna, mišri, mėnulis;
- įvedus `+` arba `-`, įsižiebimo trukmė pailgėja arba sutrumpėja 5 s.

**Ką išmoksite:**
- Programa niekada „nestovi“ ant `delay()`, todėl įsižiebimo metu galima spausti mygtuką ir rašyti komandas. Tai **neblokuojantis** valdymas, kurį naudoja visi T variantai.
- Serial komandos yra pirmas nuotolinio valdymo žingsnis. Vėliau tas pačias komandas siųs ESP8266 per WiFi arba IR pultelis (9 pratimas).

**Kai atkeliaus juostos:** D9 ir D10 vietoj LED prijungti per 1 kΩ prie 2N2222A bazės (8 pratimas), o juostą – prie 12 V ir kolektoriaus pagal T4 schemą. Kodas lieka tas pats; T4 versija tik prideda 4096 žingsnių PWM baltai ir mėlynai.

---

## Kai neveikia

| Požymis | Dažniausia priežastis | Ką daryti |
|---|---|---|
| Tools → Port sąraše nieko nėra | Laidas skirtas tik krovimui arba trūksta CH340 tvarkyklės (P2) | Kitas laidas; tvarkyklė iš 0 skyriaus |
| `avrdude: stk500_getsync() ... not in sync` | Pasirinkta ne ta plokštė ar prievadas; P2 DIP jungikliai ne 3,4 | Patikrinti Tools → Board ir Port; P2 – 3 ir 4 ON |
| Įkelta, bet LED nedega | LED apverstas arba neteisingai įstatytas į maketinę plokštę | Apversti LED; patikrinti, ar kojelės skirtingose eilutėse |
| Serial Monitor rodo „šiukšles“ | Neteisingas greitis | Nustatyti 9600 |
| Mygtukas „nieko nedaro“ arba veikia visada | Prijungtos tos pačios pusės kojelės | Jungti įstrižas kojeles |
| RGB spalvos apverstos (dega, kai turėtų užgesti) | Bendras anodas | `COMMON_ANODE = true` |
| Su garsu „užstringa“ PWM ant D3/D11 (UNO) ar D9/D10 (Mega) | `tone()` laikmačio konfliktas | Naudoti 10 pratimo išvadus |

## Pažangos lapas

- [ ] 0. Arduino IDE įdiegta, plokštė matoma
- [ ] 1. „L“ mirksi, Serial Monitor rodo tekstą
- [ ] 2. Išorinis LED, SOS
- [ ] 3. Mygtukas su skaitikliu
- [ ] 4. Melodija ir pypsėjimas
- [ ] 5. Tiesinis ir gamma įsižiebimas palyginti
- [ ] 6. Potenciometras ir Serial Plotter
- [ ] 7. RGB scenos
- [ ] 8. Tranzistorius valdo 3 LED
- [ ] 9. IR pultelis
- [ ] 10. Mini akvariumas veikia
- [ ] Tas pats patikrinta su P1 arba P2 (Mega)
