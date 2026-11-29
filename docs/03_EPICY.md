# 03 · Epicy

Epic je veľký celok práce, ktorý prináša používateľovi samostatnú hodnotu. Každý epic sa ďalej delí na user stories v [04](04_USER_STORIES.md). Pravidlá, na ktoré epicy odkazujú (P-xx), sú v [02, časť 7](02_SPECIFIKACIA.md#7-pravidlá-aplikácie).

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

Plná šípka znamená, že epic na predchádzajúcom priamo stavia. Prerušovaná znamená, že epic sa dolaďuje nad hotovými časťami.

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

Priorita epicu je Must, ak obsahuje aspoň jednu story s prioritou Must. Stĺpec *Po odovzdaní* uvádza stories, ktoré patria až do verzie 1 (Should a Could).

Veľkosť: **S** = malý, **M** = stredný, **L** = veľký (relatívny odhad prácnosti). Fázy a dni sú v [06, časť 11](06_TECHNICKY_NAVRH.md#11-poradie-implementácie).

---

## E1 · Osobný slovník

> Všetky moje slová na jednom mieste, prepojené medzi jazykmi.

**Prínos:** jadro celej aplikácie; bez neho nemá zmysel nič ďalšie.

**Obsahuje:**
- kartu s ľubovoľným počtom jazykových verzií,
- viac správnych tvarov jednej verzie (*りんご / ringo*),
- zápis podstatných mien s členom v nemčine a španielčine (P-03),
- tagy a poznámku,
- vlastné „jazyky“ (latinčina, odborné pojmy),
- úpravu a zmazanie s možnosťou vrátiť,
- upozornenie na duplicitu (P-04).

**Neobsahuje:** automatický preklad, výslovnosť (neskôr).

**Hotovo, keď:**
- karta s 3 jazykmi a 2 tagmi sa dá vytvoriť a po zatvorení prehliadača tam stále je,
- rovnaké slovo v rovnakom jazyku appka rozpozná.

**Závisí od:** nič · **Stories:** US-1.1 – US-1.6

---

## E2 · Zachytenie a Inbox

> Slovo sa zachytí presne v momente, keď ho stretnem, aj keď práve nie som v appke.

**Prínos:** najsilnejšia myšlienka aplikácie. Funguje ako e-mailová schránka alebo ticket systém: najprv zachytiť, spracovať neskôr.

**Obsahuje:**
- plávajúce tlačidlo **+** a okno odspodu s jedným poľom,
- pridávanie viacerých slov za sebou, hlášku s možnosťou **Späť**,
- počet čakajúcich slov na záložke Inbox a spracovanie po jednom,
- **Zdieľať → Môj slovník** na Androide,
- vo verzii 1 ikonu / skratku **Nové slovo** (plocha Androidu, panel úloh Windows),
- vo verzii 1 **pravé tlačidlo → Pridať do Inboxu** v Edge a Chrome na PC (malé vlastné rozšírenie).

**Neobsahuje:** skutočný widget na ploche (vie ho len natívna appka), zachytávanie mimo appky na iPhone.

**Hotovo, keď:**
- od ťuknutia na **+** po uložené slovo prejdú najviac 3 sekundy,
- z inej appky na Androide stačia 2 ťuknutia,
- spracovaná karta zmizne z Inboxu a objaví sa v slovníku.

**Závisí od:** E1 · **Stories:** US-2.1 – US-2.8

---

## E3 · Prehliadanie a vyhľadávanie

> Rýchlo nájdem, čo už viem, a vidím význam bez otvárania karty.

**Prínos:** slovník je užitočný aj ako príručka; zakrývanie prekladov nahrádza učenie zo zošita.

**Obsahuje:**
- zoznam kariet s prekladmi v druhom riadku (najnovšie / abecedne),
- vyhľadávanie naprieč jazykmi bez ohľadu na diakritiku,
- kombinovateľné filtre jazyk + tag,
- detail karty s Leitnerovým priečinkom a históriou,
- vo verzii 1 zakrytie a postupné odkrývanie prekladov.

**Hotovo, keď:** vyhľadanie v ľubovoľnom jazyku nájde kartu do 1 sekundy aj pri 5 000 kartách.

**Závisí od:** E1 · **Stories:** US-3.1 – US-3.5

---

## E4 · Precvičovanie a Leitner

> Zo zoznamu slov sa stáva aktívna slovná zásoba a každý deň viem, čo zopakovať.

**Prínos:** slová si naozaj zapamätám a naučím sa ich písať presne; Multilanguage Thinking vytvára spojenia medzi cudzími jazykmi.

**Obsahuje:**
- „Dnes na zopakovanie“ a spustenie jedným ťuknutím,
- Leitnerov systém s 5 priečinkami (P-11),
- klasický režim (*jablko → DE*) a Multilanguage Thinking (*la manzana → JP*),
- odpovedanie **písaním** (klávesnica, pero) alebo **kartičkami** (otoč a ohodnoť sa),
- presné hodnotenie podľa P-03 vrátane členov, s upozornením na diakritiku a veľké písmená,
- opravu vyhodnotenia a pridanie odpovede ako ďalšieho tvaru,
- výsledok kola s posunmi v Leitnerovi, históriu pokusov; vo verzii 1 filter podľa jazykov a tagov.

**Neobsahuje:** pokročilé algoritmy opakovania (SM-2), otázky s výberom možností, hlasové odpovede, Daily s postavičkami.

**Hotovo, keď:**
- do kola sa dostanú len karty s aspoň dvoma verziami (P-02),
- každá odpoveď je uložená ako pokus a posunie kartu v Leitnerovi podľa P-11.

**Závisí od:** E1, E5 (Moje jazyky) · **Stories:** US-4.1 – US-4.11

---

## E5 · Nastavenia a moje jazyky

> Aplikácia sa prispôsobí jazykom, ktoré sa učím.

**Prínos:** žiadne vyberanie zo stovky jazykov pri každom slove; jazyk má v celej aplikácii rovnakú skratku a farbu.

**Obsahuje:**
- výber a poradie Mojich jazykov zo zabudovaného zoznamu (aj pri prvom spustení), zoznam členov pri jazyku,
- vo verzii 1 svetlý / tmavý / systémový vzhľad,
- vo verzii 1 správu tagov (premenovanie, zlúčenie, zmazanie).

**Hotovo, keď:** zvolené jazyky sa ponúkajú vo formulári, vo filtroch aj v precvičovaní.

**Závisí od:** E1 · **Stories:** US-5.1 – US-5.3

> Poznámka: výber Mojich jazykov (US-5.1) sa implementuje už vo fáze 1 (jadro), lebo na ňom stavia formulár karty.

---

## E6 · Offline, export a import

> Tvoje slová, tvoje dáta. Vždy dostupné, nikdy na cudzom serveri.

**Prínos:** súkromie, okamžitá odozva a poistka proti strate dát.

**Obsahuje:**
- lokálne úložisko a offline režim,
- inštaláciu na Windows (Edge, Chrome) a Android (Chrome),
- žiadosť o trvalé úložisko,
- export celého slovníka do súboru JSON,
- import s overením a voľbou **Nahradiť všetko / Zlúčiť** (P-08).

**Neobsahuje:** šifrovanie, PIN, biometriu, iPhone.

**Hotovo, keď:**
- v režime lietadlo fungujú všetky funkcie verzie 1,
- pokazený súbor sa odmietne a dáta ostanú nezmenené.

**Závisí od:** E1 · **Stories:** US-6.1 – US-6.4

---

## E7 · UX a spoľahlivosť

> Aplikácia je rýchlejšia a príjemnejšia ako zošit, inak ju nikto nebude používať.

**Prínos:** dôveryhodný a dokončený dojem; používateľ sa nikdy nestratí ani nepríde o prácu.

**Obsahuje:**
- prázdne stavy s radou, čo urobiť,
- zrozumiteľné chyby a záchrannú obrazovku namiesto pádu,
- ovládanie palcom na mobile; na PC bočný panel, obsah v strednom stĺpci a klávesové skratky,
- správne fungujúce tlačidlo Späť na Androide a vzhľad podľa Material Design 3,
- ikonu a úvodnú obrazovku.

**Hotovo, keď:** nový používateľ zvládne pridať, spracovať a precvičiť slovo bez návodu.

**Závisí od:** E2, E3, E4 · **Stories:** US-7.1 – US-7.3

---

## E8 · Zverejnenie a dokumentácia

> Projekt sa dá ukázať, vysvetliť a obhájiť.

**Obsahuje:**
- dokumentáciu 01–06, README a CLAUDE.md,
- wireframy (aj tie, ktoré ešte chýbajú, zoznam je v [05, časť 9](05_UI_A_OBRAZOVKY.md#9-chýbajúce-wireframy)),
- technický návrh ([06](06_TECHNICKY_NAVRH.md)) a pokyny pre AI ([CLAUDE.md](../CLAUDE.md)) pred začatím vývoja,
- repozitár na GitHube,
- zverejnenie aplikácie na verejnej adrese (GitHub Pages) hneď prvý deň,
- režim vývojára s ukážkovými dátami a posunom dňa na testy a obhajobu.

**Neobsahuje:** App Store; Google Play len možno neskôr (TWA).

**Závisí od:** E1 (ukážkové dáta) · **Stories:** US-8.1 – US-8.3

---

## E9 · LLM most

> Celý Inbox spracujem naraz cez svoje LLM, bez API a bez kopírovania slova po slove.

**Prínos:** odstraňuje najväčšiu brzdu (zisťovanie prekladov do viacerých jazykov), takže sa Inbox nezmení na cintorín slov.

**Obsahuje:**
- **Kopírovať pre LLM**: zadanie s Mojimi jazykmi a pravidlami + slová s číslami ([02, časť 8](02_SPECIFIKACIA.md#8-formát-llm-mostu)),
- **Vložiť z LLM**: načítanie odpovede, náhľad, oprava priamo v texte a potvrdenie pred uložením,
- hromadné pridanie nového zoznamu slov tým istým formátom (napr. z odfotenej strany učebnice).

**Neobsahuje:** volanie AI cez API (možno neskôr, len s vlastným kľúčom používateľa, P-14).

**Hotovo, keď:** 20 slov z Inboxu sa dá spracovať vrátane kontroly do 5 minút a nič sa neuloží bez potvrdenia (P-13).

**Závisí od:** E1, E2 · **Stories:** US-9.1 – US-9.3

---

## E10 · Synchronizácia

> Na PC aj na mobile mám ten istý slovník, bez servera.

**Prínos:** PC môže byť pracovisko a mobil vrecková verzia; slovo zachytené na mobile počká na spracovanie na PC a výsledky precvičovania z mobilu sa nestratia.

**Obsahuje:**
- dáta pripravené na synchronizáciu od prvého dňa: odvodené ID jazykov, tagov a verzií, čas zmeny, označenie zmazania (fáza 1),
- ručnú synchronizáciu cez súbor (Quick Share, e-mail, USB…) so zlúčením podľa P-12,
- súhrn zmien po zlúčení a ponuku poslať zlúčený súbor späť.

**Neobsahuje:** automatickú synchronizáciu cez Google Drive (možno neskôr, skôr pre iných používateľov), vlastný server.

**Hotovo, keď:** zmeny z oboch zariadení sú po synchronizácii na oboch a nič sa nestratí ani nezdvojí (scenár D v 02).

**Závisí od:** E1, E6 · **Stories:** US-10.1 – US-10.2
