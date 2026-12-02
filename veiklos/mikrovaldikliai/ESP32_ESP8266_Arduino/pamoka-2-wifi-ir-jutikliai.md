# 2 pamoka: WiFi valdymas (`P2`) ir jutikliai + judesys (`UNO`)

Sudaryta 2026-12-02 kaip 1 pamokos tęsinys.

## Ką jau patikrinome 1 pamokoje (faktai)

- **UNO R3 (`K1`):** veikia, `ATmega16U2` USB–UART (`COM9`), sėkmingai įkeltas kodas, dvipusis `Serial` (`9600 baud`) patikrintas tiek per Arduino IDE Serial Monitor, tiek per [relay-web-control.html](relay-web-control.html) (Chrome Web Serial API).
- **Relės modulis (`K1`, `SRD-05VDC-SL-C`, `S + -` / `KY-019` tipas):** veikia, patikrinta empiriškai – **`active-HIGH`** (`5 V` = įjungta, `0 V` = išjungta; `RELAY_ACTIVE_LOW = false`).
- **Juoda `P2` plokštė (`Mega 2560 + ESP8266 WiFi`):** `CH340` USB–UART tvarkyklė Windows sistemoje jau veikia (`COM10`, `v3.9.2024.9`). Pati plokštė dar neflashinta.

> **Pastaba dėl kodo ir saugumo:** šio failo kodai dar fiziškai neišbandyti su tavo plokštėmis. Tikro namų WiFi pavadinimo (SSID) ir slaptažodžio į Git repozitorijos failus neįrašinėk – suvesk tik pačioje Arduino IDE prieš `Upload`.

---

## Variantas 1 (WiFi): Relės valdymas iš telefono naršyklės su `P2` (`Mega + ESP8266`)

### Architektūrinis principas
`P2` yra **dviejų nepriklausomų mikrovaldiklių plokštė**:
- **`ESP8266`** (3,3 V, WiFi) – tinklo sluoksnis: jungiasi prie namų WiFi ir kelia HTTP serverį (veikia bet kurioje naršyklėje – Chrome, Safari, Firefox, iPhone, Android).
- **`ATmega2560`** (5 V, 54 GPIO) – fizinės geležies sluoksnis: valdo tavo relę (`D7`).

Abu lustai tarpusavyje bendrauja per vidinę nuosekliąją sąsają (**`UART` / `Serial3`**), o plokštės viduryje esantis **8 geltonų DIP jungiklių blokas** fiziškai maršrutizuoja, kas su kuo sujungta:

```
Telefonas / PC (bet kuri naršyklė)
        │  HTTP (namų WiFi)
        ▼
  ESP8266 (HTTP serveris, 3,3 V)
        │  Vidinis UART (DIP 1,2 ON + slankiklis ant RXD3/TXD3)
        ▼
  ATmega2560 (Serial3 → D7, 5 V) ──► Relė (S + -) ──► KLINK!
        │  USB Serial0 (DIP 3,4 ON)
        ▼
  PC Serial Monitor (COM10, debug logai)
```

### `P2` DIP jungiklių lentelė (keisti tik ištraukus USB!)

Geltonas 8 jungiklių blokas yra juodos `P2` plokštės viduryje (užrašai šalia: `MCU->ESP`, `USB->MCU`, `USB->ESP`, `GND-GPIO0`).

| Režimas | `ON` (kairėn) | `OFF` (dešinėn) | Kada naudoti |
|---|---|---|---|
| **1. Flashinti `ESP8266`** | **5, 6, 7** | 1, 2, 3, 4, 8 | Kai įkeli WiFi kodą į `ESP8266` (`7` nuleidžia `GPIO0` į `GND` – bootloader režimas) |
| **2. Stebėti `ESP8266` (2a etapas)** | **5, 6** | 1, 2, 3, 4, 7, 8 | Kai paleidi `ESP8266` ir nori per `COM10` matyti jo gautą IP adresą |
| **3. Flashinti `Mega 2560`** | **3, 4** | 1, 2, 5, 6, 7, 8 | Kai įkeli relės kodą į `ATmega2560` |
| **4. Darbinis režimas (2b etapas)** | **1, 2, 3, 4** | 5, 6, 7, 8 | `ESP ↔ Mega Serial3` + `USB ↔ Mega Serial0` (debug logai per `COM10`) |

