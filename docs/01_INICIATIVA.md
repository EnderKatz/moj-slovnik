# 01 · Iniciatíva: Môj slovník

- **Kód:** INI-01
- **Autor:** EnderKatz
- **Stav:** návrh
- **Nadväzujúce dokumenty:** [02 Špecifikácia](02_SPECIFIKACIA.md) · [03 Epicy](03_EPICY.md) · [04 User stories](04_USER_STORIES.md) · [05 UI](05_UI_A_OBRAZOVKY.md) · [06 Technický návrh](06_TECHNICKY_NAVRH.md)

## V skratke

Môj slovník je webová aplikácia pre Windows a Android (iPhone neskôr). Používateľ si do nej ukladá vlastné slová, prepája ich medzi jazykmi a precvičuje ich. Stavia na troch slovách: **zachyť, spracuj, precvič**. PC je pracovisko, mobil je do vrecka. Všetko beží offline a dáta neopustia zariadenie bez kliknutia používateľa.

---

## 1. Situácia dnes

Sedím pri počítači, čítam článok a narazím na *Schadenfreude*. Alebo som vonku a spomeniem si na slovo, ktoré som počul v seriáli. Chcem si ho zapísať, ale zošit z nemčiny mám inde, poznámky v mobile sú rozhádzané a prekladač si nepamätá, čo som hľadal minulý týždeň. Kým sa k slovu dostanem, zabudnem ho.

Takto to vyzerá u väčšiny ľudí, ktorí sa učia viac jazykov alebo odborných pojmov:

- **Slovíčka sú všade a nikde:** zošity, poznámky, screenshoty, história prekladača.
- **Prekladač nemá pamäť:** povie význam, ale nevie, čo už človek pozná.
- **Jazykové aplikácie majú cudzí obsah:** vopred pripravené lekcie, nie slová, ktoré človek naozaj stretol.
- **Všetko ide cez slovenčinu:** medzi angličtinou, nemčinou a španielčinou nevznikajú priame spojenia.
- **Odborné pojmy nemajú kam ísť:** latinčina, chémia alebo biológia sa do bežných aplikácií nezmestia.
- **Na zápis nie je čas:** keď človek slovo stretne, nechce vypĺňať formulár.
- **PC a mobil žijú oddelene:** čo si človek zapíše v mobile, nemá na počítači, a naopak.

## 2. Vízia

> **Môj slovník je moja knižnica slov: všetko, čo som sa naučil a čo sa chcem naučiť, na jednom mieste.**

Podobne ako knižnica hier na Steame: vidím všetky svoje slová, v akých jazykoch ich mám a koľko z nich už mám naučených. Zároveň je to ukážka toho, čo viem, ako človek, ktorý sa učí jazyky, aj ako programátor.

Tri piliere:

| Pilier | Čo znamená |
| --- | --- |
| **Zachyť** | Slovo sa uloží za pár sekúnd, kdekoľvek: tlačidlom + alebo zdieľaním z inej appky (vo verzii 1 aj pravým tlačidlom na PC). Čaká v Inboxe. |
| **Spracuj** | Na PC sa slovo doplní o verzie v ďalších jazykoch, ručne alebo hromadne cez vlastné LLM (LLM most). |
| **Precvič** | Appka každý deň povie, čo zopakovať (Leitnerov systém), a skúša klasicky aj krížom medzi jazykmi. |

A pod tým všetkým: **Local by default.** Dáta sú v mojom zariadení. Neznamená to, že nikdy neodídu, ale že **nič neodíde bez môjho kliknutia**. Synchronizáciu aj LLM most spúšťam ja a vždy vidím, čo odchádza.

## 3. Prečo vlastná appka, a nie Anki

Anki, Quizlet a podobné nástroje existujú a sú dobré. Napriek tomu staviam vlastnú appku. Slovami autora:

> Chcel som niečo svoje. Učím sa programovať práve preto, aby som si vedel postaviť nástroje presne podľa seba. Inak by som si mohol povedať, že všetko, čo chcem, už na svete je, alebo by som si zaplatil niekoho, kto to spraví za mňa.

Projekt tak spája dve veci naraz: predmet v škole a dlhodobý osobný cieľ.

V čom sa Môj slovník od Anki líši v praxi:
- je to rýchly zápisník slov so zachytávaním za pochodu a Inboxom, nie všeobecný nástroj na kartičky,
- jedna karta drží všetky jazyky slova a precvičuje sa aj krížom medzi nimi,
- Inbox sa dá hromadne spracovať cez vlastné LLM,
- je jednoduchý a robený presne na jeden spôsob učenia.

