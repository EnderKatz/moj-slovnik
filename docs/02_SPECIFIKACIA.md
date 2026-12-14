# 02 · Špecifikácia požiadaviek

- **Autor:** EnderKatz
- **Nadväzuje na:** [01 Iniciatíva](01_INICIATIVA.md)

## 1. Účel

Tento dokument popisuje, čo musí Môj slovník vedieť a podľa akých pravidiel sa má správať. Prečo projekt vzniká, je v [01](01_INICIATIVA.md), ako bude vyzerať, je v [05](05_UI_A_OBRAZOVKY.md), podrobné kritériá pre každú funkciu sú v [04](04_USER_STORIES.md) a technické riešenie v [06](06_TECHNICKY_NAVRH.md).

**Pravidlá aplikácie (časť 7) sú zapísané len tu.** Ostatné dokumenty na ne iba odkazujú, takže pri zmene pravidla sa mení jediné miesto.

## 2. Pojmy

| Pojem | Význam |
| --- | --- |
| **Karta (slovo)** | Jeden pojem / význam, napr. *jablko*. Drží jazykové verzie, tagy a poznámku. |
| **Jazyková verzia** | Ako sa slovo povie v jednom jazyku, napr. DE *der Apfel*. Môže mať viac správnych tvarov (*りんご / ringo*). Karta má v každom jazyku najviac jednu verziu. |
| **Jazyk** | Bežný jazyk zo zabudovaného zoznamu (angličtina, nemčina…) alebo vlastný, ktorý si vytvorí používateľ (latinčina, chemické značky…). Každý jazyk má **kód** (napr. DE, LAT), farbu a prípadne zoznam členov. |
| **Moje jazyky** | Jazyky, ktoré si používateľ vybral a zoradil; appka ich ponúka ako rýchlu voľbu. |
| **Tag** | Štítok na triedenie, napr. *ovocie*, *chémia*. |
| **Inbox** | Karty, ktoré ešte nie sú spracované, teda nemajú aspoň dve jazykové verzie (P-01). |
| **Quick Add** | Rýchle pridanie slova: tlačidlo **+**, jedno pole, Enter. Slovo ide do Inboxu. |
| **Zachytenie mimo appky** | Uloženie slova do Inboxu bez otvárania appky: Zdieľať na Androide, ikona „Nové slovo“, pravé tlačidlo v prehliadači na PC. |
| **LLM most** | Hromadné spracovanie Inboxu cez vlastné LLM používateľa: appka skopíruje zadanie a slová, používateľ vloží odpoveď späť. Bez API. |
| **Multilanguage Thinking** | Režim precvičovania, v ktorom sa pri každej otázke náhodne vyberie zdrojový aj cieľový jazyk karty, nielen slovenčina. |
| **Kolo** | Jedno precvičovanie, predvolene 10 otázok. |
| **Písanie / Kartičky** | Dva spôsoby odpovede: odpoveď napíšem (appka ju vyhodnotí), alebo otočím kartičku a ohodnotím sa sám. |
| **Pokus** | Jedna odpoveď v kole: otázka, spôsob, odpoveď, výsledok, čas, zariadenie. |
| **Leitnerov priečinok** | Číslo 1 až 5, ktoré určuje, ako často sa karta opakuje (P-11). Priečinok 5 = **naučená** karta. |
| **Na rade / Dnes na zopakovanie** | Karty, ktorým podľa Leitnerovho systému nastal čas opakovania. |
| **Synchronizačný súbor** | Súbor s celým slovníkom, cez ktorý sa prenášajú zmeny medzi zariadeniami. |
| **Zlúčenie** | Spojenie dát z dvoch zariadení podľa pravidla P-12. |
| **PWA** | Webová aplikácia, ktorá sa dá nainštalovať ako bežná appka a funguje offline. |
| **Beh** | Jedna úloha pre AI asistenta: jedno pravidlo alebo jedna story, jej testy a commit ([06, časť 11](06_TECHNICKY_NAVRH.md#11-poradie-implementácie)). |
| **E2E test** | Automatický test, ktorý v prehliadači preklikne appku ako používateľ a overí výsledok (Playwright). |
| **Odovzdanie / Verzia 1** | *Odovzdanie* je rozsah do termínu predmetu, teda všetky stories s prioritou Must. *Verzia 1* sú všetky stories v [04](04_USER_STORIES.md), aj Should a Could po odovzdaní. |

## 3. Zariadenia a kontext používania

Aplikácia má jedného typu používateľa a žiadne prihlasovanie. Jeden človek ju však používa na dvoch zariadeniach, z ktorých každé má svoju rolu:

| Zariadenie | Rola | Typické činnosti |
| --- | --- | --- |
| **PC (Windows)** | pracovisko | budovanie slovníka, spracovanie Inboxu (aj cez LLM most), precvičovanie písaním, nastavenia |
| **Mobil (Android)** | do vrecka | zachytenie slova, pozretie slovníka, precvičovanie písaním (aj perom) alebo kartičkami |

Typické situácie:

| Situácia | Zariadenie | Čo potrebuje |
| --- | --- | --- |
| **Čítam na webe** | PC | skopírovať slovo do appky (Ctrl+C, N, Ctrl+V); vo verzii 1 pravé tlačidlo |
| **Na hodine, pri seriáli, vonku** | mobil | uložiť slovo na 1 až 2 ťuknutia, aj z inej appky |
| **Doma pri učení** | PC | spracovať Inbox, upratať slovník, precvičiť |
| **Cestou v MHD** | mobil, často bez signálu | krátke kolo, najmä kartičkami |
| **Pred písomkou** | PC alebo mobil | precvičiť aj karty, ktoré nie sú na rade |

## 4. Funkčné požiadavky

Funkčné požiadavky sú user stories v [04](04_USER_STORIES.md): každá má prioritu, rozsah (odovzdanie alebo verzia 1) a akceptačné kritériá. Po oblastiach ich zhŕňajú epicy v [03](03_EPICY.md). Sú zapísané len tam, aby sa priority a kritériá nedali zmeniť na dvoch miestach.

## 5. Nefunkčné požiadavky

Každá požiadavka má merateľnú hranicu a spôsob overenia. Automaticky sa overuje všetko, čo prehliadač dokáže; ručne len to, čo potrebuje skutočné zariadenie alebo ľudí ([06, časť 10](06_TECHNICKY_NAVRH.md#10-testovacia-stratégia)).

| ID | Oblasť | Požiadavka | Ako overíme |
| --- | --- | --- | --- |
| NF-01 | Rýchlosť zachytenia | Quick Add: 1 ťuknutie na **+**, napísanie slova a Enter. Okno je pripravené na písanie do 0,5 s a slovo je po Enter uložené s hláškou do 0,5 s. Z inej appky na Androide 2 ťuknutia. | E2E test (kroky a časy); Zdieľať ručne na Androide. |
| NF-02 | Výkon | Pri 5 000 kartách sa výsledky hľadania ukážu do 1 s a zoznam má v stránke naraz najviac 50 riadkov. | E2E test so slovníkom s 5 000 kartami. |
| NF-03 | Offline | Všetky funkcie odovzdania fungujú bez siete. | E2E test bez siete; ručne režim lietadlo. |
| NF-04 | Súkromie | Žiadne dáta neodchádzajú zo zariadenia bez výslovnej akcie používateľa (synchronizácia, LLM most). | E2E test: počas tokov žiadna požiadavka mimo adresy appky. |
| NF-05 | Použiteľnosť | Hlavné akcie (pridať, hľadať, precvičiť, Inbox) sú najviac na 2 ťuknutia z hlavnej obrazovky. Traja ľudia, ktorí appku nepoznajú, bez pomoci pridajú slovo, spracujú ho a odohrajú kolo. | Ťuknutia: E2E test. Úlohy: test s 3 ľuďmi (deň 20); pri každej úlohe sa zapíše, či ju zvládli bez pomoci, čas a kde sa zasekli. |
| NF-06 | Prístupnosť | Ovládacie prvky na Androide aspoň 48 × 48 dp, na PC aspoň 44 × 44 px; kontrast podľa WCAG AA. | E2E test: rozmery prvkov a kontrola axe. |
| NF-07 | Kompatibilita | Windows 10/11 s Edge alebo Chrome a Android 10+ s Chrome. | Ručný test na reálnom PC a Androide. |
| NF-08 | Písma | Ľubovoľné Unicode písmo v slovách (diakritika, ß, kana, kandži, azbuka). | Testy so slovami v 6 písmach. |
| NF-09 | Spoľahlivosť | Pri chybe appka nespadne; import aj zlúčenie prebehnú celé alebo vôbec. | Testy databázy: pokazený súbor, prerušené zlúčenie; plné úložisko E2E testom so simulovanou chybou. |
| NF-10 | Jazyk UI | Rozhranie po slovensky, dátumy `7. 3. 2026`. | Texty len v `src/texts/sk.ts`; test formátu dátumu. |
| NF-11 | Správanie ako Android appka | Nainštalovaná appka sa otvára na celú obrazovku z ikony; systémové tlačidlo / gesto Späť funguje podľa [05, časť 2](05_UI_A_OBRAZOVKY.md#2-navigácia). | Späť: E2E test cez históriu prehliadača; zvyšok ručne na Androide. |
| NF-12 | Synchronizácia | Zlúčenie dvoch slovníkov s 5 000 kartami trvá < 3 s; nič sa nestratí ani nezdvojí (P-12). | Test databázy s vygenerovanými dátami; na telefóne raz ručne (deň 20). |
| NF-13 | Bezpečnosť | Kód appky nikdy neobsahuje API kľúč ani iné tajomstvo autora (P-14). | Kontrola kódu pred každým zverejnením. |
| NF-14 | Testovateľnosť | Každé pravidlo P-xx je samostatná funkcia s testami a hlavné toky majú E2E testy; všetky testy prechádzajú pred každým uložením do Gitu. | `npm test`, `npm run test:e2e` ([06, časť 10](06_TECHNICKY_NAVRH.md#10-testovacia-stratégia)). |

## 6. Konceptuálny dátový model

Model opisuje, *aké údaje* aplikácia drží a ako spolu súvisia; implementácia je v [06, časť 4](06_TECHNICKY_NAVRH.md#4-dátový-model-v-kóde).

```mermaid
erDiagram
    KARTA ||--o{ JAZYKOVA_VERZIA : "má"
    JAZYK ||--o{ JAZYKOVA_VERZIA : "je jazykom"
    KARTA }o--o{ TAG : "je označená"
    KARTA ||--o{ POKUS : "má históriu"
    JAZYK ||--o{ POKUS : "zdroj / cieľ"

    KARTA {
        string id PK "náhodné UUID"
        string surovy_text "text z rýchleho zachytenia"
        string zdroj "quick_add / zdielanie / rozsirenie / llm / rucne"
        string poznamka
        datetime vytvorena
        datetime zmenena "pre synchronizáciu"
        string zmenil "ID zariadenia"
        boolean zmazana "označenie namiesto vymazania"
    }
    JAZYKOVA_VERZIA {
        string id PK "karta_id + jazyk_id"
        string karta_id FK
        string jazyk_id FK
        string hlavny_tvar "napr. der Apfel"
        string dalsie_tvary "zoznam, napr. ringo"
        datetime vytvorena
        datetime zmenena
        string zmenil
        boolean zmazana
    }
    JAZYK {
        string id PK "kód malými písmenami, napr. de, lat"
        string kod "napr. DE, LAT"
        string nazov
        string farba
        string clenovia "napr. der, die, das; prázdne = bez členov"
        boolean vlastny
        int poradie "v Mojich jazykoch, prázdne = nie je medzi nimi"
        datetime vytvorena
        datetime zmenena
        string zmenil
        boolean zmazana
    }
    TAG {
        string id PK "normalizovaný názov"
        string nazov
        datetime vytvorena
        datetime zmenena
        string zmenil
        boolean zmazana
    }
    POKUS {
        string id PK "náhodné UUID"
        string karta_id FK
        string zdrojovy_jazyk FK
        string cielovy_jazyk FK
        string sposob "pisanie / karticka"
        string odpoved
        string vysledok "spravne / upozornenie / nespravne"
        boolean opraveny "Počítať ako správne"
        string zariadenie "ID zariadenia"
        datetime cas
    }
```

Poznámky k modelu:
- **ID sú zvolené tak, aby synchronizácia nevytvárala duplicity** (P-12). Jazyk má ID podľa kódu, tag podľa normalizovaného názvu a jazyková verzia podľa karty a jazyka. Rovnaký jazyk, tag alebo verzia vytvorené na dvoch zariadeniach sú teda ten istý záznam. Náhodné ID majú len karty a pokusy.
- **Stav karty (Inbox / spracovaná) sa neukladá**, vždy sa odvodí z počtu jej verzií (P-01).
- **Leitnerov priečinok sa neukladá**, vždy sa vypočíta z pokusov (P-11).
- **Pokusy sa len pridávajú**, preto nemajú čas zmeny ani príznak zmazania. Jediná zmena pokusu je príznak *opravený* (P-03, P-12). Pokusy zmazanej karty sa skryjú spolu s ňou.
- **Zabudovaný zoznam jazykov** (kód, názov, farba, členy) je súčasťou appky. Do databázy sa jazyk zapíše, až keď ho používateľ pridá medzi Moje jazyky alebo vytvorí vlastný.
- **Moje jazyky** (výber, poradie a členy) sú uložené pri jazykoch a synchronizujú sa. Len pre dané zariadenie sú **lokálne nastavenia**: vzhľad, posledný režim a spôsob precvičovania, ID zariadenia, časy poslednej synchronizácie a exportu, režim vývojára.

## 7. Pravidlá aplikácie

### P-01 · Inbox
Karta je v Inboxe, kým nemá **aspoň dve jazykové verzie**. Stav sa neukladá, vždy sa odvodí z verzií. V Inboxe sa pri karte ukazuje, čo jej chýba: *bez jazyka* (žiadna verzia) alebo *chýba preklad* (jedna verzia).

### P-02 · Čo sa precvičuje
Precvičujú sa len karty mimo Inboxu, teda s aspoň dvoma verziami. Písanie aj kartičky používajú rovnaké karty.

### P-03 · Hodnotenie odpovede

Platí pre písané odpovede. Odpoveď sa porovnáva s každým správnym tvarom cieľovej verzie (napr. *りんご* aj *ringo*).

**1. Úprava pred porovnaním** (odpoveď aj tvary):
- znaky sa zjednotia (Unicode NFKC, napr. široké a úzke písmená),
- medzery na začiatku a na konci sa odstránia, viac medzier za sebou sa berie ako jedna,
- interpunkcia na začiatku a na konci (¿ ¡ ? ! . , ; :) sa ignoruje,
- apostrofy (’ ‘ `) sa berú ako ', pomlčky (– —) ako -.

**2. Výsledok:**

| Výsledok | Kedy | Bod | Čo appka ukáže |
| --- | --- | --- | --- |
| ✅ **Správne** | odpoveď sa po úprave presne zhoduje s niektorým tvarom | áno | potvrdenie |
| 🟡 **Správne s upozornením** | zhoduje sa až po zmene veľkosti písmen a/alebo po odstránení diakritiky | áno | „Správne, ale pozor na diakritiku: **železo**“ alebo „…na veľké písmeno: **der Apfel**“ |
| ❌ **Nesprávne** | všetko ostatné | nie | správnu odpoveď so zvýrazneným rozdielom a dôvod, ak ho appka pozná |

**3. Čo je diakritika:** znamienka nad a pod **latinskými** písmenami (á, ä, č, é, ñ, ö, ü, ž…) a nemecké ß, ktoré sa berie ako ss. Znamienka v iných písmach sa za diakritiku **nepovažujú**: japonské *が* namiesto *か* alebo ruské *й* namiesto *и* je chyba.

**4. Dôvody pri nesprávnej odpovedi:**
- **Chýba člen:** jazyk má zoznam členov a odpoveď sa zhoduje s tvarom bez člena.
- **Zlý člen:** odpoveď má iný člen zo zoznamu a inak sa zhoduje (napr. *die* → *der*).
- **Preklep:** odpoveď sa líši najviac o 1 znak pri slovách do 5 znakov, najviac o 2 znaky pri dlhších.
- Inak sa dôvod neuvádza.

**5. Členy:** jazyk môže mať zoznam členov; predvolene nemčina (*der, die, das*) a španielčina (*el, la, los, las*), vlastný jazyk si ho môže nastaviť. Ak zoznam nie je prázdny, člen je súčasťou správnej odpovede a podstatné mená sa tak aj zapisujú (*der Apfel*, *la manzana*); pole pri zápise to pripomenie.

**6. Ďalej platí:**
- Tlačidlo **Neviem** = nesprávne.
- Pri kartičkách hodnotí používateľ sám: **Vedel som** = správne, **Nevedel som** = nesprávne.
- **Počítať ako správne** (napr. pri inom platnom preklade) nastaví pri pokuse príznak *opravený*; výsledok pokusu ostane zapísaný, ako bol. **Platný výsledok** pokusu je *správne*, ak je opravený, inak jeho výsledok.

### P-04 · Duplicita
Duplicita je rovnaký text v rovnakom jazyku bez ohľadu na veľkosť písmen a diakritiku. Pri slove bez jazyka (rýchle zachytenie) sa porovnáva so všetkými jazykmi.
- **Pri ručnom pridaní** appka ponúkne „Otvoriť existujúce“ alebo „Uložiť ako novú kartu“ (iný význam, napr. *bank*).
- **Pri zdieľaní a z rozšírenia** sa slovo uloží vždy, bez ďalšieho okna. Hláška len oznámi „Už máš: *der Apfel*“ a ponúkne **Otvoriť** a **Zmazať**.
- **Po zlúčení** appka upozorní na karty, ktoré vznikli na dvoch zariadeniach pre rovnaké slovo.

### P-05 · Názov karty
Názov karty je verzia v prvom z Mojich jazykov, ktorý karta má; ak taký nemá, najstaršia verzia. Karta bez verzie (Inbox) sa zobrazuje svojím surovým textom.

### P-06 · Tagy
Tag je určený normalizovaným názvom (malé písmená, bez medzier na okrajoch): *Chémia* a *chémia* je ten istý tag, aj keď vznikol na dvoch zariadeniach. Premenovanie na existujúci tag ich zlúči.

### P-07 · Multilanguage Thinking
Zdrojový a cieľový jazyk sú vždy rôzne. Rovnaká dvojica jazykov sa neopakuje viac ako dvakrát za sebou, ak to karty umožňujú; dvojica sa berie bez ohľadu na smer (DE → EN a EN → DE je tá istá dvojica).

### P-08 · Import
Súbor sa najprv celý prečíta a overí; import prebehne celý alebo vôbec. Súbor z novšej verzie formátu sa odmietne. Voľba **Nahradiť všetko** (s potvrdením) alebo **Zlúčiť** (podľa P-12). Prijíma sa súbor `.json` aj `.txt` s rovnakým obsahom.

### P-09 · Zmazanie
Zmazanie karty, verzie, tagu alebo jazyka sa len označí (kvôli synchronizácii) a záznam sa prestane zobrazovať. Zmazaním karty sa skryjú aj jej verzie a pokusy. Zmazanie tagu kartu nezmaže.

### P-10 · Pripomienka synchronizácie
Ak od poslednej synchronizácie alebo exportu prešlo viac ako 14 dní, appka to nenápadne pripomenie.

### P-11 · Leitnerov systém

| Priečinok | Karta je znova na rade po |
| --- | --- |
| 1 | 1 dni |
| 2 | 2 dňoch |
| 3 | 4 dňoch |
| 4 | 8 dňoch |
| 5 | 16 dňoch; karta je **naučená** |

- **Nová karta** (keď prvýkrát splní P-02) je v priečinku 1 a je hneď na rade.
- Karta je **na rade**, keď od jej poslednej *hodnotenej odpovede* uplynul počet dní podľa priečinka (celé kalendárne dni v miestnom čase).
- **Hodnotená odpoveď** je odpoveď na kartu, ktorá bola na rade, alebo akákoľvek nesprávna odpoveď. Správne odpovede na kartu, ktorá nie je na rade (napr. „Precvičiť aj tak“), sa len zapíšu do histórie a priečinok ani čas opakovania nemenia.
- Hodnotená odpoveď zmení priečinok takto:

| Platný výsledok (P-03) | Nový priečinok |
| --- | --- |
| nesprávne, „Neviem“, „Nevedel som“ | 1 |
| presná písaná odpoveď (*správne*, nie opravená) | o 1 vyššie, najviac 5 |
| *správne s upozornením*, „Vedel som“ na kartičke, odpoveď opravená na správnu | o 1 vyššie, **najviac 4**; karta, ktorá už je v 5, tam ostane |

- Do priečinka 5 (naučená) sa teda karta dostane len **presnou písanou odpoveďou**. Pri karte v priečinku 4 appka ukáže „Na naučenie ju raz napíš presne“.
- Priečinok má celá karta, nie každá dvojica jazykov zvlášť. Neukladá sa, vždy sa vypočíta z histórie pokusov.

### P-12 · Synchronizácia a zlúčenie
- Každý záznam okrem pokusu má ID, čas vytvorenia, čas poslednej zmeny, ID zariadenia, ktoré ho zmenilo, a príznak zmazania. Každé zariadenie má vlastné ID.
- **ID sú zvolené proti duplicitám:** jazyk = kód, tag = normalizovaný názov, jazyková verzia = karta + jazyk. Karty a pokusy majú náhodné ID.
- Synchronizačný súbor obsahuje celý slovník (rovnaký formát ako export).
- Záznam, ktorý je len na jednej strane, sa pridá.
- Ak je ten istý záznam zmenený na oboch stranách, vyhrá novšia zmena. Zmazanie je tiež zmena. Pri rovnakom čase rozhodne ID zariadenia, aby bol výsledok na oboch zariadeniach rovnaký.
- Pokusy sa len pridávajú; príznak *opravený* sa pri zlúčení zachová, ak ho má pokus aspoň na jednej strane.
- Po zlúčení sa stavy kariet (P-01) a Leitnerove priečinky (P-11) prepočítajú z dát.
- Zlúčenie prebehne celé alebo vôbec. Appka potom ukáže súhrn zmien a upozorní na možné duplicitné karty (P-04).

### P-13 · LLM most
- **Kopírovať pre LLM** obsahuje len zadanie (Moje jazyky, formát, pravidlo o členoch) a vybrané karty z Inboxu s poradovými číslami. Nikdy poznámky, históriu ani iné karty.
- Priradenie čísel ku kartám sa uloží a platí až do ďalšieho kopírovania, aj keď sa appka medzitým zavrie.
- **Vložiť z LLM** nič neuloží bez náhľadu a potvrdenia. Neplatné riadky sa ukážu ako chyba, duplicity sa označia podľa P-04 a podstatné mená bez člena v jazykoch so zoznamom členov sa označia. Duplicita aj chýbajúci člen sú len upozornenia (appka nevie, či ide o podstatné meno); o uložení rozhodne používateľ.
- Ak sa Inbox medzitým zmenil, appka páruje podľa textu slova bez ohľadu na veľkosť písmen a nejasné riadky ponúkne na ručné priradenie.

### P-14 · API kľúče a AI do budúcna
- Kód appky nikdy neobsahuje API kľúč autora.
- Prípadné AI cez API (mimo verzie 1) len s vlastným kľúčom používateľa, uloženým iba v jeho zariadení, predvolene vypnuté a s jasnou informáciou, čo sa odošle.

## 8. Formát LLM mostu

### Čo appka skopíruje

```
Doplň preklady slov. Odpovedz LEN riadkami v tomto formáte, bez ďalšieho textu:
[číslo] KÓD: text | KÓD: text / ďalší tvar | tagy: tag1, tag2
Jazyky: SK, EN, DE, ES, JP, LAT. Ako prvý uveď jazyk pôvodného slova.
Podstatné mená v DE a ES vždy s členom (der/die/das, el/la). JP: písmo / romaji.

[1] Ferrum
[2] Schadenfreude
[3] ringo
```

### Čo appka očakáva späť

```
[1] LAT: ferrum | SK: železo | EN: iron | DE: das Eisen | ES: el hierro | tagy: chémia, kov
[2] DE: die Schadenfreude | SK: škodoradosť | EN: schadenfreude | tagy: emócie
[3] JP: りんご / ringo | SK: jablko | EN: apple | DE: der Apfel | ES: la manzana | tagy: ovocie
```

### Pravidlá formátu
- Jeden riadok = jedna karta.
- `[n]` priradí riadok ku karte z Inboxu. Riadok bez čísla, ktorý začína kódom jazyka, je nová karta (hromadné pridanie, US-9.3).
- `KÓD:` je kód jazyka z Mojich jazykov (bez ohľadu na veľkosť písmen); prvý jazyk je jazyk pôvodného slova.
- `/` oddeľuje ďalšie správne tvary.
- `tagy:` a `poznámka:` sú nepovinné.
- Appka znesie bežné „ozdoby“ od LLM: blok ``` okolo odpovede, tučné písmo `**`, odrážky `-` alebo `1.` na začiatku riadku. Ostatný text (napr. úvodnú vetu) preskočí a v náhľade ho ukáže ako preskočený.

## 9. Obmedzenia a predpoklady

**Obmedzenia**
- Aplikácia je webová (PWA). Verzia 1 je pre Windows (Edge, Chrome) a Android (Chrome); iPhone príde neskôr. Google Play ani App Store sa nepoužívajú.
- Nie je žiadny vlastný server, cloud ani prihlasovanie; dáta sa medzi zariadeniami prenášajú súborom.
- Chrome na Androide nedovolí zdieľať súbor `.json`, preto sa synchronizačný súbor na mobile odosiela ako `.txt` (obsah je rovnaký).
- Appka neprekladá a nevolá žiadne AI API (LLM most ide cez schránku).
- Webová appka nevie vytvoriť skutočný widget na ploche ani bez servera spoľahlivo poslať pripomienku v určitý čas.
- Prehliadač alebo používateľ môže lokálne dáta zmazať; poistkou je druhé zariadenie a export.
- Ďalšie technické obmedzenia sú v [06, časť 13](06_TECHNICKY_NAVRH.md#13-známe-obmedzenia).

**Predpoklady**
- Používateľ má aktuálny Edge alebo Chrome a pri prvom otvorení internet.
- Používateľ vie písať v jazykoch, ktoré sa učí (klávesnica, pero, romaji).
- Na prenos synchronizačného súboru má nejakú cestu: Quick Share, e-mail, USB kábel alebo cloud.
- Hodiny na oboch zariadeniach sú nastavené automaticky (P-12).

## 10. Otvorené otázky

| # | Otázka | Návrh | Rozhodnúť do |
| --- | --- | --- | --- |
| Q1 | Ako riešiť slová s viacerými významami (*bank* = banka / breh)? | Samostatné karty; pri pridaní upozornenie na existujúce slovo (P-04). | Fáza 2 |
| Q2 | Má mať priečinok celá karta, alebo každá dvojica jazykov zvlášť? | Vo verzii 1 celá karta (P-11); neskôr zvážiť. | Po verzii 1 |
| Q3 | Ako čo najviac zjednodušiť ručnú synchronizáciu? | Jedno tlačidlo „Odoslať zmeny“, po zlúčení ponuka poslať súbor späť, pripomienka (P-10). | Fáza 6 |
| Q4 | Automatická synchronizácia cez Google Drive? | Zatiaľ ručne, aj za cenu menšieho pohodlia. Automatická príde, až keď ručná bude autora naozaj otravovať, alebo keď bude appku používať aj niekto iný. | Po verzii 1 |
| Q5 | Ktoré AI API a či vôbec? | Len s vlastným kľúčom používateľa (P-14); prípadne lokálny model na PC. | Po verzii 1 |

## 11. Denník rozhodnutí

Rozhodnutia v poradí, v akom padli. Stĺpec *Krok* je krok vzniku návrhu z [01, časť 12](01_INICIATIVA.md#12-ako-vznikal-návrh).

| # | Rozhodnutie | Dôvod | Krok |
| --- | --- | --- | --- |
| R-01 | PWA pre Windows a Android, iPhone neskôr | PC je hlavné zariadenie; mobil ešte nie je kúpený a PWA pôjde na oboch systémoch. | 3 |
| R-02 | Dve zariadenia, dve roly: PC pracovisko, mobil do vrecka | Autor trávi väčšinu času na PC. | 3 |
| R-03 | Odpoveď musí byť presná vrátane člena (DE, ES); diakritika a veľké písmená = bod s upozornením | Cieľom je naučiť sa slovo správne napísať (P-03). | 3 |
| R-04 | Leitnerov systém v MVP; karta v priečinku 5 je naučená | Efektívne učenie a denný dôvod otvoriť appku (P-11). | 3 |
| R-05 | Na mobile písanie aj kartičky | Rýchle precvičovanie na cestách. | 3 |
| R-06 | Synchronizácia súborom bez servera; Google Drive možno neskôr, skôr pre iných | Bez nákladov a účtov; autorovi stačí ručná (P-12). | 3 |
| R-07 | LLM most cez schránku, bez API | Žiadne kľúče ani náklady; AI cez API len do budúcna s vlastným kľúčom používateľa (P-13, P-14). | 3 |
| R-08 | Jeden dizajn: Material Design 3 | Prirodzený na Androide, menej práce. | 3 |
| R-09 | Zoznam slov ukazuje preklady, tagy sú v detaile | Význam slova má byť vidieť bez otvárania karty. | 3 |
| R-10 | Pravidlá sú zapísané len v 02 | Jedno miesto na zmenu, dokumenty si neprotirečia. | 3 |
| R-11 | Do priečinka 5 (naučená) len presnou písanou odpoveďou | „Naučené“ má znamenať, že slovo viem napísať správne (P-11). | 4 |
| R-12 | V hlavičke slovníka počet slov a naučených slov; podrobná analytika neskôr | Pocit knižnice už pri odovzdaní. | 4 |
| R-13 | React + TypeScript, Vite, Dexie, MUI, Vitest | Najrozšírenejší stack s najlepšou podporou AI; autor JavaScript trochu pozná. Detaily v [06](06_TECHNICKY_NAVRH.md). | 4 |
| R-14 | Pravidlá majú automatické testy | Zmeny od AI nesmú potichu pokaziť to, čo už fungovalo (NF-14). | 4 |
| R-15 | Harmonogram na 3 týždne | Termín predmetu ([01, časť 8](01_INICIATIVA.md#8-roadmap)). | 4 |
| R-16 | ID jazykov, tagov a verzií sú odvodené (kód, názov, karta + jazyk); stav karty a priečinok sa neukladajú | Synchronizácia nesmie vytvárať duplicity ani rozbiť stav karty (P-01, P-12). | 5 |
| R-17 | Karta opúšťa Inbox až s dvoma verziami | Karta s jedným jazykom sa nedá precvičovať a mimo Inboxu by sa stratila (P-01). | 5 |
| R-18 | Leitner posúva len karty, ktoré sú na rade; opravená odpoveď najviac do priečinka 4 | Precvičovanie navyše nesmie skracovať opakovanie a horšia odpoveď nesmie byť výhodnejšia (P-11). | 5 |
| R-19 | P-03 doplnené: čo je diakritika, ß ako ss, zoznamy členov, preklep podľa dĺžky slova, interpunkcia | Pravidlo musí byť jednoznačné pre kód aj testy. | 5 |
| R-20 | Synchronizačný súbor sa na Androide zdieľa ako `.txt` | Chrome nedovolí zdieľať `.json`. | 5 |
| R-21 | Must = odovzdanie; Should a Could až po odovzdaní | Jedna jasná hranica namiesto „minima“ a „verzie 1“ ([04](04_USER_STORIES.md)). | 5 |
| R-22 | Jazyk označuje skratka a farba, nie vlajka | Windows nezobrazuje emoji vlajok. | 5 |
| R-23 | Dlhý zoznam sa vykresľuje virtualizovane; poradie jazykov sa mení šípkami | Plynulosť pri 5 000 kartách (NF-02) bez knižnice na ťahanie. | 5 |
| R-24 | Režim vývojára s ukážkovými dátami a posunom dňa | Leitner sa dá otestovať a na obhajobe ukázať bez čakania 15 dní (US-8.3). | 5 |
| R-25 | Práca po behoch; pravidlo vzniká tesne pred prvou obrazovkou, ktorá ho potrebuje | Fáza 1 so všetkými pravidlami naraz bola priveľká na jeden beh a ťažko by sa kontrolovala ([06, časť 11](06_TECHNICKY_NAVRH.md#11-poradie-implementácie)). | 6 |
| R-26 | Technická sonda v dňoch 1 a 2 a kontrolné body na konci každého týždňa | Plán sa overí na skutočných zariadeniach skôr, než sa na ňom postaví zvyšok. | 6 |
| R-27 | UI kritériá sú merateľné (kroky, odozva) a overujú ich E2E testy (Playwright); ručne len kritériá označené *(ručne)* | „Najviac 3 sekundy“ sa nedalo zmerať a UI by sa overovalo len ručne (NF-01, NF-05). | 6 |
| R-28 | iPhone wireframy vyradené; iPhone ostáva len v roadmape | Nie je v rozsahu verzie 1; kratšia dokumentácia. | 6 |

## 12. Overovacie scenáre

Celkové scenáre, ktorými sa overí, že appka funguje ako celok. Podrobné kritériá jednotlivých funkcií sú v [04](04_USER_STORIES.md).

**Scenár A · Slovo z mobilu, spracované na PC**
Na Androide čítam článok, označím *Ferrum* a dám **Zdieľať → Môj slovník** (2 ťuknutia). Slovo je hneď v Inboxe. Večer ťuknem **Odoslať zmeny**, súbor pošlem na PC cez Quick Share a na PC ho zlúčim. *Ferrum* je v Inboxe na PC.

**Scenár B · Presné hodnotenie**
Otázka „jablko → DE“ (správne *der Apfel*). *Apfel* → nesprávne, „Chýba člen: der Apfel“. *der apfel* → správne s upozornením na veľké písmeno. *der Apfell* → nesprávne, preklep je zvýraznený. Pri otázke „iron → SK“ je *zelezo* správne s upozornením na diakritiku.

**Scenár C · Bez signálu**
Zapnem režim lietadlo, otvorím appku z plochy, pridám slovo, spracujem ho a odohrám kolo písaním aj kartičkami. Všetko funguje.

**Scenár D · Synchronizácia v oboch smeroch**
Na mobile pridám 3 slová, tag *chémia* a odohrám kolo; na PC medzitým upravím 2 karty a tiež vytvorím tag *Chémia*. Mobil pošle súbor na PC, PC ho zlúči a zlúčený súbor pošle späť. Na oboch zariadeniach sú 3 nové slová, 2 upravené karty, výsledky kola a **jediný** tag *chémia*; nič sa nestratilo ani nezdvojilo a priečinky sedia.

**Scenár E · Pokazený súbor**
Importujem ručne upravený (pokazený) súbor. Appka ho odmietne s vysvetlením a slovník ostane nezmenený.

**Scenár F · Prvé spustenie**
Bez pomoci vyberiem Moje jazyky, pridám slovo, doplním preklad a spustím precvičovanie.

**Scenár G · LLM most**
V Inboxe na PC je 20 slov. **Kopírovať pre LLM** → vložím do svojho LLM → jeho odpoveď (zabalenú v bloku ```) vložím cez **Vložiť z LLM**. Náhľad ukáže 19 kariet a 1 chybný riadok; chybný opravím priamo v texte a uložím všetkých 20. Celé to trvá menej ako 5 minút a Inbox je prázdny.

**Scenár H · Dnes na zopakovanie**
Karta *motýľ* je v priečinku 2 a naposledy hodnotená predvčerom. Dnes je medzi „Dnes na zopakovanie“. V MHD ju precvičím kartičkami; „Vedel som“ ju posunie do priečinka 3 a znova príde o 4 dni. Keď ju v ten deň precvičím ešte raz cez „Precvičiť aj tak“, priečinok sa nezmení.