**Slankusis jungiklis šalia (`RXD0/TXD0 ↔ RXD3/TXD3`):** nustatyti į **`RXD3/TXD3`**, kad ESP naudotų Mega `Serial3` ir netrukdytų USB (`Serial0`).

---

### Pasiruošimas Arduino IDE (vieną kartą – ESP8266 palaikymas)

1. **File → Preferences** → laukelyje **Additional boards manager URLs** įrašyk:
   ```
   https://arduino.esp8266.com/stable/package_esp8266com_index.json
   ```
2. Kairėje atidaryk **Boards Manager** → surask **`esp8266`** (autorius *ESP8266 Community*) → **Install**.

---

### 2a etapas (~20 min): Tik `ESP8266` WiFi + HTTP serveris

Šiame etape relės dar neprijungiame – tik įsitikiname, kad `ESP8266` prisijungia prie WiFi ir atidaro valdymo puslapį tavo telefone.

**1. Nustatymai:**
- Ištrauk USB, nustatyk DIP: **`5, 6, 7 ON`**, kiti `OFF`. Prijunk `P2` per micro-USB (`COM10`).
- **Tools → Board → esp8266 → `Generic ESP8266 Module`**
- **Tools → Port → `COM10`**
- **Tools → Upload Speed → `115200`**

**2. Kodas `ESP8266` lustui:**
*(Tas pats kodas tiks ir 2b etapui – jis iškart siunčia `'1'`, `'0'`, `'t'` į UART.)*

```cpp
#include <ESP8266WiFi.h>
#include <ESP8266WebServer.h>

// Įrašyk savo 2,4 GHz WiFi duomenis (ESP8266 nepalaiko 5 GHz!)
const char* WIFI_SSID = "TAVO_WIFI_PAVADINIMAS";
const char* WIFI_PASS = "TAVO_SLAPTAZODIS";

ESP8266WebServer server(80);

const char HTML_PAGE[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html lang="lt">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>P2 WiFi Relė</title>
  <style>
    body { font-family: system-ui, sans-serif; background: #0f172a; color: #e2e8f0; padding: 24px; max-width: 420px; margin: auto; }
    button { width: 100%; padding: 16px; margin: 8px 0; font-size: 1.1rem; font-weight: 700; border: 0; border-radius: 10px; cursor: pointer; }
    .on { background: #22c55e; color: #052e16; }
    .off { background: #ef4444; color: #fff; }
    .test { background: #f59e0b; color: #451a03; }
    #out { margin-top: 12px; padding: 12px; background: #1e293b; border-radius: 8px; font-family: monospace; }
  </style>
</head>
<body>
  <h2>P2 WiFi Relė</h2>
  <button class="on"   onclick="cmd('/relay/on')">ĮJUNGTI (1)</button>
  <button class="off"  onclick="cmd('/relay/off')">IŠJUNGTI (0)</button>
  <button class="test" onclick="cmd('/relay/test')">3× TESTAS (t)</button>
  <div id="out">Paruošta.</div>
  <script>
    async function cmd(path) {
      const r = await fetch(path, { method: 'POST' });
      document.getElementById('out').textContent = await r.text();
    }
  </script>
</body>
</html>
)rawliteral";

void sendToMega(char c, const char* statusJson) {
  // Per UART išsiunčiame vieną komandos baitą (2b etape jį gaus Mega Serial3)
  Serial.write(c);
  server.send(200, "application/json", statusJson);
}

void setup() {
  Serial.begin(9600);
  delay(200);

  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASS);

  Serial.println();
  Serial.print("Jungiamasi prie WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println();
  Serial.print("Prisijungta! IP: http://");
  Serial.println(WiFi.localIP());

  server.on("/", HTTP_GET, []() {
    server.send_P(200, "text/html", HTML_PAGE);
  });
  server.on("/relay/on", HTTP_POST, []() {
    sendToMega('1', "{\"cmd\":\"ON\"}");
  });
  server.on("/relay/off", HTTP_POST, []() {
    sendToMega('0', "{\"cmd\":\"OFF\"}");
  });
  server.on("/relay/test", HTTP_POST, []() {
    sendToMega('t', "{\"cmd\":\"TEST\"}");
  });
  server.on("/health", HTTP_GET, []() {
    String json = "{\"ok\":true,\"ip\":\"" + WiFi.localIP().toString() +
                  "\",\"rssi\":" + String(WiFi.RSSI()) + "}";
    server.send(200, "application/json", json);
  });

  server.begin();
}

void loop() {
  server.handleClient();
}
```

