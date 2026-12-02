# ESP32 / ESP8266 / Arduino

Įrašyta 2026-11-29 kaip [mikrovaldiklių veiklos](../README.md) šaka, skirta šioms trims plokščių rūšims. Atnaujinta 2026-12-02: atlikti pirmieji bandymai su UNO R3 ir rele, pamokų medžiaga sukelta į `pamokos/`.

## Įvertinimai

- [R1 – turima įranga](R1-turima-iranga.md): dvi Mega plokštės (P1 mėlyna, P2 juoda su ESP8266) ir UNO R3 rinkinys.
- [R2 – šildymo sistemos valdiklio analizė](R2-sildymo-valdiklio-analize.md): ATmega2560 + ESP8266 projektas iš `starting_with/kateline/`.

## Mini projektų idėjos

- [Akvariumo LED – 4 pasiūlymai](akvariumo-led-pasiulymai.md): sklandus įsijungimas ir išsijungimas; du minimalūs ir du mokymuisi skirti variantai.
- [Akvariumo LED – tikrai minimalūs T variantai](akvariumo-led-T-variantai.md): 10 variantų su spalvomis ir mikrovaldiklių šeimų (Arduino/AVR, ESP, RP2040) paaiškinimas.

## Pamokos ir pratybos (`pamokos/`)

- [Pagalbinė atmintinė (Helper Wiki)](pamokos/helper_wiki.md): Arduino išvadai, `K1` detalių kojelės, maketinė plokštė ir saugumas.
- [Pratybos be WiFi](pamokos/lestplay.md): 10 nedidelių pratimų su UNO arba Mega ir rinkinio dalimis, nuo mirksinčio LED iki mini akvariumo modelio su sklandžiu įsižiebimu.
- [Pratybos: įsijungė, pajudėjo, pasigirdo](pamokos/pratybos-judesys-garsas.md): praktiniai pratimai su `K1` rinkiniu (relė, SG90 servo, HC-SR04 ultragarsinis jutiklis, zumeris).
- [Web Serial relės / Serial valdymas](pamokos/relay-web-control.html): Chrome Web Serial API sąsaja Arduino valdymui per USB.
- [2 pamoka: WiFi valdymas ir jutikliai](pamokos/pamoka-2-wifi-ir-jutikliai.md): WiFi relės valdymo su `P2` (`Mega + ESP8266`) ir jutiklių / servo pratimų planas.

Pradinė medžiaga (nuotraukos, nuoroda, DI atsakymai) yra aplanke `starting_with/`.
