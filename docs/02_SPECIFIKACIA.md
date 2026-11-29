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

Priorita: **M** = Must, patrí do odovzdania; **S** = Should, verzia 1 po odovzdaní; **C** = Could, ak zostane čas.

### Slovník

| ID | Požiadavka | Prior. | Story |
| --- | --- | --- | --- |
| F-01 | Používateľ vytvorí kartu s jednou alebo viacerými jazykovými verziami. | M | US-1.1 |
| F-02 | Jazyková verzia môže mať viac správnych tvarov. | M | US-1.2 |
| F-03 | Karta môže mať tagy a poznámku. | M | US-1.3 |
| F-04 | Kartu možno upraviť a zmazať. | M | US-1.4 |
| F-05 | Používateľ si vytvorí vlastný jazyk s kódom a prípadne členmi. | M | US-1.5 |
| F-06 | Aplikácia upozorní na slovo, ktoré už v slovníku je (P-04). | M | US-1.6 |

### Zachytenie a Inbox

| ID | Požiadavka | Prior. | Story |
| --- | --- | --- | --- |
| F-07 | Tlačidlom **+** sa z hlavných obrazoviek uloží len samotné slovo. | M | US-2.1 |
| F-08 | Viac slov sa dá pridať za sebou bez zatvárania okna. | M | US-2.2 |
| F-09 | Navigácia ukazuje počet kariet v Inboxe. | M | US-2.3 |
| F-10 | Karty v Inboxe sa dajú spracovať po jednom. | M | US-2.4 |
| F-11 | Slovo sa dá vyplniť celé hneď pri pridaní. | C | US-2.5 |
| F-12 | Na Androide sa slovo z inej appky uloží cez **Zdieľať → Môj slovník**. | M | US-2.6 |
| F-13 | Ikona / skratka **Nové slovo** otvorí rovno Quick Add (Android plocha, Windows panel úloh). | S | US-2.7 |
| F-14 | Na PC sa slovo z webovej stránky uloží pravým tlačidlom (rozšírenie prehliadača). | C | US-2.8 |

### LLM most

| ID | Požiadavka | Prior. | Story |
| --- | --- | --- | --- |
| F-15 | **Kopírovať pre LLM** skopíruje zadanie a slová z Inboxu. | M | US-9.1 |
| F-16 | **Vložiť z LLM** načíta odpoveď a pred uložením ukáže náhľad. | M | US-9.2 |
| F-17 | Rovnakým formátom sa dá hromadne pridať aj zoznam nových slov. | C | US-9.3 |

### Prehliadanie

| ID | Požiadavka | Prior. | Story |
| --- | --- | --- | --- |
| F-18 | Zoznam kariet ukazuje pri každej karte aj preklady a v hlavičke počet naučených. | M | US-3.1 |
| F-19 | Vyhľadávanie vo všetkých jazykoch, tagoch a poznámkach. | M | US-3.2 |
| F-20 | Filter podľa jazyka a tagu. | M | US-3.3 |
| F-21 | Detail karty s Leitnerovým priečinkom. | M | US-3.4 |
| F-22 | Zakrývanie a odkrývanie prekladov. | S | US-3.5 |

### Precvičovanie

| ID | Požiadavka | Prior. | Story |
| --- | --- | --- | --- |
| F-23 | Kolo sa spustí jedným ťuknutím. | M | US-4.1 |
| F-24 | Klasický režim: zvolený zdrojový → cieľový jazyk. | M | US-4.2 |
| F-25 | Multilanguage Thinking: náhodná dvojica jazykov pri každej otázke (P-07). | M | US-4.3 |
| F-26 | Kolo možno obmedziť na jazyky a tagy. | S | US-4.4 |
| F-27 | Písaná odpoveď sa okamžite vyhodnotí podľa P-03. | M | US-4.5 |
| F-28 | Používateľ môže výsledok opraviť na správny. | M | US-4.6 |
| F-29 | Na konci kola sa zobrazí výsledok, slová na zopakovanie a posuny v Leitnerovi. | M | US-4.7 |
| F-30 | Každý pokus sa uloží ku karte. | M | US-4.8 |
| F-31 | Karty sa opakujú podľa Leitnerovho systému (P-11). | M | US-4.9 |
| F-32 | Appka ukazuje počet kariet „Dnes na zopakovanie“. | M | US-4.10 |
| F-33 | Okrem písania sa dá odpovedať aj kartičkami (otoč a ohodnoť sa). | M | US-4.11 |

### Nastavenia

| ID | Požiadavka | Prior. | Story |
| --- | --- | --- | --- |
| F-34 | Výber a poradie Mojich jazykov, členy pri jazyku. | M | US-5.1 |
| F-35 | Svetlý, tmavý alebo systémový vzhľad. | S | US-5.2 |
| F-36 | Premenovanie, zlúčenie a zmazanie tagov. | C | US-5.3 |

### Dáta, offline a synchronizácia

