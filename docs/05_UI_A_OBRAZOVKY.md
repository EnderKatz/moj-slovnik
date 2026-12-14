# 05 · UI a obrazovky

Aplikácia sa bude používať, len ak je rýchlejšia ako zošit, preto má UI rovnakú váhu ako funkcie. Tento dokument popisuje princípy, navigáciu, obrazovky a hlavné toky pre **Android a Windows**. Wireframy ukazujú rozsah **na odovzdanie**; čo pribudne vo verzii 1, je uvedené pri obrazovke. Ako sa appka správa (napr. ako hodnotí odpoveď), určujú len pravidlá v [02, časť 7](02_SPECIFIKACIA.md#7-pravidlá-aplikácie).

## 1. Princípy

1. **Zachytenie jedným ťuknutím.** Ťuknutie na **+**, slovo a Enter; z inej appky na Androide 2 ťuknutia (NF-01).
2. **Najviac 2 ťuknutia.** Pridať, hľadať, precvičiť a Inbox sú z hlavnej obrazovky na 1 až 2 ťuknutia (NF-05).
3. **Palec dole.** Dôležité ovládanie je v spodnej časti obrazovky.
4. **Jedna obrazovka, jedna úloha.** Zobrazujú sa len vyplnené jazyky, zvyšok je pod „Viac“.
5. **Žiadne čakanie.** Dáta sú v zariadení, pri bežnej práci sa nič nenačítava.
6. **Okamžitá spätná väzba.** Každá akcia má viditeľnú odozvu (hláška, farba, animácia).
7. **Dá sa to vrátiť.** Zmazanie a uloženie ponúknu na 5 sekúnd **Späť**.
8. **Jazyk = skratka + farba.** Každý jazyk má v celej appke rovnakú skratku (DE, LAT…) a farbu. Emoji vlajky sa nepoužívajú, Windows ich nezobrazí.
9. **Dve zariadenia, dve roly.** PC je pracovisko (Inbox, LLM most, písanie na klávesnici), mobil je do vrecka (zachytenie, krátke kolo, kartičky).

## 2. Navigácia

| | Mobil (Android) | Počítač (Windows) |
| --- | --- | --- |
| Hlavné menu | spodná lišta so 4 záložkami | bočný panel vľavo |
| Záložky | Slovník · Inbox (počet) · Precvičiť · Nastavenia | rovnaké |
| Pridanie slova | tlačidlo **+** vpravo dole | tlačidlo **+ Nové slovo** v bočnom paneli + skratka **N** |
| Späť | systémové gesto / tlačidlo Späť a šípka ← hore | šípka späť v okne appky, Esc |
| Zachytenie mimo appky | **Zdieľať → Môj slovník**; vo verzii 1 aj ikona **Nové slovo** na ploche | vo verzii 1: pravé tlačidlo v Edge/Chrome → **Pridať do Inboxu** a **Nové slovo** na ikone v paneli úloh |
| Dnes na zopakovanie | počet na záložke Precvičiť | počet v bočnom paneli |
| Šírka obsahu | celá obrazovka | jeden stredný stĺpec s obmedzenou šírkou; zoznam a detail vedľa seba vo verzii 1 |

Na mobile je **+** na obrazovkách Slovník, Inbox a Nastavenia, v precvičovaní nie je, aby nerušilo.

**Tlačidlo Späť na Androide** zavrie otvorené okno (Quick Add, výber), vráti na predchádzajúcu obrazovku a uprostred precvičovania sa najprv opýta „Ukončiť kolo?“. Nesmie nečakane zavrieť celú aplikáciu.

## 3. Obrazovky

| Obrazovka | Na čo slúži | Wireframe |
| --- | --- | --- |
| **Slovník** | prehľad, hľadanie a filtre | 4.1 |
| **Quick Add** | zachytenie slova | 4.2 |
| **Inbox** | slová na spracovanie, LLM most | 4.3 |
| **Spracovanie slova** | doplnenie jazyka, prekladov a tagov | 4.4 |
| **Detail karty** | všetko o slove vrátane Leitnera | 4.5 |
| **Precvičiť: štart, otázka, vyhodnotenie, výsledok** | kolo písaním | 4.6 – 4.9 |
| **Nastavenia** | jazyky, synchronizácia a záloha | 4.10 |
| **Počítač** | pracovisko s bočným panelom | 4.11, 4.13 |
| **Precvičiť: kartička** | rýchle opakovanie bez písania | 4.12 |
| **Vložiť z LLM: náhľad** | kontrola pred uložením | 4.13 |
| **Synchronizácia**, **Prvé spustenie** | prenos medzi zariadeniami, úvod | chýba (časť 9) |

## 4. Wireframy

Wireframy ukazujú rozloženie a obsah, nie finálny grafický dizajn. Sú kreslené pre **Android** v Material Design 3; na PC je ten istý obsah v bočnom paneli a strednom stĺpci (4.13), jedine 4.11 ukazuje cieľ verzie 1. Na všetkých obrazovkách je ten istý ukážkový slovník (*jablko*, *Ferrum*, *Schadenfreude*…), aby na seba nadväzovali. Súbory sú v priečinku [`wireframes/`](wireframes/).

### 4.1 Slovník (domov)

Vyhľadávanie, filtre a zoznam kariet. Rad filtrov (Všetky, Moje jazyky, **# tag**) sa posúva do strany. Pod názvom karty (P-05) sú preklady (*apple · der Apfel · la manzana*), vpravo skratky jazykov. V hlavičke je počet slov a naučených. Zoradiť sa dá od najnovších alebo abecedne. Prepínač **Zakryť preklady** pribudne vo verzii 1 (US-3.5).

<img src="wireframes/android/01_slovnik.svg" width="360" alt="Slovník (domov)">

### 4.2 Quick Add

Po ťuknutí na **+** sa odspodu vysunie okno s jedným poľom. Enter uloží slovo do Inboxu, pole sa vyprázdni a okno ostane otvorené; vpravo hore je počet slov v dávke. Ak slovo už mám, appka ponúkne **Otvoriť existujúce** alebo **Uložiť ako novú kartu** (P-04). Odkaz **Vyplniť hneď** pribudne vo verzii 1 (US-2.5).

<img src="wireframes/android/02_quick_add.svg" width="360" alt="Quick Add">

### 4.3 Inbox

Nespracované slová od najstaršieho, pri každom je vidieť, čo mu chýba: *bez jazyka* alebo *chýba preklad* (P-01). Do slovníka prejde, až keď má dve jazykové verzie. Spracovať sa dajú po jednom alebo hromadne cez LLM most (**Kopírovať pre LLM**, **Vložiť z LLM**, náhľad v 4.13). Potiahnutím doľava sa slovo zmaže.

<img src="wireframes/android/03_inbox.svg" width="360" alt="Inbox">

### 4.4 Spracovanie slova

Zvolím jazyk zapísaného slova, ťuknutím na čip pridám preklady a doplním tagy; pod **Viac** je poznámka a ďalšie tvary. **Uložiť a ďalšie →** otvorí ďalšie slovo z Inboxu. Karta s jedinou verziou ostane v Inboxe so stavom *chýba preklad*.

<img src="wireframes/android/04_spracovanie.svg" width="360" alt="Spracovanie slova">

### 4.5 Detail karty

Všetky verzie aj s ďalšími tvarmi (*りんご / ringo*), tagy, poznámka a prehľad precvičovania: úspešnosť, Leitnerov priečinok, kedy je karta znova na rade, počet pokusov a farebný záznam posledných odpovedí. Prepínač **Zakryť preklady** pribudne vo verzii 1 (US-3.5).

<img src="wireframes/android/05_detail.svg" width="360" alt="Detail karty">

### 4.6 Precvičiť: štart

Hore je počet kariet **Dnes na zopakovanie**. V klasickom režime zvolím smer (napr. SK → DE); v Multilanguage Thinking appka smer vyberá pri každej otázke sama (P-07). Režim, smer, spôsob odpovede a počet otázok sa pamätajú, takže väčšinou stačí **Začať**. Keď je na dnes hotovo, appka ponúkne **Precvičiť aj tak**. Filter jazykov a tagov pribudne vo verzii 1 (US-4.4).

<img src="wireframes/android/06_precvicit_start.svg" width="360" alt="Precvičiť: štart">

### 4.7 Precvičovanie: otázka

Ukážka z Multilanguage Thinking: slovo v jednom jazyku, odpoveď v inom; cieľový jazyk je uvedený skratkou aj názvom a člen je súčasť slova (*la manzana*). Pole je aktívne hneď, Enter odpoveď potvrdí a **Neviem** je vždy po ruke.

<img src="wireframes/android/07_otazka.svg" width="360" alt="Precvičovanie: otázka">

### 4.8 Precvičovanie: vyhodnotenie

Výsledok podľa P-03, tu nesprávne pre preklep (*der Apfell*): moja a správna odpoveď so zvýrazneným rozdielom, dôvod a všetky verzie. Pri inom platnom preklade ťuknem **Počítať ako správne**; pokus sa označí ako opravený (P-11). Iné ručné hodnotenie appka nemá.

<img src="wireframes/android/08_vyhodnotenie.svg" width="360" alt="Precvičovanie: vyhodnotenie">

### 4.9 Výsledok kola

Úspešnosť (upozornenie sa počíta ako správne), počty odpovedí podľa výsledku, koľko kariet sa v Leitnerovi posunulo vyššie a koľko sa vrátilo do priečinka 1 a všetky slová na zopakovanie so správnym zápisom.

<img src="wireframes/android/09_vysledok.svg" width="360" alt="Výsledok kola">

### 4.10 Nastavenia

- **Moje jazyky:** poradie šípkami hore a dole (prvý jazyk určuje názov karty, P-05), pri jazyku zoznam členov. **Pridať jazyk** otvorí zabudovaný zoznam s vyhľadávaním aj vytvorenie vlastného jazyka (kód, názov, farba, členy).
- **Synchronizácia a záloha:** **Odoslať zmeny** a **Exportovať** s časom posledného použitia, **Importovať** (Zlúčiť alebo Nahradiť všetko).
- **Appka:** návod na inštaláciu pre aktuálny prehliadač.
- **Režim vývojára:** päť ťuknutí na spodný riadok zobrazí skrytú časť s ukážkovými dátami a posunom dňa (US-8.3).

Vzhľad (tmavý režim) a správa tagov pribudnú vo verzii 1 (US-5.2, US-5.3).

<img src="wireframes/android/10_nastavenia.svg" width="360" alt="Nastavenia">

### 4.11 Počítač (cieľ verzie 1)

Bočný panel s **+ Nové slovo** (skratka **N**) a počtami pre Inbox a Dnes na zopakovanie, vedľa zoznam a detail vybranej karty. Pri odovzdaní je obsah v jednom strednom stĺpci ako v 4.13 a detail sa otvára namiesto zoznamu.

![Počítač: zoznam a detail vedľa seba](wireframes/11_pocitac.svg)

### 4.12 Precvičovanie: kartička

Kartička ukáže slovo a cieľový jazyk, ťuknutím (na PC medzerníkom) sa otočí a ukáže odpoveď so všetkými verziami. Hodnotím sa sám tlačidlami **Vedel som** / **Nevedel som**; do priečinka 5 vedie len presná písaná odpoveď (P-11).

<img src="wireframes/android/12_karticka.svg" width="360" alt="Precvičovanie: kartička">

### 4.13 Vložiť z LLM: náhľad (počítač)

Rozloženie pri odovzdaní: bočný panel a stredný stĺpec. Hore je odpoveď z LLM v upraviteľnom poli, pod ňou náhľad kariet, ktorý sa po každej úprave prepočíta (US-9.2). Riadok sa priradí k slovu z Inboxu podľa čísla `[n]`; zrušením zaškrtnutia sa karta vynechá. Nečitateľný riadok je červený aj s dôvodom a opravuje sa priamo v texte. Duplicity a tvary bez člena (tu DE *Apfel*) sú žlté upozornenia (P-13). Slovo z chybného riadku ostane v Inboxe. Na mobile je obrazovka rovnaká, len užšia.

![Vložiť z LLM: náhľad na počítači](wireframes/13_llm_nahlad_pc.svg)

## 5. Hlavné toky

### Zachyť → spracuj → precvič

```mermaid
flowchart LR
    A([Stretnem slovo]) --> B{Kde som?}
    B -->|v appke| C["Ťuknem na + a napíšem slovo"]
    B -->|iná appka na Androide| C2["Zdieľať → Môj slovník"]
    B -->|"web na PC (verzia 1)"| C3["Pravé tlačidlo → Pridať do Inboxu"]
    C --> D{Už ho mám?}
    D -->|nie| F[(Inbox)]
    D -->|áno| E{Otvoriť existujúce?}
    E -->|áno| O([Upravím existujúcu kartu])
    E -->|"nie, iný význam"| F
    C2 --> S["Uloží sa hneď, duplicitu len oznámi hláška"]
    C3 --> S
    S --> F
    F --> G{Ako spracujem?}
    G -->|po jednom| H["Zvolím jazyk, doplním preklady a tagy"]
    G -->|hromadne| L["Kopírovať pre LLM → moje LLM → Vložiť z LLM → náhľad"]
    H --> J{Aspoň 2 jazyky?}
    L --> J
    J -->|"nie, chýba preklad"| F
    J -->|áno| I[(Slovník)]
    I --> K([Precvičovanie od priečinka 1])
```

### Kolo precvičovania

```mermaid
flowchart TD
    S["Precvičiť → Začať"] --> V["Karty na rade dnes (P-11)"]
    V --> Q["Otázka: slovo + cieľový jazyk"]
    Q --> W{Spôsob odpovede}
    W -->|písaním| A["Napíšem odpoveď alebo Neviem"]
    W -->|kartičkou| K2["Otočím kartičku"]
    A --> H{Vyhodnotenie podľa P-03}
    H -->|presná zhoda| OK["✅ Správne"]
    H -->|len diakritika alebo veľké písmeno| UP["🟡 Správne s upozornením"]
    H -->|inak| NO["❌ Nesprávne + rozdiel a dôvod"]
    NO --> FIX{Počítať ako správne?}
    FIX -->|áno| COR["Opravené na správne"]
    FIX -->|nie| P
    K2 --> SAM{Vedel som?}
    SAM -->|áno| VED["Vedel som"]
    SAM -->|nie| NEV["❌ Nevedel som"]
    OK --> P[(Pokus sa uloží, priečinok podľa P-11)]
    UP --> P
    COR --> P
    VED --> P
    NEV --> P
    P --> N{Ďalšia otázka?}
    N -->|áno| Q
    N -->|nie| R["Výsledok kola"]
```

Ako sa ktorý výsledok prejaví v priečinkoch, určuje len pravidlo P-11 v [02](02_SPECIFIKACIA.md#p-11--leitnerov-systém).

### Synchronizácia PC ↔ mobil

```mermaid
flowchart LR
    M1["Mobil: Odoslať zmeny"] --> F1[/"Synchronizačný súbor (.txt na Androide, .json na PC)"/]
    F1 -->|"Quick Share, e-mail, USB"| PC["PC: Importovať → Zlúčiť (P-12)"]
    PC --> SUM["Súhrn zmien a možné duplicity"]
    SUM --> F2[/Zlúčený súbor/]
    F2 -->|Poslať späť| M2["Mobil: Importovať → Zlúčiť"]
    M2 --> DONE([Rovnaký slovník na oboch zariadeniach])
```

## 6. Spätná väzba a stavy

| Situácia | Čo používateľ uvidí |
| --- | --- |
| Slovo uložené cez Quick Add | hláška „*Ferrum* uložené do Inboxu · Späť“ |
| Duplicita pri ručnom pridaní (P-04) | okno „*der Apfel* už máš“ · **Otvoriť existujúce** · **Uložiť ako novú kartu** |
| Slovo uložené cez Zdieľať | hláška „*Ferrum* uložené do Inboxu · Upraviť · Späť“ |
| Zdieľané slovo už mám (P-04) | slovo je uložené, hláška len oznámi „Už máš: *der Apfel* · Otvoriť · Zmazať“ |
| Karta zmazaná | hláška „Karta zmazaná · Späť“ na 5 sekúnd |
| ✅ Správne (P-03) | zelená farba, krátka animácia |
| 🟡 Správne s upozornením | žltá farba, „Správne, ale pozor na diakritiku / veľké písmeno“ a správny zápis so zvýraznením |
| ❌ Nesprávne | červená farba, moja a správna odpoveď so zvýrazneným rozdielom a dôvod (napr. „Chýba člen: der Apfel“) |
| Karta v priečinku 4 | v detaile „Na naučenie ju raz napíš presne“ (P-11) |
| Náhľad z LLM | chybné riadky červeno s dôvodom, duplicity a tvary bez člena žlto |
| Po zlúčení | súhrn „+5 nových slov, 3 upravené karty, 12 pokusov“, možné duplicity a **Poslať zlúčený súbor späť** |
| Dlho bez synchronizácie | nenápadná pripomienka po 14 dňoch (P-10) |
| Nová verzia appky | hláška „Je dostupná nová verzia · Obnoviť“, nikdy uprostred kola |
| Zapnutý posun dňa | výrazný pás hore, napr. „Testovací dátum: +7 dní“ |
| Na dnes je všetko zopakované | „Na dnes hotovo. Precvičiť aj tak?“ |
| Málo kariet na precvičovanie | koľko chýba a odkaz do slovníka alebo Inboxu |
| Prázdny slovník | „Zatiaľ nemáš žiadne slová. Ťukni na + a pridaj prvé.“ |
| Prázdny Inbox | „Všetko spracované 🎉“ |
| Hľadanie bez výsledku | „Pridať *hľadaný text* ako nové slovo“ |
| Chyba | čo sa stalo a čo s tým, nikdy biela obrazovka |

Farby ✅ / 🟡 / ❌ sa vždy kombinujú so symbolom a textom, aby ich rozlíšil aj človek, ktorý nerozlišuje farby. Kedy je odpoveď ktorá, určuje len P-03 v [02](02_SPECIFIKACIA.md#p-03--hodnotenie-odpovede).

## 7. Klávesové skratky (počítač)

| Skratka | Akcia |
| --- | --- |
| **N** | nové slovo (Quick Add) |
| **/** | hľadať |
| **Enter** | uložiť / potvrdiť odpoveď / ďalej |
| **Esc** | zavrieť okno |
| **I** | otvoriť Inbox |
| **P** | spustiť precvičovanie |
| **Medzerník** | otočiť kartičku |

Počas písania do poľa reagujú len Enter a Esc.

## 8. Vzhľad

- **Svetlý režim** pri odovzdaní; tmavý a voľba podľa systému vo verzii 1 (US-5.2). Farby sú od začiatku v jednej téme MUI, aby sa tmavý režim dal doplniť bez prerábania obrazoviek.
- **Dizajn:** Material Design 3 na Androide aj na PC, cez tému MUI.
- **Typografia:** jedno bezpätkové písmo s diakritikou a japonskými znakmi; slovo v otázke je veľké a dominantné.
- **Veľkosť ovládacích prvkov** aspoň 48 × 48 dp na Androide a 44 × 44 px na PC a **kontrast** podľa WCAG AA (NF-06); obe kontroluje E2E test.

## 9. Chýbajúce wireframy

Doplnia sa najneskôr pred fázou, do ktorej patria ([06, časť 11](06_TECHNICKY_NAVRH.md#11-poradie-implementácie)):

- [ ] Prvé spustenie: privítanie a výber Mojich jazykov
- [ ] Pridanie vlastného jazyka a úprava členov
- [ ] Prázdne stavy: prázdny slovník, prázdny Inbox, na dnes hotovo, málo kariet
- [ ] Synchronizácia: Odoslať zmeny, Zlúčiť, súhrn zmien, Poslať zlúčený súbor späť
- [ ] Zdieľanie z inej appky na Androide a hláška po uložení (aj pri duplicite)
- [ ] Režim vývojára: ukážkové dáta a posun dňa
- [ ] Precvičovanie, detail karty a formulár na PC v strednom stĺpci
- [ ] Verzia 1: tmavý režim, zakrývanie prekladov, rozšírenie prehliadača na PC
