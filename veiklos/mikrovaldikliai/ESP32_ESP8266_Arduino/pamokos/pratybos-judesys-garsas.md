# Pratybos: įsijungė, pajudėjo, pasigirdo

Sudaryta 2026-12-01. Šis failas papildo [lestplay.md](lestplay.md). Ten pratimai nuosekliai veda link akvariumo LED juostos, o čia tikslas kitas – **kuo paprasčiau ir greičiau pajusti gyvą rezultatą** su turimu `K1` rinkiniu ([R1-turima-iranga.md](../R1-turima-iranga.md)): kažkas fiziškai **spragteli**, **pajuda** arba **sureaguoja į ranką**.

> Kodas parašytas šiems pratimams ir **dar fiziškai neišbandytas su jūsų plokštėmis**. Prieš pradedant verta dirstelėti į `K1` dėžę ir patikrinti, ar pasirinktos dalys tikrai joje yra.

## Pratimų apžvalga

Pradžiai rekomenduojama **Arduino UNO R3** plokštė iš rinkinio `K1` (nereikia tvarkytis su `P2` DIP jungikliais ir `CH340` tvarkykle).

| Nr. | Pratimas | Ką pamatysi / išgirsi | Reikalingos dalys | Laidai | Laikas |
|---|---|---|---|---|---|
| 0 | **Patikra** ([lestplay.md](lestplay.md) 1 pratimas) | Mirksi plokštės „L“ LED, kompiuteryje rašomas tekstas | Tik UNO + USB laidas | 0 | 5 min |
| **A** | **„Klakt!“ relė** | Garsus mechaninis spragtelėjimas + užsidega relės LED | Relės modulis | 3 | 10 min |
| **B** | **„Pajudėjo!“ servo** | Balta svirtelė sukasi pagal komandas (ir priedas su *joystick'u*) | SG90 servo (+ *joystick* priedui) | 3 | 15 min |
| **C** | **„Parkavimo jutiklis“** | Artini delną → pypsi vis greičiau ir aukščiau, rodo cm | HC-SR04 + pasyvus zumeris | 6 | 20 min |
| **D** | **„Šlagbaumas“ (3 viename)** | Užsidega LED, pypteli ir pakyla svirtelė; vėliau nusileidžia | SG90 + pasyvus zumeris | 5 | 20 min |

Iš [lestplay.md](lestplay.md) prie šių pratybų dar labiausiai verta paimti **4 pratimą** (zumerio melodija) ir **5 pratimą** (sklandus LED įsižiebimas su *gamma*).

---

## Prieš pradedant: saugumas ir laidų smulkmenos

### 5 svarbiausios taisyklės
1. **Laidus junkite ir keiskite tik ištraukę USB laidą iš kompiuterio.**
2. **Niekada nejunkite `5V` tiesiai į `GND`** (trumpasis jungimas gali pažeisti plokštę ar USB prievadą).
3. **Prie relės modulio nejunkite 230 V.** Žalius varžtinius relės gnybtus palikite visiškai tuščius – relė puikiai spragteli ir uždega savo LED vien nuo 5 V.
4. **SG90 servo sukite be apkrovos** (užmaukite tik lengvą plastikinę svirtelę iš komplekto). Vienam neapkrautam servo dažniausiai užtenka kompiuterio USB 5 V, bet jei pajudėjus plokštė persikrauna, prijunkite rinkinio 9 V maitinimo bloką į apvalų UNO DC lizdą.
5. **Serial Monitor greitis – `9600`.** Įvedus komandą (pvz., `1`), reikia paspausti **Enter**.

### Kaip sujungti laidus su turimu `K1` rinkiniu
Pagal dėžės sąrašą rinkinyje yra daug **M–M** (su metaliniais galiukais abiejuose galuose) laidų ir **F–F** (su skylutėmis abiejuose galuose) Dupont laidų:
- **SG90 servo** kištukas turi **skylutes (F)**, o UNO plokštė – irgi **skylutes (F)**. Todėl tarp jų tiesiogiai tinka paprasti **M–M** laidai – jokios maketinės plokštės nereikia.
- **Relės modulis, HC-SR04 ir *joystick'as*** turi kyšančius **metalinius kontaktus (M)**, o UNO – skylutes (F). Jei neturite M–F laidų:
  - **1 būdas (paprasčiausias):** įstatykite modulį (pvz., HC-SR04) į **maketinę plokštę** ir iš jos eilučių veskite **M–M** laidus į UNO.
  - **2 būdas (relės moduliui ar *joystick'ui*):** ant modulio kontaktų užmaukite **F–F** laidą, o į kitą to laido galą įkiškite **M–M** laidą ir veskite į UNO.
- **Vienas `5V` išvadas UNO plokštėje:** UNO turi tik vieną `5V` lizdą ir tris `GND` lizdus. Pratimams **A, B, C ir D** vieno `5V` užtenka (zumeriui `5V` nereikia). Tik priede **B2** (kai vienu metu reikia maitinti ir servo, ir *joystick'ą*) `5V` išvadą nuveskite į vieną maketinės plokštės eilutę (5 sujungtos skylutės), o iš tos pačios eilutės paimkite du `5V` laidus – po vieną abiem moduliams.

### Programinės aplinkos paruošimas (vieną kartą)
1. Įdiekite **Arduino IDE 2** (žr. [lestplay.md](lestplay.md) 0 skyrių).
2. Prijunkite UNO per USB, pasirinkite **Tools → Board → Arduino AVR Boards → Arduino Uno** ir **Tools → Port → COM...**.
3. Pirmiausia įkelkite [lestplay.md](lestplay.md) **1 pratimą** („Labas“). Kai plokštės LED „L“ pradės mirksėti, o **Tools → Serial Monitor** (greitis `9600`) rodys tekstą – viskas paruošta.

---

## Pratimas A: „Klakt!“ – relės modulis (šviesa + mechaninis garsas)

Pats apčiuopiamiausias „įjungiau / išjungiau“ pojūtis be jokios maketinės plokštės: relės viduje elektromagnetas fiziškai perjungia kontaktą (girdisi aiškus **klakt!**) ir užsidega ant modulio esantis LED.

### Reikalingos dalys
- Arduino UNO + USB laidas
- Relės modulis iš `K1` (dažniausiai mėlynas kubelis ant mažos plokštelės su 3 kontaktų eilute vienoje pusėje ir 3 žaliais varžtiniais gnybtais kitoje)
- 3 laidai

### Pajungimas (ištraukus USB!)

Žiūrėkite į mažus užrašus šalia 3 adatėlių ant relės modulio (užrašai kartais skiriasi priklausomai nuo gamintojo):

| Relės modulis | Dažni užrašai ant plokštelės | UNO išvadas |
|---|---|---|
| Maitinimas (+) | `VCC` arba `+` | `5V` |
| Žemė (−) | `GND` arba `−` | `GND` |
| Valdymo signalas | `IN`, `IN1` arba `S` | `D7` |

```
UNO 5V  ────────────── VCC (+)   [ Relės modulis ]
UNO GND ────────────── GND (−)   [  (žali varžtai ]
UNO D7  ────────────── IN  (S)   [   lieka tušti) ]
```

### Kodas

Nukopijuokite į naują Arduino IDE langą (**File → New Sketch**) ir spauskite **Upload** (→):

```cpp
const uint8_t PIN_RELAY = 7;

// Dauguma Arduino relių modulių įsijungia gavus LOW signalą (active-LOW).
// Jei parašius '1' relė išsijungia, o parašius '0' įsijungia – pakeiskite į false.
const bool RELAY_ACTIVE_LOW = true;

void setRelay(bool on) {
  bool level = RELAY_ACTIVE_LOW ? !on : on;
  digitalWrite(PIN_RELAY, level ? HIGH : LOW);
  Serial.println(on ? "Rele: IJUNGTA (klakt!)" : "Rele: ISJUNGTA");
}

void setup() {
  // Pirma nustatome išjungtą būseną, kad įjungus USB relė be reikalo nespragteltų
  digitalWrite(PIN_RELAY, RELAY_ACTIVE_LOW ? HIGH : LOW);
  pinMode(PIN_RELAY, OUTPUT);

  Serial.begin(9600);
  Serial.println("Reles valdymas paruostas.");
  Serial.println("Komandos: 1 = ijungti, 0 = isjungti, t = 3x testas");
}

void loop() {
  if (!Serial.available()) return;
  char c = Serial.read();

  if (c == '1') {
    setRelay(true);
  } else if (c == '0') {
    setRelay(false);
  } else if (c == 't' || c == 'T') {
    Serial.println("Testas: 3 spragtelejimai...");
    for (int i = 0; i < 3; i++) {
      setRelay(true);
      delay(600);
      setRelay(false);
      delay(600);
    }
    Serial.println("Testas baigtas.");
  }
}
```

### Ką pamatysi ir išgirsi
1. Atidaryk **Tools → Serial Monitor** (greitis `9600`).
2. Viršutiniame laukelyje įrašyk `1` ir spausk **Enter** → relė garsiai spragteli, užsidega jos LED.
3. Įrašyk `0` ir spausk **Enter** → vėl spragteli ir užgęsta.
4. Įrašyk `t` ir spausk **Enter** → relė pati 3 kartus įsijungs ir išsijungs.

**Mini užduotis sau:** pridėk komandą `5`, kuri įjungtų relę, palauktų `5000` ms (5 sekundes) ir pati ją išjungtų – štai ir paprastas laikmačio jungiklis.

---

## Pratimas B: „Pajudėjo!“ – SG90 servo varikliukas

Mažas mėlynas (arba pusiau skaidrus) varikliukas su 3 spalvotais laidais. Į komplektą įeina baltos plastikinės svirtelės (rageliai) – užmaukite vieną ant dantytos ašelės (varžtelio sukti nebūtina, užtenka tiesiog uždėti), kad aiškiai matytųsi kampas.

### Reikalingos dalys
- Arduino UNO + USB laidas
- SG90 servo varikliukas + plastikinė svirtelė
- 3 **M–M** laidai

### Pajungimas (ištraukus USB!)

Įkiškite M–M laidus tiesiai į SG90 juodą 3 skylių kištuką, o kitus galus – į UNO:

| SG90 laido spalva | Paskirtis | UNO išvadas |
|---|---|---|
| **Rudas** (kartais juodas) | Žemė (−) | `GND` |
| **Raudonas** (vidurinis) | Maitinimas (+) | `5V` |
| **Oranžinis** (kartais geltonas) | Valdymo signalas | `D9` |

```
UNO GND ─────── Rudas (arba juodas)  ─┐
UNO 5V  ─────── Raudonas (vidurinis) ─┼─ [ SG90 servo ]
UNO D9  ─────── Oranžinis (geltonas) ─┘
```

### Kodas

`Servo.h` biblioteka įdiegta Arduino IDE pagal nutylėjimą – papildomai nieko siųstis nereikia.

*(Pastaba: pigūs SG90 varikliukai ties 0° ir 180° kartais remiasi į vidinį plastikinį ribotuvą ir garsiai zvimbia. Todėl kode naudojamas saugus **15°–165°** diapazonas.)*

```cpp
#include <Servo.h>

const uint8_t PIN_SERVO = 9;
Servo myServo;
int currentAngle = 90;

void moveSmooth(int targetAngle) {
  targetAngle = constrain(targetAngle, 15, 165);
  int step = (targetAngle > currentAngle) ? 1 : -1;

  while (currentAngle != targetAngle) {
    currentAngle += step;
    myServo.write(currentAngle);
    delay(12);   // mažesnis skaičius = greičiau, didesnis = lėčiau ir tyliau
  }

  Serial.print("Kampas: ");
  Serial.print(currentAngle);
  Serial.println(" laipsn.");
}

void setup() {
  Serial.begin(9600);
  myServo.attach(PIN_SERVO);
  myServo.write(currentAngle);

  Serial.println("Servo paruostas (90 laipsn.).");
  Serial.println("Komandos: a=kaire(15), s=centras(90), d=desine(165), +=+15, -=-15, w=pamojuoti");
}

void loop() {
  if (!Serial.available()) return;
  char c = Serial.read();

  switch (c) {
    case 'a': case 'A': moveSmooth(15);  break;
    case 's': case 'S': moveSmooth(90);  break;
    case 'd': case 'D': moveSmooth(165); break;
    case '+':           moveSmooth(currentAngle + 15); break;
    case '-':           moveSmooth(currentAngle - 15); break;
    case 'w': case 'W':
      Serial.println("Mojuojam!");
      for (int i = 0; i < 3; i++) {
        moveSmooth(45);
        moveSmooth(135);
      }
      moveSmooth(90);
      break;
  }
}
```

### Ką pamatysi ir išgirsi
- Atidarius Serial Monitor (`9600`) ir įvedus `a`, `s`, `d` arba `w`, svirtelė sklandžiai pasisuka su būdingu tyliu varikliuko dūzgimu.
- Pabandyk pakeisti `delay(12)` į `delay(30)` (lėtas „robotiškas“ judesys) arba `delay(4)` (greitas šuolis).

### Priedas B2: servo valdymas ranka su *joystick'u*

Jei norisi valdyti ne klaviatūra, o nykščiu – pridėk kreipiamąją svirtelę (*joystick*) iš rinkinio.

**Pajungimas (ištraukus USB!):**
Kadangi ir servo, ir *joystick'ui* reikia `5V`, padalinkite jį per bet kurią vieną maketinės plokštės eilutę (5 sujungtos skylutės):
- `UNO 5V` → maketinės plokštės eilutė → iš tos pačios eilutės vienas laidas į **SG90 raudoną**, kitas į ***joystick* `+5V` (arba `VCC`)**.
- **SG90 rudas** → `UNO GND`, **SG90 oranžinis** → `UNO D9`.
- ***Joystick* `GND`** → kitas `UNO GND`, ***joystick* `VRx`** → `UNO A0`. (`VRy` ir `SW` kol kas nereikia.)

```cpp
#include <Servo.h>

Servo myServo;

void setup() {
  myServo.attach(9);
  Serial.begin(9600);
}

void loop() {
  int raw = analogRead(A0);                 // 0 ... 1023
  int angle = map(raw, 0, 1023, 15, 165);   // paverčiame į saugų kampą
  myServo.write(angle);
  delay(20);
}
```

Pastumi svirtelę į kairę ar dešinę – servo iškart seka tavo ranką.

---

## Pratimas C: „Parkavimo jutiklis“ – HC-SR04 + pasyvus zumeris

Vienas gyviausių pratimų: nieko spausti nereikia, tiesiog artini delną prie dviejų „akyčių“ (ultragarsinio jutiklio `HC-SR04`), o zumeris pradeda pypsėti vis dažniau ir aukštesniu tonu – lyg automobilio parkavimo sistema.

### Reikalingos dalys
- Arduino UNO + USB laidas
- `HC-SR04` ultragarsinis atstumo jutiklis
- Pasyvus zumeris (apačioje matosi žalia plokštelė; kojelė prie `+` ženklo yra pliusas)
- Maketinė plokštė + ~6–7 **M–M** laidai

### Pajungimas (ištraukus USB!)

Įstatykite `HC-SR04` į maketinę plokštę taip, kad kiekviena iš 4 jo kojelių (`VCC`, `Trig`, `Echo`, `GND`) patektų į **atskirą** eilutę. Pasyvų zumerį irgi įstatykite į dvi atskiras eilutes (arba junkite tiesiai į UNO per laidus). Čia reikia tik **vieno `5V` išvado** – zumeriui `5V` nereikia.

| Modulis / dalis | Kontaktas | UNO išvadas |
|---|---|---|
| **HC-SR04** | `VCC` | `5V` |
| **HC-SR04** | `Trig` | `D11` |
| **HC-SR04** | `Echo` | `D10` |
| **HC-SR04** | `GND` | `GND` |
| **Pasyvus zumeris** | `+` (ilgesnė kojelė / ženklas `+`) | `D8` |
| **Pasyvus zumeris** | `−` (trumpesnė kojelė) | `GND` |

```
HC-SR04:  VCC ── UNO 5V     |  Zumeris: (+) ── UNO D8
          Trig ─ UNO D11    |           (−) ── UNO GND
          Echo ─ UNO D10    |
          GND ── UNO GND    |
```

### Kodas

```cpp
const uint8_t PIN_TRIG = 11;
const uint8_t PIN_ECHO = 10;
const uint8_t PIN_BUZ  = 8;

long readDistanceCm() {
  digitalWrite(PIN_TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(PIN_TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(PIN_TRIG, LOW);

  // 30000 µs limitas (~5 m), kad programa nestrigtų, kai priekyje tuščia
  unsigned long duration = pulseIn(PIN_ECHO, HIGH, 30000);
  if (duration == 0) return -1;
  return duration / 58;
}

void setup() {
  pinMode(PIN_TRIG, OUTPUT);
  pinMode(PIN_ECHO, INPUT);
  Serial.begin(9600);
  Serial.println("Parkavimo jutiklis veikia. Artinkite delna prie HC-SR04 (< 40 cm).");
}

void loop() {
  long cm = readDistanceCm();

  if (cm < 0 || cm > 40) {
    noTone(PIN_BUZ);
    Serial.println("Atstumas: > 40 cm (tylu)");
    delay(120);
    return;
  }

  Serial.print("Atstumas: ");
  Serial.print(cm);
  Serial.println(" cm");

  if (cm <= 10) {
    // Labai arti – ištisinis pavojaus signalas
    tone(PIN_BUZ, 1800);
    delay(80);
  } else {
    // Kuo arčiau (nuo 40 iki 10 cm), tuo aukštesnis garsas ir trumpesnė pauzė
    int freq    = map(cm, 10, 40, 1500, 700);
    int pauseMs = map(cm, 10, 40, 60, 450);
    tone(PIN_BUZ, freq, 60);
    delay(60 + pauseMs);
  }
}
```

### Ką pamatysi ir išgirsi
- Kai priešais jutiklį nieko nėra (toliau nei 40 cm) – tylu.
- Pridėk delną ~35 cm atstumu ir lėtai artink: Serial Monitor lange mažėja centimetrai, o pypsėjimas greitėja ir aukštėja.
- Ties 10 cm pasigirsta ištisinis „stop“ signalas.

---

## Pratimas D: „Šlagbaumas“ – 3 pojūčiai viename (įsijungė + pajudėjo + pasigirdo)

Sujungia viską, ko prašei, viename minimaliame 5 laidų bandyme: paspaudi komandą → **užsidega šviesa** (plokštės LED „L“), **pasigirsta garsas** (zumeris) ir **pakyla „užtvara“** (SG90 servo). Čia vėl užtenka tik **vieno `5V` išvado**, todėl maketinės plokštės net nereikia!

### Reikalingos dalys
- Arduino UNO + USB laidas (naudojame įmontuotą LED „L“ ant `D13`)
- SG90 servo + plastikinė svirtelė
- Pasyvus zumeris
- 5 **M–M** laidai (jei zumerio kojelės trumpos, patogiau įstatyti jį į maketinę plokštę ir prijungti 2 laidais)

### Pajungimas (ištraukus USB!)

| Dalis | Kontaktas | UNO išvadas |
|---|---|---|
| **SG90 servo** | Rudas / juodas (−) | `GND` |
| **SG90 servo** | Raudonas (+) | `5V` |
| **SG90 servo** | Oranžinis / geltonas (signalas) | `D9` |
| **Pasyvus zumeris** | `+` | `D8` |
| **Pasyvus zumeris** | `−` | `GND` (kitas laisvas GND lizdas) |

*(Techninė pastaba dėl laikmačių: UNO plokštėje `Servo.h` naudoja 1 laikmatį, o `tone()` – 2 laikmatį, todėl kartu jie veikia be konflikto, kol šalia nenaudojate `analogWrite()` ant D3, D9, D10 ar D11.)*

### Kodas

```cpp
#include <Servo.h>

const uint8_t PIN_SERVO = 9;
const uint8_t PIN_BUZ   = 8;

const int ANGLE_CLOSED = 15;    // nuleista užtvara
const int ANGLE_OPEN   = 105;   // pakelta 90 laipsnių

Servo barrier;
int currentAngle = ANGLE_CLOSED;
bool isOpen = false;

void moveBarrier(int targetAngle) {
  int step = (targetAngle > currentAngle) ? 1 : -1;
  while (currentAngle != targetAngle) {
    currentAngle += step;
    barrier.write(currentAngle);
    delay(15);
  }
}

void openBarrier() {
  if (isOpen) {
    Serial.println("Jau atidaryta.");
    return;
  }
  Serial.println("ATIDAROMA...");
  digitalWrite(LED_BUILTIN, HIGH);      // 1. Įsijungia šviesa
  tone(PIN_BUZ, 660, 100);              // 2. Aukštėjantis garsas
  delay(120);
  tone(PIN_BUZ, 990, 150);
  delay(170);
  moveBarrier(ANGLE_OPEN);              // 3. Pakyla užtvara
  isOpen = true;
  Serial.println("Atidaryta!");
}

void closeBarrier() {
  if (!isOpen) {
    Serial.println("Jau uzdaryta.");
    return;
  }
  Serial.println("UZDAROMA...");
  tone(PIN_BUZ, 990, 100);              // 1. Žemėjantis garsas
  delay(120);
  tone(PIN_BUZ, 660, 150);
  delay(170);
  moveBarrier(ANGLE_CLOSED);            // 2. Nusileidžia užtvara
  digitalWrite(LED_BUILTIN, LOW);       // 3. Šviesa užgęsta
  isOpen = false;
  Serial.println("Uzdaryta.");
}

void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
  digitalWrite(LED_BUILTIN, LOW);

  barrier.attach(PIN_SERVO);
  barrier.write(ANGLE_CLOSED);

  Serial.begin(9600);
  Serial.println("Slagbaumas paruostas!");
  Serial.println("Komandos: 1 = atidaryti, 0 = uzdaryti, p = praleisti (3 s)");
}

void loop() {
  if (!Serial.available()) return;
  char c = Serial.read();

  if (c == '1') {
    openBarrier();
  } else if (c == '0') {
    closeBarrier();
  } else if (c == 'p' || c == 'P') {
    openBarrier();
    delay(3000);
    closeBarrier();
  }
}
```

### Ką pamatysi ir išgirsi
- Įvedi `1` → užsidega UNO „L“ lemputė, pasigirsta du aukštėjantys pyptelėjimai ir svirtelė sklandžiai pakyla 90° kampu.
- Įvedi `0` → du žemėjantys pyptelėjimai, svirtelė nusileidžia, lemputė užgęsta.
- Įvedi `p` → atsidaro, palaukia 3 sekundes ir pats užsidaro.

**Kitas žingsnis (kai norėsis dar įdomiau):** sujunk **C** ir **D** pratimus – per maketinę plokštę padalink `5V` abiem (`HC-SR04` ir `SG90`), o `loop()` dalyje vietoj `Serial` tikrink `readDistanceCm()`: kai prikiši ranką arčiau nei 20 cm, „šlagbaumas“ pats pakyla, o patraukus ranką po 3 s nusileidžia.

---

## Kai kas nors neveikia

| Požymis | Dažniausia priežastis | Ką daryti |
|---|---|---|
| Relė įsijungia parašius `0`, o išsijungia parašius `1` | Modulis yra *active-HIGH* vietoj *active-LOW* | A pratimo kodo 5 eilutėje pakeisti `RELAY_ACTIVE_LOW` į `false` |
| Relės LED užsidega, bet nėra spragtelėjimo | Per silpnas maitinimas arba prastas kontaktas | Patikrinti, ar `VCC` tikrai įkištas į `5V` (ne į `3.3V`!) |
| Servo tik trūkčioja, o UNO persikrauna (Serial vėl išveda pradinį tekstą) | Staigus srovės šuolis per USB | Prijungti rinkinio 9 V bloką į UNO DC lizdą arba padidinti `delay(15)` iki `delay(25)` |
| Servo zvimbia pasiekęs galinę padėtį | Svirtelė remiasi į mechaninį ribotuvą | Siaurinti kampų ribas (pvz., `20` ir `160` vietoj `15` ir `165`) |
| Zumeris tyli arba tik tyliai šnypščia | Sumaišytas `+`/`−`, arba tai aktyvus zumeris | Patikrinti, ar `+` prijungtas prie `D8`; jei zumeris aktyvus (apačia juoda), vietoj `tone()` naudoti `digitalWrite(PIN_BUZ, HIGH)` |
| `HC-SR04` nuolat rodo `> 40 cm` | Sukeisti `Trig` ir `Echo` laidai arba jutiklis prastai įstatytas į maketinę plokštę | Patikrinti `Trig → D11`, `Echo → D10` ir kad visos 4 kojelės skirtingose eilutėse |
| Serial Monitor nereaguoja į `1` / `0` | Neteisingas greitis arba pamiršta paspausti Enter | Apačioje nustatyti `9600 baud` ir po simbolio spausti **Enter** |

---

## Pažangos lapas

- [ ] **0.** UNO prijungta, [lestplay.md](lestplay.md) 1 pratimas veikia („L“ mirksi)
- [ ] **A.** Relė spragteli ir uždega LED pagal `1` / `0` / `t`
- [ ] **B.** SG90 servo sukasi pagal klaviatūros komandas
- [ ] **B2.** SG90 servo seka *joystick'o* judesį
- [ ] **C.** `HC-SR04` + zumeris veikia kaip parkavimo jutiklis
- [ ] **D.** „Šlagbaumas“ sujungia šviesą, garsą ir judesį