**3. Įkėlimas ir patikra:**
1. Spausk **Upload (`→`)**. *(Jei neprasideda įkėlimas – paspausk mažą `MODE` arba `RST` mygtuką ant `P2`, kai apačioje parašys `Connecting...`.)*
2. Kai baigs įkelti: **ištrauk USB**, perjunk DIP `7` į `OFF` (lieka **`5, 6 ON`**), vėl **įkišk USB**.
3. Atidaryk **Serial Monitor** (`9600 baud`) → pamatysi `Prisijungta! IP: http://192.168.x.x`.
4. Atsidaryk tą `http://192.168.x.x` adresą **telefono naršyklėje** (turi būti tame pačiame WiFi) ir paspausk mygtukus → Serial Monitor lange pamatysi ateinančius `1`, `0`, `t`!

---

### 2b etapas (~25 min): Sujungiame `ESP8266 ↔ Mega 2560 ↔ Relė`

Dabar įkeliame paprastą imtuvo programą į `ATmega2560` dalį ir prijungiame tavo `active-HIGH` relę.

**1. Įkėlimas į `Mega 2560`:**
- Ištrauk USB, nustatyk DIP: **`3, 4 ON`**, visi kiti `OFF`. Įkišk USB.
- **Tools → Board → Arduino AVR Boards → `Arduino Mega or Mega 2560`**
- **Tools → Port → `COM10`**

```cpp
const uint8_t PIN_RELAY = 7;
const bool RELAY_ACTIVE_LOW = false; // Patikrinta 1 pamokoje: tavo S + - relė yra active-HIGH

void setRelay(bool on) {
  bool level = RELAY_ACTIVE_LOW ? !on : on;
  digitalWrite(PIN_RELAY, level ? HIGH : LOW);
  Serial.println(on ? "[Mega] Rele: IJUNGTA" : "[Mega] Rele: ISJUNGTA");
}

void handleCmd(char c) {
  if (c == '1') {
    setRelay(true);
  } else if (c == '0') {
    setRelay(false);
  } else if (c == 't' || c == 'T') {
    for (int i = 0; i < 3; i++) {
      setRelay(true);  delay(500);
      setRelay(false); delay(500);
    }
  }
}

void setup() {
  digitalWrite(PIN_RELAY, RELAY_ACTIVE_LOW ? HIGH : LOW);
  pinMode(PIN_RELAY, OUTPUT);

  Serial.begin(9600);   // USB debug į kompiuterį (Serial0)
  Serial3.begin(9600);  // Vidinis UART iš ESP8266 (RXD3/TXD3)

  Serial.println("[Mega] Paruosta. Klausome Serial3 (ESP) ir Serial0 (USB).");
}

void loop() {
  // Komandos iš ESP8266 per vidinį Serial3
  if (Serial3.available()) {
    char c = Serial3.read();
    handleCmd(c);
  }

  // Tuo pačiu veikia ir tiesioginės komandos per USB Serial Monitor
  if (Serial.available()) {
    char c = Serial.read();
    handleCmd(c);
  }
}
```

