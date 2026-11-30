# Custom Kolonėlių Projektas (V1) – Analizė, Kritika ir Pasiūlymai

Šiame dokumente pateikiama pirminės (V1) komponentų sąrankos techninė analizė, silpnųjų vietų įvertinimas, privalomi aparatūriniai bei programiniai nustatymai ir konkretūs pasiūlymai sistemos patobulinimui.

---

## 1. V1 Komponentų sąrašas

| Komponentas | Modelis / Specifikacija | Kiekis | Pastabos |
| :--- | :--- | :---: | :--- |
| **Woofer (Žemadažnis)** | SB Acoustics Satori MW16P-4 (6.5", 4 Ω) | 4 vnt. | Po 2 vnt. kolonėlei |
| **Tweeter (Aukštadažnis)** | SB Acoustics SB26ADC-C000-4 (4 Ω) | 2 vnt. | Po 1 vnt. kolonėlei |
| **Waveguide (Ruporas)** | SB Acoustics WG148R (148 mm) | 2 vnt. | Optimizuotas SB26 serijai |
| **Stiprintuvas / DSP** | Dayton Audio KABD-4100 | 2 vnt. | Po 1 plokštę kolonėlei (4x100W) |
| **Maitinimo blokas** | MeanWell LRS-350-36 (36 V, 9.7 A) | 2 vnt. | Po 1 bloką stiprintuvui |
| **Bass-Reflex portas** | Precision Port Ø68 mm | 2 vnt. | Po 1 portą kolonėlei |
| **Slopinimas (Damping)** | Akustinis veltinis + polyfill | Pagal poreikį | Vidiniam korpuso slopinimui |
| **Sandarinimas** | Self-adhesive speaker sealing tape | 1 rulonas | Garsiakalbių ir plokščių sandarinimui |
| **Terminalai** | Binding posts (garsiakalbių gnybtai) | 2 kompl. | Gali būti nereikalingi aktyviai sistemai |

---

## 2. Stipriosios pusės (Kas parinkta puikiai)

* **Aukščiausios klasės akustinė bazė:** **SB Acoustics Satori MW16P-4** ir **SB26ADC-C000-4** su **WG148R** ruporu yra vienas geriausių derinių DIY akustikoje. Ruporas suvienodina aukštadažnio ir žemadažnių kryptingumą (sklaidą) bei leidžia saugiai nuleisti skiriamąjį dažnį iki ~1,6–2,0 kHz.
* **Aktyvus 2.5 juostos (2.5-way) potencialas:** Naudojant atskirą stiprintuvo kanalą kiekvienam garsiakalbiui, galima realizuoti 2.5 juostos topologiją (vienas woofer groja iki skiriamojo dažnio su tweeteriu, o antrasis padeda tik žemiausiame diapazone iki ~300–400 Hz). Tai kompensuoja *baffle step* nuostolius ir išvengia vertikalios sklaidos iškraipymų.
* **Lankstus DSP valdymas:** KABD-4100 turimas ADAU1701 lustas leidžia tiksliai koreguoti fazes, vėlinimus (time alignment) ir dažninę charakteristiką be brangių pasyvių filtrų.

---

## 3. Silpnosios vietos ir techninė kritika

### 3.1. Varžų (4 Ω) ir stiprintuvo tiltavimo (BTL) rizika
* **Problema:** KABD-4100 palaiko 4 Ω apkrovą tik standartiniu 4 kanalų (Single-Ended) režimu. Tiltuotas (PBTL) režimas reikalauja minimum **8 Ω** apkrovos.
* **Rizika:** Jei du MW16P-4 (4 Ω) sujungsi lygiagrečiai (gausis 2 Ω) arba įjungsi tiltavimo režimą, suveiks apsauga arba perkais stiprintuvo mikroschema.

### 3.2. Maitinimo bloko (LRS-350-36) akustinis triukšmas ir įtampa
* **Triukšmas:** **MeanWell LRS-350-36** turi įmontuotą **aktyvų ventiliatorių**. Tylioje namų aplinkoje jis gali girdėtis, ypač jei maitinimo blokas neizoliuotas.
* **Per aukšta įtampa:** Gamykliškai LRS-350-36 išėjimo įtampa kartais siekia 36,3–36,5 V, o tai yra ties pačia KABD-4100 apsaugos nuo viršįtampių (OVP) riba (36 V).

### 3.3. Aukštadažnio foninis šnypštimas (Noise Floor) ir apsauga
* **Šnypštimas:** Jautrus aukštadažnis (~90 dB) kartu su ADAU1701 D klasės stiprintuvu skleis girdimą foninį šnypštimą (*hiss*), jei nebus naudojamas pasyvus slopinimas.
* **Apsaugos trūkumas:** Tiesioginis aukštadažnio prijungimas prie 100 W stiprintuvo be apsauginio kondensatoriaus kelia riziką sudeginti ritę per klaidą pakeitus DSP nustatymus.

### 3.4. Dviejų atskirų KABD-4100 sinchronizavimas (Stereo valdymas)
* **Bluetooth apribojimas:** Dvi atskiros plokštės negali veikti kaip viena belaidė stereo pora be išorinio Bluetooth imtuvo.
* **Garsumo balansas:** Naudojant du atskirus stiprintuvus, garsumą būtina reguliuoti prieš stiprintuvus (išoriniame šaltinyje/DAC), kad neišsiderintų kairės ir dešinės kolonėlės balansas.

### 3.5. Per siauras Bass-Reflex portas (Ø68 mm)
* Dviem ilgos eigos (±6 mm Xmax) 6,5" garsiakalbiams vienas **Ø68 mm** portas per kolonėlę yra per siauras. Klausant garsiau, didelis oro srauto greitis sukels girdimą švilpimą (*port chuffing*).

### 3.6. Pertekliniai komponentai sąraše
* **Garsiakalbių terminalai (Binding posts):** Kadangi stiprintuvai yra aktyvūs, įprastų pasyvių garsiakalbių gnybtų kolonėlės išorėje nereikia (nebent stiprintuvai bus montuojami atskiroje išorinėje dėžėje).

---

## 4. Privalomi nustatymai ir pakeitimai V1 sąrankoje

Jei liekama prie esamų V1 komponentų, prieš paleidžiant sistemą **būtina atlikti šiuos veiksmus**:

1. **Maitinimo bloko įtampos sumažinimas:** Atsuktuvu pasukti ant **MeanWell LRS-350-36** esantį potenciometrą (**V ADJ**) prieš laikrodžio rodyklę ir nustatyti išėjimo įtampą ties **33–34 V** (matuojant multimetru).
2. **Stiprintuvo režimo parinkimas:** Nustatyti KABD-4100 į **4.0 (4 kanalų SE)** režimą. Garsiakalbius jungti po vieną į atskirus kanalus:
   * *Ch 1:* Woofer #1 (4 Ω)
   * *Ch 2:* Woofer #2 (4 Ω)
   * *Ch 3:* Tweeter (4 Ω)
   * *Ch 4:* Laisvas
3. **Apsauginis filtras ir L-pad aukštadažniui:** Nuosekliai su SB26ADC-C000-4 įlituoti **15–22 µF** plėvelinį/bipolinį kondensatorių (apsaugai nuo žemų dažnių) ir **~6–8 dB L-pad** rezistorių grandinę (foninio šnypštimo slopinimui).
4. **DSP konfigūracija (SigmaStudio):**
   * Vieną plokštę sukonfigūruoti **tik Kairiam (L)** kanalui, kitą – **tik Dešiniam (R)** kanalui.
   * Atjungti vietinį garsumo reguliavimą ir integruotą Bluetooth.

---

## 5. Rekomenduojami patobulinimai (Ką verta pakeisti / papildyti)

* **[PRIVALOMA] Pridėti DSP programuotoją:** Įtraukti **Dayton Audio ICP1** (USB programavimo modulį), be kurio nebus įmanoma įkelti krosoverio filtrų į KABD-4100.
* **[REKOMENDUOJAMA] Pakeisti maitinimo blokus į tylius:** Pakeisti *LRS-350-36* į **MeanWell LRS-200-36** (be ventiliatoriaus, 200 W namų sąlygoms visiškai pakanka) arba **UHP-350-36** (350 W be ventiliatoriaus).
* **[REKOMENDUOJAMA] Padidinti porto diametrą:** Pakeisti Ø68 mm portą į **Ø80–100 mm** (arba naudoti du Ø68 mm portus vienai kolonėlei), jei leidžia korpuso gylis.
* **[REKOMENDUOJAMA] Pakeisti jungtis į aktyvias:** Vietoj *binding posts* naudoti **XLR arba RCA** įvesties lizdus bei **IEC C14** maitinimo lizdą su jungikliu ir saugikliu.
* **[REKOMENDUOJAMA] Įsigyti matavimo mikrofoną:** Aktyvaus DSP krosoverio suvedimui būtinas kalibruotas mikrofonas (pvz., **miniDSP UMIK-1**).