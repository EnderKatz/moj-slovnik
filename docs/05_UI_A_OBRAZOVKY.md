# 05 · UI a obrazovky

Aplikácia sa bude používať, len ak je rýchlejšia ako zošit. Preto má UI v tomto projekte rovnakú váhu ako funkcie. Tento dokument popisuje princípy, navigáciu, obrazovky a hlavné toky. Appka sa robí pre **Android a Windows**. Wireframy v časti 4 ukazujú rozsah **na odovzdanie**; čo pribudne vo verzii 1, je uvedené pri obrazovke. Wireframy, ktoré ešte chýbajú, sú v časti 9. Ako sa appka správa (napr. ako hodnotí odpoveď), určujú pravidlá v [02, časť 7](02_SPECIFIKACIA.md#7-pravidlá-aplikácie); tu je len to, ako to vyzerá.

## 1. Princípy

1. **Zachytenie do 3 sekúnd.** Pridanie slova nesmie byť pomalšie ako zápis do zošita, a to ani z inej appky (Zdieľať na Androide; pravé tlačidlo na PC vo verzii 1).
2. **Najviac 2 ťuknutia.** Pridať, hľadať, precvičiť a Inbox sú dostupné z hlavnej obrazovky na 1 až 2 ťuknutia.
3. **Palec dole.** Dôležité ovládanie je v spodnej časti obrazovky, kam dosiahne palec.
4. **Jedna obrazovka, jedna úloha.** Žiadne preplnené formuláre; zobrazujú sa len vyplnené jazyky, zvyšok je pod „Viac“.
5. **Žiadne čakanie.** Dáta sú v zariadení, takže pri bežnej práci sa nič nenačítava.
6. **Okamžitá spätná väzba.** Každá akcia má viditeľnú odozvu (hláška, farba, animácia).
7. **Dá sa to vrátiť.** Zmazanie a uloženie ponúknu na pár sekúnd **Späť**.
8. **Jazyk = skratka + farba.** Každý jazyk má v celej appke rovnakú skratku (DE, LAT…) a farbu. Emoji vlajky sa nepoužívajú, lebo Windows ich nezobrazí.
9. **Dve zariadenia, dve roly.** PC je pracovisko (spracovanie Inboxu, LLM most, písanie na klávesnici), mobil je do vrecka (zachytenie, krátke kolo, kartičky). Každé rozloženie je navrhnuté pre svoju rolu.

## 2. Navigácia

| | Mobil (Android) | Počítač (Windows) |
| --- | --- | --- |
| Hlavné menu | spodná lišta so 4 záložkami | bočný panel vľavo |
| Záložky | Slovník · Inbox (počet) · Precvičiť · Nastavenia | rovnaké |
| Pridanie slova | tlačidlo **+** vpravo dole | tlačidlo **+ Nové slovo** v bočnom paneli + skratka **N** |
| Späť | systémové gesto / tlačidlo Späť a šípka ← hore | šípka späť v okne appky, Esc |
| Zachytenie mimo appky | **Zdieľať → Môj slovník**; vo verzii 1 aj ikona **Nové slovo** na ploche | vo verzii 1: pravé tlačidlo v Edge/Chrome → **Pridať do Inboxu** a **Nové slovo** pravým tlačidlom na ikone v paneli úloh |
| Dnes na zopakovanie | počet na záložke Precvičiť | počet v bočnom paneli pri Precvičiť |
| Šírka obsahu | celá obrazovka | obsah v jednom strednom stĺpci s obmedzenou šírkou; zoznam a detail vedľa seba vo verzii 1 |

Na mobile je tlačidlo **+** na obrazovkách Slovník, Inbox a Nastavenia. V precvičovaní nie je, aby nerušilo. Na počítači je pridanie slova stále viditeľné v bočnom paneli.

**Tlačidlo Späť na Androide** musí fungovať tak, ako ho ľudia poznajú: zavrie otvorené okno (Quick Add, výber), vráti na predchádzajúcu obrazovku a uprostred precvičovania sa najprv opýta „Ukončiť kolo?“. Nesmie nečakane zavrieť celú aplikáciu.

## 3. Obrazovky

| Obrazovka | Na čo slúži | Hlavné prvky | Wireframe |
| --- | --- | --- | --- |
| **Slovník** | prehľad a hľadanie | vyhľadávanie, filtre (jazyk, tag), zoradenie, počet slov a naučených, zoznam kariet s prekladmi, **+** | 4.1 |
| **Quick Add** | zachytenie slova | okno odspodu, jedno pole, Uložiť, počet slov v dávke | 4.2 |
| **Inbox** | spracovanie | slová od najstaršieho s tým, čo im chýba, **Kopírovať pre LLM**, **Vložiť z LLM** | 4.3 |
| **Spracovanie slova** | doplnenie karty z Inboxu | jazyk slova, preklady, tagy, Viac (poznámka, ďalšie tvary), **Uložiť a ďalšie →** | 4.4 |
| **Karta: detail a úprava** | všetko o slove | verzie s tvarmi, tagy, poznámka, dátum pridania, Leitnerov priečinok, ďalšie opakovanie, história | 4.5 |
| **Precvičiť: štart** | spustenie kola | **Dnes na zopakovanie**, režim (Klasický so smerom / Multilanguage), spôsob odpovede, počet otázok, veľké **Začať** | 4.6 |
| **Precvičiť: otázka** | samotné učenie | slovo, cieľový jazyk, pole na odpoveď, **Neviem** | 4.7 |
| **Precvičiť: vyhodnotenie** | spätná väzba | výsledok podľa P-03, rozdiel a dôvod, všetky verzie, **Počítať ako správne**, **Ďalej** | 4.8 |
| **Precvičiť: výsledok** | zhrnutie | úspešnosť, počty, posuny v Leitnerovi, slová na zopakovanie, **Zopakovať chybné**, **Nové kolo** | 4.9 |
| **Nastavenia** | jazyky a dáta | Moje jazyky (poradie, členy), vlastný jazyk, synchronizácia a záloha s časmi, návod na inštaláciu, skrytý režim vývojára | 4.10 |
| **Počítač** | pracovisko | bočný panel, stredný stĺpec, klávesové skratky | 4.11, 4.13 |
| **Precvičiť: kartička** | rýchle opakovanie | slovo, otočenie, **Vedel som** / **Nevedel som** | 4.12 |
| **Vložiť z LLM: náhľad** | kontrola pred uložením | upraviteľný text odpovede, náhľad kariet, chyby, duplicity, chýbajúce členy, **Uložiť** | 4.13 |
| **Synchronizácia** | prenos medzi PC a mobilom | **Odoslať zmeny**, **Importovať → Zlúčiť**, súhrn zmien, **Poslať zlúčený súbor späť** | chýba (časť 9) |
| **Prvé spustenie** | úvod | krátke privítanie, výber Mojich jazykov | chýba (časť 9) |

## 4. Wireframy

Wireframy ukazujú rozloženie a obsah obrazoviek, nie finálny grafický dizajn (farby a písmo sa môžu zmeniť). Zodpovedajú rozsahu na odovzdanie; jediná výnimka je počítač v 4.11, ktorý ukazuje cieľ verzie 1. Na všetkých obrazovkách je ten istý ukážkový slovník (*jablko*, *Ferrum*, *Schadenfreude*…), aby na seba nadväzovali. Súbory sú v priečinku [`wireframes/`](wireframes/): [`android/`](wireframes/android/), [`iphone/`](wireframes/iphone/), `11_pocitac.svg` a `13_llm_nahlad_pc.svg`.

### 4.0 Android a iPhone

Appka sa robí pre **Android a Windows** v jednom dizajne (Material Design 3). Wireframy pre **iPhone** sú na neskôr (verzia 2). Keď príde, rozhodne sa, či sa tieto detaily prispôsobia iOS, alebo ostane Material (otázka Q6 v [02](02_SPECIFIKACIA.md#10-otvorené-otázky)):

| Prvok | Android (Material Design 3) | iPhone (iOS) |
| --- | --- | --- |
| Späť | šípka ← v hornej lište + systémové gesto / tlačidlo Späť | „‹ Inbox“ vľavo hore + potiahnutie od ľavého okraja |
| Tlačidlo + | zaoblený štvorec (FAB) | kruh |
| Spodná navigácia | aktívna záložka má podfarbený „pill“ za ikonou | aktívna záložka má farebnú ikonu a text |
| Prepínače | Material switch s ikonou ✓ | iOS switch |
| Výber možností | segmentové tlačidlá s ✓ | segmentový ovládač |
| Textové pole | ohraničené pole (outlined) | vyplnené pole |
| Klávesnica | Gboard (návrhy slov, tlačidlo → ) | iOS klávesnica |
| Inštalácia | Chrome ponúkne **Inštalovať aplikáciu**, appka je medzi ostatnými appkami | Safari → **Zdieľať → Pridať na plochu** |

Pri každej obrazovke je vľavo Android a vpravo iPhone (na neskôr).

### 4.1 Slovník (domov)

Hlavná obrazovka: vyhľadávanie, filtre a zoznam kariet. Rad filtrov (Všetky, Moje jazyky, **# tag**) sa posúva do strany. Pod názvom karty (P-05) sú preklady, napr. *apple · der Apfel · la manzana*, vpravo skratky jazykov. V hlavičke je počet slov a koľko z nich je naučených. Zoradiť sa dá od najnovších alebo abecedne. Tlačidlo **+** je vpravo dole v dosahu palca. Prepínač **Zakryť preklady** pribudne vo verzii 1 (US-3.5).

<table>
<tr><th>Android</th><th>iPhone (neskôr)</th></tr>
<tr>
<td><img src="wireframes/android/01_slovnik.svg" width="380" alt="Slovník (domov) – Android"></td>
<td><img src="wireframes/iphone/01_slovnik.svg" width="380" alt="Slovník (domov) – iPhone"></td>
</tr>
</table>

### 4.2 Quick Add

Po ťuknutí na **+** sa odspodu vysunie okno s jedným poľom. Enter uloží slovo do Inboxu, pole sa vyprázdni a okno ostane otvorené pre ďalšie; vpravo hore je počet slov v dávke. Hláška umožní uloženie vrátiť. Ak slovo už mám, appka ponúkne **Otvoriť existujúce** alebo **Uložiť ako novú kartu** (P-04). Odkaz **Vyplniť hneď** pribudne vo verzii 1 (US-2.5).

<table>
<tr><th>Android</th><th>iPhone (neskôr)</th></tr>
<tr>
<td><img src="wireframes/android/02_quick_add.svg" width="380" alt="Quick Add – Android"></td>
<td><img src="wireframes/iphone/02_quick_add.svg" width="380" alt="Quick Add – iPhone"></td>
</tr>
</table>

### 4.3 Inbox

Nespracované slová od najstaršieho. Pri každom je vidieť, čo mu chýba: *bez jazyka* alebo *chýba preklad* (P-01). Do slovníka prejde, až keď má aspoň dve jazykové verzie. Spracovať sa dajú po jednom alebo hromadne cez LLM most (**Kopírovať pre LLM**, **Vložiť z LLM**, náhľad je v 4.13). Potiahnutím doľava sa slovo zmaže. Počet čakajúcich slov svieti aj na záložke v spodnej lište.

<table>
<tr><th>Android</th><th>iPhone (neskôr)</th></tr>
<tr>
<td><img src="wireframes/android/03_inbox.svg" width="380" alt="Inbox – Android"></td>
<td><img src="wireframes/iphone/03_inbox.svg" width="380" alt="Inbox – iPhone"></td>
</tr>
</table>

### 4.4 Spracovanie slova

Zvolím jazyk zapísaného slova, ťuknutím na čip pridám preklady a doplním tagy. Pod **Viac** je poznámka a ďalšie tvary. **Uložiť a ďalšie →** otvorí ďalšie slovo z Inboxu. Karta s jedinou verziou ostane v Inboxe so stavom *chýba preklad*.

<table>
<tr><th>Android</th><th>iPhone (neskôr)</th></tr>
<tr>
<td><img src="wireframes/android/04_spracovanie.svg" width="380" alt="Spracovanie slova – Android"></td>
<td><img src="wireframes/iphone/04_spracovanie.svg" width="380" alt="Spracovanie slova – iPhone"></td>
</tr>
</table>

### 4.5 Detail karty

Všetky verzie slova aj s ďalšími tvarmi (*りんご / ringo*), podstatné mená v DE a ES s členom. Pod nimi tagy, poznámka a prehľad precvičovania: úspešnosť, Leitnerov priečinok, kedy je karta znova na rade, počet pokusov a farebný záznam posledných odpovedí. Prepínač **Zakryť preklady**, pri ktorom sa verzie odkrývajú ťuknutím ako pri učení zo zošita, pribudne vo verzii 1 (US-3.5).

<table>
<tr><th>Android</th><th>iPhone (neskôr)</th></tr>
<tr>
<td><img src="wireframes/android/05_detail.svg" width="380" alt="Detail karty – Android"></td>
<td><img src="wireframes/iphone/05_detail.svg" width="380" alt="Detail karty – iPhone"></td>
</tr>
</table>

### 4.6 Precvičiť: štart

Hore je počet kariet **Dnes na zopakovanie** podľa Leitnerovho systému. V klasickom režime zvolím smer (napr. SK → DE). V režime Multilanguage Thinking sa smer nevolí, appka ho pri každej otázke vyberie z jazykov karty (P-07). Režim, smer, spôsob odpovede (písaním alebo kartičkami) a počet otázok sa pamätajú, takže väčšinou stačí ťuknúť na **Začať**. Keď je na dnes všetko zopakované, appka ponúkne **Precvičiť aj tak**. Filter jazykov a tagov a voľba *Len dnešné / Všetky karty* pribudnú vo verzii 1 (US-4.4).

<table>
<tr><th>Android</th><th>iPhone (neskôr)</th></tr>
<tr>
<td><img src="wireframes/android/06_precvicit_start.svg" width="380" alt="Precvičiť: štart – Android"></td>
<td><img src="wireframes/iphone/06_precvicit_start.svg" width="380" alt="Precvičiť: štart – iPhone"></td>
</tr>
</table>

### 4.7 Precvičovanie: otázka

Ukážka z režimu Multilanguage Thinking: slovo v jednom jazyku, odpoveď v inom. Cieľový jazyk je uvedený skratkou aj názvom. Člen je súčasť slova (*la manzana*). Pole na odpoveď je aktívne hneď, Enter odpoveď potvrdí a **Neviem** je vždy po ruke.

<table>
<tr><th>Android</th><th>iPhone (neskôr)</th></tr>
<tr>
<td><img src="wireframes/android/07_otazka.svg" width="380" alt="Precvičovanie: otázka – Android"></td>
<td><img src="wireframes/iphone/07_otazka.svg" width="380" alt="Precvičovanie: otázka – iPhone"></td>
</tr>
</table>

### 4.8 Precvičovanie: vyhodnotenie

Okamžitý výsledok podľa pravidla P-03, tu nesprávne pre preklep (*der Apfell*): moja a správna odpoveď so zvýrazneným rozdielom, dôvod a všetky verzie slova. Ak som napísal iný platný preklad, ťuknem **Počítať ako správne**. Pokus sa označí ako opravený a kartu posunie najviac do priečinka 4 (P-11). Iné ručné hodnotenie appka nemá; pridanie odpovede ako ďalšieho tvaru je v nápadoch na neskôr ([04](04_USER_STORIES.md#nápady-na-neskôr)).

<table>
<tr><th>Android</th><th>iPhone (neskôr)</th></tr>
<tr>
<td><img src="wireframes/android/08_vyhodnotenie.svg" width="380" alt="Precvičovanie: vyhodnotenie – Android"></td>
<td><img src="wireframes/iphone/08_vyhodnotenie.svg" width="380" alt="Precvičovanie: vyhodnotenie – iPhone"></td>
</tr>
</table>

### 4.9 Výsledok kola

Úspešnosť (odpoveď s upozornením sa počíta ako správna), počty správnych, správnych s upozornením a nesprávnych odpovedí a koľko kariet sa v Leitnerovi posunulo vyššie a koľko sa vrátilo do priečinka 1. Pod tým sú všetky slová na zopakovanie (nesprávne aj s upozornením) so správnym zápisom, v ukážke 2 + 2.

<table>
<tr><th>Android</th><th>iPhone (neskôr)</th></tr>
<tr>
<td><img src="wireframes/android/09_vysledok.svg" width="380" alt="Výsledok kola – Android"></td>
<td><img src="wireframes/iphone/09_vysledok.svg" width="380" alt="Výsledok kola – iPhone"></td>
</tr>
</table>

### 4.10 Nastavenia

- **Moje jazyky:** poradie sa mení šípkami hore a dole (prvý jazyk určuje názov karty, P-05). Pri jazyku je vidieť zoznam členov a ťuknutím sa dá upraviť. **Pridať jazyk** otvorí zabudovaný zoznam s vyhľadávaním aj vytvorenie vlastného jazyka (kód, názov, farba, členy).
- **Synchronizácia a záloha:** **Odoslať zmeny** s časom poslednej synchronizácie, **Importovať** (Zlúčiť alebo Nahradiť všetko) a **Exportovať** s časom posledného exportu.
- **Appka:** návod na inštaláciu pre aktuálny prehliadač.
- **Režim vývojára:** päť ťuknutí na spodný riadok zobrazí skrytú časť s ukážkovými dátami a posunom dňa (US-8.3).

Vzhľad (tmavý režim) a správa tagov pribudnú vo verzii 1 (US-5.2, US-5.3).

<table>
<tr><th>Android</th><th>iPhone (neskôr)</th></tr>
<tr>
<td><img src="wireframes/android/10_nastavenia.svg" width="380" alt="Nastavenia – Android"></td>
<td><img src="wireframes/iphone/10_nastavenia.svg" width="380" alt="Nastavenia – iPhone"></td>
</tr>
</table>

### 4.11 Počítač (cieľ verzie 1)

Bočný panel s tlačidlom **+ Nové slovo** (skratka **N**) a počtami pre Inbox a Dnes na zopakovanie, vedľa toho zoznam s prekladmi a detail vybranej karty. Pri odovzdaní je obsah v jednom strednom stĺpci ako v 4.13 a detail sa otvára namiesto zoznamu.

![Počítač: zoznam a detail vedľa seba](wireframes/11_pocitac.svg)

### 4.12 Precvičovanie: kartička

Spôsob odpovede **Kartičkami**: kartička ukáže slovo a cieľový jazyk, ťuknutím (na PC medzerníkom) sa otočí a ukáže správnu odpoveď so všetkými verziami. Hodnotím sa sám tlačidlami **Vedel som** / **Nevedel som**. „Vedel som“ posunie kartu najviac do priečinka 4; do priečinka 5 (naučená) vedie len presná písaná odpoveď (P-11).

<table>
<tr><th>Android</th><th>iPhone (neskôr)</th></tr>
<tr>
<td><img src="wireframes/android/12_karticka.svg" width="380" alt="Precvičovanie: kartička – Android"></td>
<td><img src="wireframes/iphone/12_karticka.svg" width="380" alt="Precvičovanie: kartička – iPhone"></td>
</tr>
</table>

### 4.13 Vložiť z LLM: náhľad (počítač)

Najzložitejšia obrazovka appky, tu na PC v rozložení pri odovzdaní: bočný panel a obsah v strednom stĺpci. Hore je odpoveď z LLM v upraviteľnom poli, pod ňou náhľad kariet, ktorý sa po každej úprave prepočíta (US-9.2). Každý riadok je karta priradená k slovu z Inboxu podľa čísla `[n]`; zrušením zaškrtnutia sa karta vynechá. Riadok, ktorý appka nevie prečítať, je červený aj s dôvodom a opravuje sa priamo v texte. Duplicity (P-04) a tvary bez člena v jazyku so zoznamom členov (tu DE *Apfel*) sú označené žlto; sú to len upozornenia, karta sa dá uložiť (P-13). **Uložiť** uloží zaškrtnuté karty, slovo z chybného riadku ostane v Inboxe. Na mobile je obrazovka rovnaká, len užšia.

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

Ako sa ktorý výsledok prejaví v Leitnerových priečinkoch, určuje len pravidlo P-11 v [02](02_SPECIFIKACIA.md#p-11--leitnerov-systém).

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
| Slovo uložené cez Quick Add | krátka hláška dole „*Ferrum* uložené do Inboxu · Späť“ |
| Duplicita pri ručnom pridaní (P-04) | okno „*der Apfel* už máš“ · **Otvoriť existujúce** · **Uložiť ako novú kartu** |
| Slovo uložené cez Zdieľať (Android) | hláška „*Ferrum* uložené do Inboxu · Upraviť · Späť“ |
| Zdieľané slovo už mám (P-04) | slovo je uložené, hláška len oznámi „Už máš: *der Apfel* · Otvoriť · Zmazať“ |
| Karta zmazaná | hláška „Karta zmazaná · Späť“ (asi 5 s) |
| ✅ Správne (P-03) | zelená farba, krátka animácia |
| 🟡 Správne s upozornením (P-03) | žltá farba, text „Správne, ale pozor na diakritiku / veľké písmeno“ a správny zápis so zvýraznením |
| ❌ Nesprávne (P-03) | červená farba, moja a správna odpoveď so zvýrazneným rozdielom a dôvod (napr. „Chýba člen: der Apfel“) |
| Karta v priečinku 4 | v detaile „Na naučenie ju raz napíš presne“ (P-11) |
| Náhľad z LLM | chybné riadky červeno s dôvodom, duplicity a tvary bez člena žlto, ostatné pripravené na uloženie |
| Po zlúčení | súhrn „+5 nových slov, 3 upravené karty, 12 pokusov“, upozornenie na možné duplicity a **Poslať zlúčený súbor späť** |
| Dlho bez synchronizácie | nenápadná pripomienka po 14 dňoch (P-10) |
| Nová verzia appky | hláška „Je dostupná nová verzia · Obnoviť“, nikdy uprostred kola |
| Zapnutý posun dňa (režim vývojára) | výrazný pás hore, napr. „Testovací dátum: +7 dní“ |
| Na dnes je všetko zopakované | „Na dnes hotovo. Precvičiť aj tak?“ |
| Málo kariet na precvičovanie | koľko chýba a odkaz do slovníka alebo Inboxu |
| Prázdny slovník | „Zatiaľ nemáš žiadne slová. Ťukni na + a pridaj prvé.“ |
| Prázdny Inbox | „Všetko spracované 🎉“ |
| Hľadanie bez výsledku | „Pridať *hľadaný text* ako nové slovo“ |
| Chyba | zrozumiteľný text, čo sa stalo, a čo s tým (nikdy biela obrazovka) |

Farby ✅ / 🟡 / ❌ sa vždy kombinujú aj so symbolom a textom, aby boli zrozumiteľné aj pre ľudí, ktorí nerozlišujú farby. Kedy je odpoveď ktorá, určuje len pravidlo P-03 v [02](02_SPECIFIKACIA.md#p-03--hodnotenie-odpovede).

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

Počas písania do poľa reagujú len Enter a Esc, aby skratky nezasahovali do textu.

## 8. Vzhľad

- **Svetlý režim** pri odovzdaní; tmavý režim a voľba podľa systému vo verzii 1 (US-5.2). Farby sú od začiatku v jednej téme, aby sa tmavý režim dal doplniť bez prerábania obrazoviek.
- **Skratka a farba jazyka:** každý jazyk má skratku (DE, LAT) a farbu, ktoré sa použijú vo formulári, v zozname aj v precvičovaní (princíp 8).
- **Typografia:** jedno bezpätkové písmo s podporou diakritiky a japonských znakov; slovo v otázke precvičovania je veľké a dominantné.
- **Dizajn:** Material Design 3 na Androide aj na PC (jeden dizajn).
- **Veľkosť ovládacích prvkov:** na Androide aspoň 48 × 48 dp, na PC aspoň 44 × 44 px (NF-06).
- **Kontrast:** text spĺňa odporúčanie WCAG AA (vo verzii 1 aj v tmavom režime).

## 9. Chýbajúce wireframy

Tieto obrazovky ešte nemajú wireframe. Doplnia sa najneskôr pred fázou, do ktorej patria ([06, časť 11](06_TECHNICKY_NAVRH.md#11-poradie-implementácie)):

- [ ] Prvé spustenie: privítanie a výber Mojich jazykov
- [ ] Pridanie vlastného jazyka a úprava členov
- [ ] Prázdne stavy: prázdny slovník, prázdny Inbox, na dnes hotovo, málo kariet
- [ ] Synchronizácia: Odoslať zmeny, Zlúčiť, súhrn zmien, Poslať zlúčený súbor späť
- [ ] Zdieľanie z inej appky na Androide a hláška po uložení (aj pri duplicite)
- [ ] Režim vývojára: ukážkové dáta a posun dňa
- [ ] Precvičovanie, detail karty a formulár na PC v strednom stĺpci
- [ ] Verzia 1: tmavý režim, zakrývanie prekladov, rozšírenie prehliadača na PC