## 4. Pre koho

### Hlavný používateľ: autor

Appka je v prvom rade pre mňa a na začiatku budem pravdepodobne jediný používateľ.

- Učím sa viac jazykov naraz (napríklad angličtinu, nemčinu, španielčinu, japončinu) aj odborné pojmy.
- Väčšinu času trávim na PC s Windowsom. Mobil s Androidom (možno s perom) mám stále pri sebe.
- Potrebujem zachytiť slovo kdekoľvek, aj z inej appky, pohodlne spracovať Inbox na PC, mať slovník a precvičovanie na PC aj na mobile a vidieť, čo všetko som sa už naučil.
- Chcem sa učiť presne: s členmi a so správnou diakritikou.

### Ak by appku používal aj niekto ďalší

- **Laura, 17, gymnazistka:** angličtina, nemčina a latinské názvy na biológiu; potrebuje uložiť slovo počas hodiny a pred písomkou precvičiť jeden predmet.
- **Tomáš, 24, programátor:** japončina popri práci; potrebuje kanu aj romaji a krátke precvičovanie na počítači.
- **Eva, 21, študentka medicíny:** latinské, anglické a slovenské pojmy; potrebuje vlastné „jazyky“ a tagy podľa predmetov.

Pre takýchto používateľov by bolo pohodlnejšie automatické synchronizovanie a AI cez API. Sú v roadmape ako možnosť, nie ako cieľ verzie 1.

### Ďalší, ktorých sa projekt týka

- **Vyučujúci:** hodnotí projekt, očakáva zrozumiteľný a obhájiteľný návrh.

## 5. Ciele a ako ich zmeriame

**G1 · Zachytiť slovo za pár sekúnd**
Meriame: v appke najviac 3 sekundy od ťuknutia na **+** po uloženie; z inej appky na Androide 2 ťuknutia (Zdieľať → Môj slovník).

**G2 · Mať všetky slová na jednom mieste**
Meriame: karta unesie ľubovoľný počet jazykov, tagy a poznámku; vyhľadanie trvá menej ako 1 sekundu aj pri 5 000 slovách.

**G3 · Spracovať Inbox bez námahy**
Meriame: 20 slov z Inboxu spracujem cez LLM most vrátane kontroly do 5 minút.

**G4 · Učiť sa efektívne**
Meriame: appka každý deň sama ukáže, čo zopakovať (Leitner); kolo sa spustí jedným ťuknutím a odpoveď sa vyhodnotí okamžite.

**G5 · Učiť sa presne**
Meriame: odpoveď sa hodnotí presne vrátane členov a každú chybu v diakritike či veľkom písmene appka ukáže (pravidlo P-03 v [02](02_SPECIFIKACIA.md)).

**G6 · Prepájať jazyky medzi sebou**
Meriame: režim Multilanguage Thinking sa pýta medzi ľubovoľnými dvoma jazykmi karty, nielen cez slovenčinu.

**G7 · Rovnaký slovník na PC aj mobile**
Meriame: po synchronizácii sú zmeny z oboch zariadení na oboch; nič sa nestratí ani nezdvojí.

**G8 · Súkromie a offline**
Meriame: všetky funkcie verzie 1 fungujú v režime lietadlo a bez účtu; žiadne dáta neodchádzajú bez akcie používateľa.

**G9 · Intuitívne ovládanie**
Meriame: každá hlavná akcia je najviac na 2 ťuknutia alebo kliknutia; nový používateľ pridá a precvičí slovo bez návodu (test s 3 ľuďmi vo fáze 8, NF-05).

**G10 · Windows a Android**
Meriame: appka sa nainštaluje na Windows (Edge alebo Chrome) aj na Android (Chrome) a správa sa ako bežný program či appka, na Androide vrátane tlačidla Späť.

## 6. Rozsah

Rozsah má dve hranice. **Odovzdanie** sú všetky stories s prioritou Must (rozsah na 3 týždne). **Verzia 1** pridáva po odovzdaní stories Should a Could. Presný zoznam je v [04](04_USER_STORIES.md) v stĺpci *Kedy*.