**2. Galutinis sujungimas ir paleidimas:**
1. **Ištrauk USB.**
2. Prijunk tavo relę prie `P2`: **`S → 7`**, **`+ → 5V`**, **`- → GND`**.
3. Nustatyk **slankųjį jungiklį** į **`RXD3/TXD3`**.
4. Nustatyk **DIP jungiklius** į darbinį režimą: **`1, 2, 3, 4 ON`**, **`5, 6, 7, 8 OFF`**.
5. **Įkišk USB** (arba maitink iš paprasto 5 V telefono įkroviklio!).
6. Telefono naršyklėje atsidaryk `http://192.168.x.x` ir spausk **ĮJUNGTI** / **IŠJUNGTI** → relė ant stalo daro **KLINK!** *(Jei prijungta prie PC, Serial Monitor ant `COM10` tuo pačiu metu rodys `[Mega] Rele: IJUNGTA`.)*

*(Pastaba dėl protokolo ateičiai: šiame pratybų pavyzdyje tarp ESP ir Mega naudojame 1 baito komandas `'1'`/`'0'`/`'t'`. Rimtesnėje sistemoje – pvz. katilinėje – tarp ESP ir Mega reikėtų naudoti rėminį protokolą su pradžios/pabaigos simboliais, pvz. `<RELAY:1>\n`, ir patvirtinimu `ACK`, kad paleidimo metu ESP boot logai ar triukšmas negalėtų netyčia suveikti kaip komanda.)*

---

## Variantas 2 (be WiFi, ant `UNO` – `COM9`): Jutiklis (`INPUT`) + judesys (`SG90 servo`)

### Architektūrinis principas
1 pamokoje išbandėme tik skaitmeninį išėjimą (`OUTPUT`). Čia pridedame du naujus fizinius principus ant jau veikiančios UNO:
1. **Proporcinis išėjimas (`SG90 servo`):** valdomas ne paprastu `HIGH`/`LOW`, o 50 Hz dažnio impulsais, kurių trukmė (**1,0–2,0 ms**) nurodo tikslų kampą (15°–165°). Servo viduje yra grįžtamojo ryšio potenciometras ir valdiklis, todėl jis pats laiko užduotą padėtį.
2. **Fizinis įėjimas (`HC-SR04` ultragarsinis jutiklis):** UNO išsiunčia 10 µs paleidimo impulsą (`Trig`), o jutiklis grąžina `Echo` impulsą, kurio trukmė proporcinga ultragarso grįžimo laikui (`atstumas_cm ≈ trukmė_µs / 58`).

---

### 2.1 etapas (~10 min): SG90 servo valdymas per jau turimą [relay-web-control.html](relay-web-control.html)

1. Ištrauk USB, atjunk relę ir prijunk **SG90 servo** (3 `M–M` laidai, jokių maketinės plokštės jungčių):
   - **Rudas / juodas** → `UNO GND`
   - **Raudonas** (vidurinis) → `UNO 5V`
   - **Oranžinis / geltonas** → `UNO 9`
