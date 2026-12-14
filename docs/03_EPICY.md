# 03 · Epicy

Epic je veľký celok práce, ktorý prináša používateľovi samostatnú hodnotu. Delí sa na user stories v [04](04_USER_STORIES.md); pravidlá (P-xx) sú v [02, časť 7](02_SPECIFIKACIA.md#7-pravidlá-aplikácie).

## Mapa závislostí

```mermaid
graph LR
    E1[E1 Osobný slovník] --> E2[E2 Zachytenie a Inbox]
    E1 --> E3[E3 Prehliadanie]
    E1 --> E5[E5 Nastavenia]
    E1 --> E6["E6 Offline, export a import"]
    E1 --> E4[E4 Precvičovanie a Leitner]
    E5 --> E4
    E2 --> E9[E9 LLM most]
    E1 --> E10[E10 Synchronizácia]
    E6 --> E10
    E2 -.-> E7[E7 UX a spoľahlivosť]
    E3 -.-> E7
    E4 -.-> E7
    E7 -.-> E8[E8 Zverejnenie a dokumentácia]
```

Plná šípka znamená, že epic na predchádzajúcom priamo stavia; prerušovaná, že sa dolaďuje nad hotovými časťami.

## Prehľad

| Epic | Priorita | Fáza | Stories | Po odovzdaní | Veľkosť |
| --- | --- | --- | --- | --- | --- |
| **E1** Osobný slovník | Must | 2 | US-1.1 – 1.6 | – | M |
| **E2** Zachytenie a Inbox | Must | 3 | US-2.1 – 2.8 | US-2.5, 2.7, 2.8 | L |
| **E3** Prehliadanie a vyhľadávanie | Must | 4 | US-3.1 – 3.5 | US-3.5 | M |
| **E4** Precvičovanie a Leitner | Must | 5 | US-4.1 – 4.11 | US-4.4 | L |
| **E5** Nastavenia a moje jazyky | Must | 1 | US-5.1 – 5.3 | US-5.2, 5.3 | S |
| **E6** Offline, export a import | Must | 3, 6 a 8 | US-6.1 – 6.4 | – | M |
| **E7** UX a spoľahlivosť | Must | 8 | US-7.1 – 7.3 | – | M |
| **E8** Zverejnenie a dokumentácia | Must | 0, 1 a 8 | US-8.1 – 8.3 | – | S |
| **E9** LLM most | Must | 7 | US-9.1 – 9.3 | US-9.3 | M |
| **E10** Synchronizácia | Must | 1 (príprava dát) a 6 | US-10.1 – 10.2 | – | M |

Epic je Must, ak má aspoň jednu story s prioritou Must; *Po odovzdaní* sú stories verzie 1. Veľkosť je relatívny odhad (**S**, **M**, **L**). Fázy a dni sú v [06, časť 11](06_TECHNICKY_NAVRH.md#11-poradie-implementácie).

## E1 · Osobný slovník

> Všetky moje slová na jednom mieste, prepojené medzi jazykmi.

- **Obsahuje:** kartu s ľubovoľným počtom jazykových verzií a tvarov (*りんご / ringo*), členy v DE a ES (P-03), tagy a poznámku, vlastné jazyky, úpravu a zmazanie s možnosťou vrátiť, upozornenie na duplicitu (P-04).
- **Hotovo, keď:** karta s 3 jazykmi a 2 tagmi prežije reštart prehliadača a rovnaké slovo v rovnakom jazyku appka rozpozná.
- **Závisí od:** nič · **Stories:** US-1.1 – 1.6

## E2 · Zachytenie a Inbox

> Slovo sa zachytí presne v momente, keď ho stretnem, aj keď práve nie som v appke.

- **Obsahuje:** tlačidlo **+** s oknom odspodu, viac slov za sebou, počet a spracovanie Inboxu po jednom, **Zdieľať → Môj slovník** na Androide; vo verzii 1 ikonu **Nové slovo** a pravé tlačidlo v prehliadači na PC. Funguje ako e-mailová schránka: najprv zachytiť, spracovať neskôr.
- **Hotovo, keď:** stačí 1 ťuknutie na **+**, slovo a Enter (NF-01), z inej appky na Androide 2 ťuknutia a spracovaná karta prejde z Inboxu do slovníka.
- **Závisí od:** E1 · **Stories:** US-2.1 – 2.8

## E3 · Prehliadanie a vyhľadávanie

> Rýchlo nájdem, čo už viem, a vidím význam bez otvárania karty.

- **Obsahuje:** zoznam s prekladmi a počtom naučených, hľadanie naprieč jazykmi bez ohľadu na diakritiku, filtre jazyk a tag, detail s Leitnerovým priečinkom a históriou; vo verzii 1 zakrývanie prekladov.
- **Hotovo, keď:** hľadanie v ľubovoľnom jazyku nájde kartu do 1 sekundy aj pri 5 000 kartách (NF-02).
- **Závisí od:** E1 · **Stories:** US-3.1 – 3.5

## E4 · Precvičovanie a Leitner

> Zo zoznamu slov sa stáva aktívna slovná zásoba a každý deň viem, čo zopakovať.

- **Obsahuje:** „Dnes na zopakovanie“ a štart jedným ťuknutím, Leitnerov systém (P-11), klasický režim aj Multilanguage Thinking (P-07), odpovede písaním alebo kartičkami, presné hodnotenie (P-03) s opravou, výsledok kola a históriu pokusov; vo verzii 1 filter kola.
- **Hotovo, keď:** do kola idú len karty podľa P-02 a každá odpoveď sa uloží ako pokus a posunie kartu podľa P-11.
- **Závisí od:** E1, E5 · **Stories:** US-4.1 – 4.11

## E5 · Nastavenia a moje jazyky

> Aplikácia sa prispôsobí jazykom, ktoré sa učím.

- **Obsahuje:** výber a poradie Mojich jazykov zo zabudovaného zoznamu (aj pri prvom spustení) a zoznam členov pri jazyku; vo verzii 1 tmavý režim a správu tagov.
- **Hotovo, keď:** zvolené jazyky sa ponúkajú vo formulári, vo filtroch aj v precvičovaní.
- **Závisí od:** E1 · **Stories:** US-5.1 – 5.3

## E6 · Offline, export a import

> Tvoje slová, tvoje dáta. Vždy dostupné, nikdy na cudzom serveri.

- **Obsahuje:** offline režim, inštaláciu na Windows a Android, trvalé úložisko, export do súboru a import s voľbou **Nahradiť všetko / Zlúčiť** (P-08).
- **Hotovo, keď:** bez siete fungujú všetky funkcie (NF-03) a pokazený súbor sa odmietne bez zmeny dát.
- **Závisí od:** E1 · **Stories:** US-6.1 – 6.4

## E7 · UX a spoľahlivosť

> Aplikácia je rýchlejšia a príjemnejšia ako zošit, inak ju nikto nebude používať.

- **Obsahuje:** prázdne stavy s radou, chyby bez pádu, ovládanie palcom na mobile, na PC bočný panel, stredný stĺpec a klávesové skratky, tlačidlo Späť na Androide.
- **Hotovo, keď:** traja ľudia, ktorí appku nepoznajú, bez pomoci pridajú, spracujú a precvičia slovo (NF-05).
- **Závisí od:** E2, E3, E4 · **Stories:** US-7.1 – 7.3

## E8 · Zverejnenie a dokumentácia

> Projekt sa dá ukázať, vysvetliť a obhájiť.

- **Obsahuje:** dokumentáciu 01–06, README a CLAUDE.md, chýbajúce wireframy ([05, časť 9](05_UI_A_OBRAZOVKY.md#9-chýbajúce-wireframy)), repozitár na GitHube, verejnú adresu (GitHub Pages) od prvého dňa, režim vývojára s ukážkovými dátami a posunom dňa.
- **Hotovo, keď:** appka beží na verejnej adrese a na obhajobe sa dá ukázať Leitner bez čakania.
- **Závisí od:** E1 · **Stories:** US-8.1 – 8.3

## E9 · LLM most

> Celý Inbox spracujem naraz cez svoje LLM, bez API a bez kopírovania slova po slove.

- **Obsahuje:** **Kopírovať pre LLM** (zadanie a slová s číslami, [02, časť 8](02_SPECIFIKACIA.md#8-formát-llm-mostu)) a **Vložiť z LLM** s náhľadom, opravou v texte a potvrdením; vo verzii 1 hromadné pridanie nových slov.
- **Hotovo, keď:** 20 slov z Inboxu sa dá spracovať vrátane kontroly do 5 minút a nič sa neuloží bez potvrdenia (P-13).
- **Závisí od:** E1, E2 · **Stories:** US-9.1 – 9.3

## E10 · Synchronizácia

> Na PC aj na mobile mám ten istý slovník, bez servera.

- **Obsahuje:** dáta pripravené na synchronizáciu od fázy 1 (odvodené ID, čas zmeny, označenie zmazania), ručnú synchronizáciu cez súbor so zlúčením (P-12), súhrn zmien a ponuku poslať zlúčený súbor späť.
- **Hotovo, keď:** zmeny z oboch zariadení sú po synchronizácii na oboch a nič sa nestratí ani nezdvojí (scenár D v 02).
- **Závisí od:** E1, E6 · **Stories:** US-10.1 – 10.2