| ✅ Na odovzdanie | 🔜 Verzia 1 po odovzdaní | ⏳ Neskôr alebo vôbec |
| --- | --- | --- |
| Slovník: jazykové verzie, viac tvarov, tagy, poznámka, vlastné jazyky, duplicity | Ikona „Nové slovo“ na ploche | Automatický preklad v appke (*nikdy, appka nie je prekladač*) |
| Quick Add, Inbox, zdieľanie z inej appky na Androide | Pravé tlačidlo v prehliadači na PC | AI cez API jedným klikom (len s vlastným kľúčom používateľa) |
| LLM most s náhľadom | Zakrývanie prekladov | Automatická synchronizácia (Google Drive), skôr pre iných |
| Zoznam s prekladmi a počtom naučených, hľadanie, filtre, detail | Filter precvičovania | iPhone verzia (wireframy sú pripravené) |
| Precvičovanie: klasické aj Multilanguage Thinking, písaním aj kartičkami | Tmavý režim | Moja knižnica so štatistikami, Daily s postavičkami |
| Leitnerov systém a „Dnes na zopakovanie“ | Správa tagov | Streak, denné ciele, achievementy, pripomienky |
| Export, import so zlúčením, ručná synchronizácia | Vyplniť hneď, hromadné pridanie | Výslovnosť, hlasové odpovede |
| Offline, inštalácia na Windows a Android | Na PC zoznam a detail vedľa seba | Skutočný widget, PIN, šifrovanie, Google Play, App Store |
| Režim vývojára: ukážkové dáta a posun dňa | | |

## 7. Kľúčové rozhodnutia