2. Įkelk **Pratimo B** kodą iš [pratybos-judesys-garsas.md](pratybos-judesys-garsas.md#pratimas-b-pajudėjo--sg90-servo-varikliukas).
3. Uždaryk Serial Monitor, atsidaryk [relay-web-control.html](relay-web-control.html) Chrome naršyklėje, prisijunk prie `COM9` ir laisvos komandos laukelyje siųsk **`a`** (15°), **`s`** (90°), **`d`** (165°), **`w`** (pamojavimas), **`+`**, **`-`**.

---

### 2.2 etapas (~20 min): Bekontaktis rankos jungiklis (`HC-SR04` → tavo relė)

Prikiši delną arčiau nei `20 cm` → relė padaro **KLINK** ir įsijungia; patrauki ranką → po 2 sekundžių išsijungia. Naudojama **histerezė** (įjungimo riba `20 cm`, išjungimo `25 cm` + 2 s užlaikymas), kad ant ribos relė neklaksėtų be sustojimo.

**Pajungimas (ištraukus USB!):**
Kadangi `5V` reikia abiem (`HC-SR04` ir relei), UNO `5V` padalink per vieną maketinės plokštės eilutę (pvz., `1a` iš UNO, `1b` į `HC-SR04 VCC`, `1c` į relės `+`):

| Modulis | Kontaktas | Kur jungti |
|---|---|---|
| **HC-SR04** | `VCC` | Maketinės plokštės `5V` eilutė (`1b`) |
| **HC-SR04** | `Trig` | `UNO 11` |
| **HC-SR04** | `Echo` | `UNO 10` |
| **HC-SR04** | `GND` | `UNO GND` |
| **Relė (`S + -`)** | `+` | Maketinės plokštės `5V` eilutė (`1c`) |
| **Relė (`S + -`)** | `-` | Kitas `UNO GND` |
| **Relė (`S + -`)** | `S` | `UNO 7` |

**Kodas (`Arduino UNO`, `COM9`):**

```cpp
const uint8_t PIN_TRIG  = 11;
const uint8_t PIN_ECHO  = 10;
const uint8_t PIN_RELAY = 7;

const bool RELAY_ACTIVE_LOW = false; // Tavo K1 relė: active-HIGH
const int  ON_DISTANCE_CM   = 20;    // Įjungti, kai arčiau nei 20 cm
const int  OFF_DISTANCE_CM  = 25;    // Išjungti, kai toliau nei 25 cm (histerezė)
const unsigned long HOLD_MS = 2000;  // Kiek ms palaikyti įjungtą patraukus ranką

bool relayOn = false;
unsigned long lastNearMs = 0;

void setRelay(bool on) {
  if (relayOn == on) return;
  relayOn = on;
  bool level = RELAY_ACTIVE_LOW ? !on : on;
  digitalWrite(PIN_RELAY, level ? HIGH : LOW);
  Serial.println(on ? ">>> Rele: IJUNGTA (ranka arti)" : "<<< Rele: ISJUNGTA");
}

long readDistanceCm() {
  digitalWrite(PIN_TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(PIN_TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(PIN_TRIG, LOW);

  unsigned long duration = pulseIn(PIN_ECHO, HIGH, 30000); // ~5 m timeout
  if (duration == 0) return -1;
  return duration / 58;
}

void setup() {
  digitalWrite(PIN_RELAY, RELAY_ACTIVE_LOW ? HIGH : LOW);
  pinMode(PIN_RELAY, OUTPUT);
  pinMode(PIN_TRIG, OUTPUT);
  pinMode(PIN_ECHO, INPUT);

  Serial.begin(9600);
  Serial.println("Bekontaktis reles jungiklis paruostas (riba < 20 cm).");
}

void loop() {
  long cm = readDistanceCm();
  unsigned long now = millis();

  if (cm > 0 && cm <= ON_DISTANCE_CM) {
    lastNearMs = now;
    setRelay(true);
  } else if (relayOn && (cm < 0 || cm >= OFF_DISTANCE_CM)) {
    if (now - lastNearMs >= HOLD_MS) {
      setRelay(false);
    }
  }

  Serial.print("Atstumas: ");
  if (cm < 0) Serial.println("> 500 cm");
  else { Serial.print(cm); Serial.println(" cm"); }

  delay(100);
}
```

---

## Pažangos lapas (2 pamoka)

- [ ] **Variantas 1 (2a):** `ESP8266` ant `P2` prisijungė prie WiFi, puslapis atsidaro telefone
- [ ] **Variantas 1 (2b):** Telefono naršyklė per `ESP8266 → Serial3 → Mega` klaksi tavo relę
- [ ] **Variantas 2 (2.1):** `SG90 servo` sukasi valdomas per [relay-web-control.html](relay-web-control.html)
- [ ] **Variantas 2 (2.2):** `HC-SR04` + relė veikia kaip bekontaktis jungiklis su histereze