| ID | Požiadavka | Prior. | Story |
| --- | --- | --- | --- |
| F-37 | Všetky funkcie fungujú bez internetu a bez účtu. | M | US-6.1 |
| F-38 | Aplikácia sa dá nainštalovať na Windows a Android. | M | US-6.2 |
| F-39 | Export celého slovníka do súboru. | M | US-6.3 |
| F-40 | Import zo súboru s voľbou Nahradiť všetko / Zlúčiť. | M | US-6.4 |
| F-41 | Dáta sú od začiatku pripravené na synchronizáciu (ID, čas zmeny, označenie zmazania). | M | US-10.1 |
| F-42 | Ručná synchronizácia medzi PC a mobilom cez súbor. | M | US-10.2 |
| F-43 | Režim vývojára: ukážkové dáta a posun dňa na testovanie a obhajobu. | M | US-8.3 |

## 5. Nefunkčné požiadavky

| ID | Oblasť | Požiadavka | Ako overíme |
| --- | --- | --- | --- |
| NF-01 | Rýchlosť zachytenia | Quick Add od ťuknutia po uloženie ≤ 3 s; z inej appky na Androide 2 ťuknutia. | Stopky, 10 pokusov (fáza 8). |
| NF-02 | Výkon | Vyhľadávanie < 1 s, plynulé posúvanie pri 5 000 kartách. | Testovací slovník s 5 000 kartami. |
| NF-03 | Offline | Všetky funkcie odovzdania fungujú bez siete. | Režim lietadlo. |
| NF-04 | Súkromie | Žiadne dáta neodchádzajú zo zariadenia bez výslovnej akcie používateľa (synchronizácia, LLM most). | Kontrola sieťovej komunikácie v prehliadači. |
| NF-05 | Použiteľnosť | Hlavné akcie najviac na 2 ťuknutia; nový používateľ zvládne základy bez návodu. | Test s 3 ľuďmi, ktorí appku nepoznajú (fáza 8). |
| NF-06 | Prístupnosť | Ovládacie prvky na Androide aspoň 48 × 48 dp, na PC aspoň 44 × 44 px; kontrast podľa WCAG AA. | Kontrola v nástrojoch prehliadača. |
| NF-07 | Kompatibilita | Windows 10/11 s Edge alebo Chrome a Android 10+ s Chrome. iPhone nie je súčasťou verzie 1. | Ručný test na reálnom PC a Androide. |
| NF-08 | Písma | Ľubovoľné Unicode písmo v slovách (diakritika, ß, kana, kandži, azbuka). | Testovacie slová v 6 písmach. |
| NF-09 | Spoľahlivosť | Pri chybe appka nespadne; import aj zlúčenie prebehnú celé alebo vôbec. | Pokazený súbor, plné úložisko, prerušené zlúčenie. |
| NF-10 | Jazyk UI | Rozhranie po slovensky, dátumy `7. 3. 2026`. | Prechod všetkých obrazoviek. |
| NF-11 | Správanie ako Android appka | Nainštalovaná appka sa otvára na celú obrazovku z ikony; systémové tlačidlo / gesto Späť funguje podľa [05, časť 2](05_UI_A_OBRAZOVKY.md#2-navigácia). | Test na reálnom Androide. |
| NF-12 | Synchronizácia | Zlúčenie dvoch slovníkov s 5 000 kartami trvá < 3 s; nič sa nestratí ani nezdvojí (P-12). | Test s vygenerovanými dátami na dvoch zariadeniach. |
| NF-13 | Bezpečnosť | Kód appky nikdy neobsahuje API kľúč ani iné tajomstvo autora (P-14). | Kontrola kódu pred každým zverejnením. |
| NF-14 | Testovateľnosť | Každé pravidlo P-xx je v kóde samostatná funkcia s automatickými testami; testy prechádzajú pred každým uložením do Gitu. | `npm test` ([06, časť 10](06_TECHNICKY_NAVRH.md#10-testovacia-stratégia)). |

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
- Na iPhone nemôže byť webová appka v ponuke Zdieľať (aj preto je verzia 1 pre Android).
- Windows nezobrazuje emoji vlajok, preto jazyky v appke označuje skratka a farba, nie vlajka.
- Rozšírenie pre pravé tlačidlo (verzia 1) funguje na webových stránkach v Edge a Chrome a pri každom slove otvorí novú kartu prehliadača.
- Slovo do Inboxu sa dá pridať aj odkazom (zdieľanie, skratka, rozšírenie). Takýto odkaz vie vytvoriť aj iná stránka; appka však vždy len pridá slovo do Inboxu a ukáže ho s možnosťou **Späť**, nič nezmaže ani neodošle.
- Prehliadač alebo používateľ môže lokálne dáta zmazať; poistkou je druhé zariadenie a export.
- Export aj synchronizačný súbor sú čitateľné a nie sú šifrované.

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
| Q6 | iPhone: ponechať Material dizajn, alebo prispôsobiť iOS? | Rozhodne sa pri iPhone verzii ([05, časť 4.0](05_UI_A_OBRAZOVKY.md#40-android-a-iphone)). | Verzia 2 |

## 11. Denník rozhodnutí

Rozhodnutia v poradí, v akom padli. Ako návrh vznikal, je v [01, časť 12](01_INICIATIVA.md#12-ako-vznikal-návrh).

| # | Rozhodnutie | Dôvod | Kedy |
| --- | --- | --- | --- |
| R-01 | PWA pre Windows a Android, iPhone neskôr | PC je hlavné zariadenie; mobil ešte nie je kúpený a PWA pôjde na oboch systémoch. | prepracovanie po hodnotení |
| R-02 | Dve zariadenia, dve roly: PC pracovisko, mobil do vrecka | Autor trávi väčšinu času na PC. | prepracovanie po hodnotení |
| R-03 | Odpoveď musí byť presná vrátane člena (DE, ES); diakritika a veľké písmená = bod s upozornením | Cieľom je naučiť sa slovo správne napísať (P-03). | prepracovanie po hodnotení |
| R-04 | Leitnerov systém v MVP; karta v priečinku 5 je naučená | Efektívne učenie a denný dôvod otvoriť appku (P-11). | prepracovanie po hodnotení |
| R-05 | Na mobile písanie aj kartičky | Rýchle precvičovanie na cestách. | prepracovanie po hodnotení |
| R-06 | Synchronizácia súborom bez servera; Google Drive možno neskôr, skôr pre iných | Bez nákladov a účtov; autorovi stačí ručná (P-12). | prepracovanie po hodnotení |
| R-07 | LLM most cez schránku, bez API | Žiadne kľúče ani náklady; AI cez API len do budúcna s vlastným kľúčom používateľa (P-13, P-14). | prepracovanie po hodnotení |
| R-08 | Jeden dizajn: Material Design 3 | Prirodzený na Androide, menej práce. | prepracovanie po hodnotení |
| R-09 | Zoznam slov ukazuje preklady, tagy sú v detaile | Význam slova má byť vidieť bez otvárania karty. | prepracovanie po hodnotení |
| R-10 | Pravidlá sú zapísané len v 02 | Jedno miesto na zmenu, dokumenty si neprotirečia. | prepracovanie po hodnotení |
| R-11 | Do priečinka 5 (naučená) len presnou písanou odpoveďou | „Naučené“ má znamenať, že slovo viem napísať správne (P-11). | review a technický návrh |
| R-12 | V hlavičke slovníka počet slov a naučených slov; podrobná analytika neskôr | Pocit knižnice už pri odovzdaní. | review a technický návrh |
| R-13 | React + TypeScript, Vite, Dexie, MUI, Vitest | Najrozšírenejší stack s najlepšou podporou AI; autor JavaScript trochu pozná. Detaily v [06](06_TECHNICKY_NAVRH.md). | review a technický návrh |
| R-14 | Pravidlá majú automatické testy | Zmeny od AI nesmú potichu pokaziť to, čo už fungovalo (NF-14). | review a technický návrh |
| R-15 | Harmonogram na 3 týždne | Termín predmetu ([01, časť 8](01_INICIATIVA.md#8-roadmap)). | review a technický návrh |
| R-16 | ID jazykov, tagov a verzií sú odvodené (kód, názov, karta + jazyk); stav karty a priečinok sa neukladajú | Synchronizácia nesmie vytvárať duplicity ani rozbiť stav karty (P-01, P-12). | nezávislá kontrola |
| R-17 | Karta opúšťa Inbox až s dvoma verziami | Karta s jedným jazykom sa nedá precvičovať a mimo Inboxu by sa stratila (P-01). | nezávislá kontrola |
| R-18 | Leitner posúva len karty, ktoré sú na rade; opravená odpoveď najviac do priečinka 4 | Precvičovanie navyše nesmie skracovať opakovanie a horšia odpoveď nesmie byť výhodnejšia (P-11). | nezávislá kontrola |
| R-19 | P-03 doplnené: čo je diakritika, ß ako ss, zoznamy členov, preklep podľa dĺžky slova, interpunkcia | Pravidlo musí byť jednoznačné pre kód aj testy. | nezávislá kontrola |
| R-20 | Synchronizačný súbor sa na Androide zdieľa ako `.txt` | Chrome nedovolí zdieľať `.json`. | nezávislá kontrola |
| R-21 | Must = odovzdanie; Should a Could až po odovzdaní | Jedna jasná hranica namiesto „minima“ a „verzie 1“ ([04](04_USER_STORIES.md)). | nezávislá kontrola |
| R-22 | Jazyk označuje skratka a farba, nie vlajka | Windows nezobrazuje emoji vlajok. | nezávislá kontrola |
| R-23 | Dlhý zoznam sa vykresľuje virtualizovane; poradie jazykov sa mení šípkami | Plynulosť pri 5 000 kartách (NF-02) bez knižnice na ťahanie. | nezávislá kontrola |
| R-24 | Režim vývojára s ukážkovými dátami a posunom dňa | Leitner sa dá otestovať a na obhajobe ukázať bez čakania 15 dní (US-8.3). | nezávislá kontrola |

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