| Rozhodnutie | Prečo | Čo za to platíme |
| --- | --- | --- |
| **Webová aplikácia (PWA) pre Windows a Android, iPhone neskôr** | Jeden kód pre PC aj mobil; mobil ešte nie je kúpený a appka tak pôjde na oboch systémoch; netreba obchod s appkami ani Mac. | Žiadny skutočný widget; pripomienky by potrebovali server; dáta žijú v prehliadači. |
| **Dve zariadenia, dve roly** | PC je hlavné pracovisko, mobil je stále po ruke; každé je navrhnuté na svoju úlohu. | Treba navrhnúť a otestovať rozloženie pre PC aj pre mobil. |
| **Offline-first, dáta lokálne** | Súkromie, nulové náklady na server, okamžitá odozva. | Synchronizácia sa musí riešiť súborom. |
| **Synchronizácia súborom so zlučovaním, bez servera** | Funguje hneď, zadarmo a bez účtu; rovnaká logika neskôr zvládne aj automatický prenos. | Prenos je zatiaľ ručný. |
| **LLM most cez schránku, bez API** | Žiadne kľúče ani náklady, funguje s akýmkoľvek LLM, používateľ vidí, čo odchádza. | Kopírovanie tam a späť; výsledok treba skontrolovať. |
| **Appka sama neprekladá** | Je to osobný slovník, nie prekladač. | Preklady dodá používateľ alebo jeho LLM. |
| **Leitnerov systém už v MVP** | Najjednoduchšie opakovanie v intervaloch; dáva každý deň dôvod appku otvoriť. | Menej presný ako pokročilé algoritmy (napr. SM-2). |
| **Presné hodnotenie vrátane členov** | Cieľom je naučiť sa slovo napísať správne. | Je to prísnejšie, preto sa chyby v diakritike a veľkých písmenách len upozornia, bod sa započíta. |
| **Jedna karta = jeden význam** | Jednoduchý a pochopiteľný model. | Slová s viacerými významami (*bank*) sú na viacerých kartách. |
| **Všetky jazyky rovnocenné** | Umožňuje Multilanguage Thinking. | Treba pravidlo, ktorá verzia je názov karty (P-05). |
| **Jeden dizajn: Material Design 3** | Prirodzený na Androide, dobrý aj na PC, menej práce. | iPhone verzia bude neskôr potrebovať úpravy ([05, časť 4.0](05_UI_A_OBRAZOVKY.md#40-android-a-iphone)). |
| **React + TypeScript** (Vite, Dexie, MUI) | Najrozšírenejšie, AI ich pozná najlepšie, autor JavaScript trochu pozná. | Treba sa naučiť React; detaily v [06](06_TECHNICKY_NAVRH.md). |
| **Automatické testy pravidiel** | Kód píše AI; testy zachytia, keď zmena pokazí niečo, čo už fungovalo. | Trochu viac kódu a času pri každej story. |

## 8. Roadmap

**Odovzdanie** (3 týždne), po fázach; každá končí otestovaním na Androide aj Windowse. Dni a stories sú v [06, časť 11](06_TECHNICKY_NAVRH.md#11-poradie-implementácie).

0. **Založenie:** projekt, repozitár, nasadenie na GitHub Pages a inštalácia na telefón hneď prvý deň
1. **Jadro:** databáza s odvodenými ID, Moje jazyky, všetky pravidlá P-xx s testami, ukážkové dáta a posun dňa
2. **Slovník:** karty, tvary, tagy, vlastné jazyky, duplicity
3. **Zachytenie:** Quick Add, Inbox, zdieľanie na Androide, inštalácia
4. **Prehliadanie:** zoznam s prekladmi, hľadanie, filtre, detail
5. **Precvičovanie:** Dnes na zopakovanie, oba režimy, hodnotenie, Leitner, kartičky
6. **Dáta:** export, import so zlúčením, synchronizácia
7. **LLM most**
8. **Doladenie a overenie:** offline, prázdne stavy, chyby, rozloženie na PC, scenáre, test s 3 ľuďmi, príprava na obhajobu

**Harmonogram:**

| Týždeň | Fázy | Výsledok |
| --- | --- | --- |
| 1. | 0, 1, 2 | nasadená appka, dáta a všetky pravidlá s testami, slovník |
| 2. | 3, 4, 5 | zachytenie a Inbox, prehliadanie, precvičovanie s Leitnerom |
| 3. | 6, 7, 8 | export, import a synchronizácia, LLM most, doladenie, obhajoba |

Deň v pláne je jeden pracovný blok (zhruba 3 až 4 hodiny). Ak je na konci druhého týždňa sklz viac ako 3 dni, platí **poistka** z [06, časť 11](06_TECHNICKY_NAVRH.md#11-poradie-implementácie): za odovzdanie sa presunú kartičky, úpravy textu v náhľade LLM mostu a rozloženie pre PC.

**Verzia 1** (po odovzdaní): ikona „Nové slovo“, pravé tlačidlo v prehliadači, zakrývanie prekladov, filter precvičovania, tmavý režim, správa tagov, Vyplniť hneď, hromadné pridanie, na PC zoznam a detail vedľa seba.

**Verzia 1.x:** Moja knižnica s podrobnými štatistikami a analytikou (pri odovzdaní je len počet slov a naučených slov), streak a denné ciele, pokročilejšie opakovanie (SM-2), výslovnosť.

**Verzia 2:** iPhone, Daily s postavičkami, zvuková výslovnosť, zabezpečenie (PIN, šifrovanie).

**Možno, skôr pre iných používateľov:** automatická synchronizácia cez Google Drive, AI cez API jedným klikom (s vlastným kľúčom používateľa), lokálny AI model, zverejnenie v Google Play (TWA).

## 9. Riziká

| Riziko | Pravdepodobnosť | Dopad | Čo s tým |
| --- | --- | --- | --- |
| Prehliadač zmaže lokálne dáta (vymazanie dát prehliadača, odinštalovanie) | Nízka až stredná | Vysoký | Žiadosť o trvalé úložisko, kópia na druhom zariadení vďaka synchronizácii, pripomienka exportu. |
| Konflikt pri synchronizácii (tá istá karta upravená na dvoch zariadeniach) | Nízka | Nízky | Vyhrá novšia zmena (P-12); nové slová a pokusy sa nikdy nebijú. |
| LLM vráti chybný preklad alebo člen | Stredná | Stredný | Náhľad pred uložením, upozornenie na podstatné mená v DE a ES bez člena; kontrola je súčasť učenia. |
| Únik API kľúča (pri budúcom AI cez API) | Vysoká, ak by bol kľúč v kóde | Vysoký | Kľúč autora nikdy v kóde; len vlastný kľúč používateľa uložený v jeho zariadení (P-14). |
| Rozsah projektu a sklz v harmonograme (víkendy, iné predmety) | Vysoká | Stredný | Jasná hranica odovzdania (Must), pravidlá hotové hneď v 1. týždni, rezerva a poistka v [06, časť 11](06_TECHNICKY_NAVRH.md#11-poradie-implementácie). |
| Na obhajobe nie je čo ukázať z Leitnera (karta je naučená najskôr po ~15 dňoch) | Istá bez prípravy | Stredný | Režim vývojára s ukážkovými dátami a posunom dňa (US-8.3). |
| Synchronizácia vytvorí duplicitné jazyky, tagy alebo verzie | Vysoká pri náhodných ID | Vysoký | Odvodené ID (P-12) a scenár D ako test. |
| Správna odpoveď vyhodnotená ako chyba (iný platný preklad, synonymum) | Stredná | Stredný | Viac tvarov jednej verzie, „Počítať ako správne“, pridanie odpovede ako ďalšieho tvaru. |
| Preplnené UI pri karte s mnohými jazykmi | Stredná | Stredný | Len vyplnené jazyky, Moje jazyky ako čipy, menej podstatné veci pod „Viac“. |
| Zachytávanie mimo appky na iPhone nefunguje (Apple to webovým appkám nepovoľuje) | Istá, pre iPhone | Nízky vo verzii 1 | Verzia 1 je pre Android; na iPhone ostane **+** v appke a kopírovanie. |

## 10. Kedy je funkcia hotová

- [ ] Spĺňa všetky akceptačné kritériá svojej story v [04](04_USER_STORIES.md).
- [ ] Je vyskúšaná na Androide (Chrome) a na Windowse (Edge alebo Chrome).
- [ ] Funguje bez internetu.
- [ ] Dodržiava pravidlá v [02](02_SPECIFIKACIA.md) (najmä hodnotenie odpovedí a synchronizáciu).
- [ ] Pravidlá, ktorých sa zmena týka, majú automatické testy a `npm test` prechádza.
- [ ] Texty sú po slovensky, dátumy v tvare `7. 3. 2026`.
- [ ] Pri probléme appka ostane funkčná a zobrazí jasnú správu.
- [ ] Dokumentácia je aktuálna; zmena pravidla sa najprv zapíše do 02.

## 11. Spôsob vývoja: s AI podľa špecifikácie

Kód bude vznikať s pomocou AI podľa špecifikácie (po anglicky *spec-driven development*), teda nie náhodne „od oka“, ale presne podľa týchto dokumentov. Postup:

1. **Dokumenty sú zadanie.** Čo appka robí a podľa akých pravidiel (02), ako vyzerá (05), kedy je čo hotové (04).
2. **Pred prvým riadkom kódu** je hotový technický návrh ([06](06_TECHNICKY_NAVRH.md)) a pokyny pre AI ([CLAUDE.md](../CLAUDE.md)): technológie, architektúra, štruktúra kódu a pravidlá práce.
3. **Kód vzniká po fázach** z roadmapy a v rámci nich **po jednej story**.
4. **Pri každej story:** AI navrhne riešenie, napíše kód aj testy pravidiel a stručne vysvetlí, čo urobila. Autor spustí testy, overí akceptačné kritériá (odškrtne ich v 04) a zmenu uloží do Gitu.
5. **Najprv dokument, potom kód.** Keď sa zmení pravidlo alebo rozhodnutie, zapíše sa do dokumentov a až potom do kódu.

Kód vznikne neskôr; táto dokumentácia je prvý krok.

## 12. Ako vznikal návrh

Dokumentácia nevznikla naraz, ale v niekoľkých krokoch:

1. **Nápad:** pôvodný dokument „Môj slovník“ s hlavnou myšlienkou (osobný viacjazyčný slovník), Quick Add, precvičovaním, offline prístupom a budúcimi funkciami.
2. **Prvá verzia dokumentácie:** iniciatíva, špecifikácia, epicy, user stories, UI a wireframy, ktoré sa potom prepracovali do súčasnej štruktúry 01 až 05.
3. **Kritické hodnotenie a prepracovanie:** pomenovanie slabých miest a ich riešenie: Leitnerov systém, LLM most, synchronizácia bez servera, zachytávanie mimo appky, presné hodnotenie s členmi, platformy Windows a Android, wireframy pre Android.
4. **Review a technický návrh:** prísnejšie pravidlo pre naučené slová, počet naučených v hlavičke, harmonogram na 3 týždne, automatické testy, technický návrh ([06](06_TECHNICKY_NAVRH.md)) a pokyny pre AI ([CLAUDE.md](../CLAUDE.md)).
5. **Nezávislá kontrola:** celú dokumentáciu skontroloval nezávislý AI review. Opravili sa diery v dátovom modeli pre synchronizáciu, Leitnerov systém, pravidlo hodnotenia, zdieľanie súboru na Androide, rozsah odovzdania a rozpory medzi dokumentmi; pribudli wireframy kartičky a náhľadu LLM mostu.

Konkrétne rozhodnutia z krokov 3 až 5 a ich dôvody sú v [denníku rozhodnutí v 02](02_SPECIFIKACIA.md#11-denník-rozhodnutí).
