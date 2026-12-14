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

- **Slovíčka sú všade a nikde:** zošity, poznámky, screenshoty, história prekladača, a prekladač si nepamätá, čo človek už pozná.
- **Jazykové aplikácie majú cudzí obsah:** pripravené lekcie, nie slová, ktoré človek naozaj stretol, a odborné pojmy (latinčina, chémia) sa do nich nezmestia.
- **Všetko ide cez slovenčinu:** medzi angličtinou, nemčinou a španielčinou nevznikajú priame spojenia.
- **Na zápis nie je čas** a čo si človek zapíše v mobile, nemá na počítači.

## 2. Vízia

> **Môj slovník je moja knižnica slov: všetko, čo som sa naučil a čo sa chcem naučiť, na jednom mieste.**

Podobne ako knižnica hier na Steame: vidím všetky svoje slová, v akých jazykoch ich mám a koľko z nich už mám naučených. Zároveň je to ukážka toho, čo viem, ako človek, ktorý sa učí jazyky, aj ako programátor.

Tri piliere:

| Pilier | Čo znamená |
| --- | --- |
| **Zachyť** | Slovo sa uloží jedným ťuknutím na + a Enterom alebo zdieľaním z inej appky (vo verzii 1 aj pravým tlačidlom na PC). Čaká v Inboxe. |
| **Spracuj** | Na PC sa slovo doplní o verzie v ďalších jazykoch, ručne alebo hromadne cez vlastné LLM (LLM most). |
| **Precvič** | Appka každý deň povie, čo zopakovať (Leitnerov systém), a skúša klasicky aj krížom medzi jazykmi. |

A pod tým všetkým: **Local by default.** Dáta sú v mojom zariadení. Neznamená to, že nikdy neodídu, ale že **nič neodíde bez môjho kliknutia**. Synchronizáciu aj LLM most spúšťam ja a vždy vidím, čo odchádza.

## 3. Prečo vlastná appka, a nie Anki

Anki, Quizlet a podobné nástroje existujú a sú dobré. Napriek tomu staviam vlastnú appku. Slovami autora:

> Chcel som niečo svoje. Učím sa programovať práve preto, aby som si vedel postaviť nástroje presne podľa seba. Inak by som si mohol povedať, že všetko, čo chcem, už na svete je, alebo by som si zaplatil niekoho, kto to spraví za mňa.

Projekt tak spája dve veci naraz: predmet v škole a dlhodobý osobný cieľ.

V praxi sa od Anki líši tým, že je to rýchly zápisník so zachytávaním za pochodu a Inboxom, jedna karta drží všetky jazyky slova a precvičuje sa aj krížom medzi nimi a Inbox sa dá hromadne spracovať cez vlastné LLM.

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

Pre nich by bola pohodlnejšia automatická synchronizácia a AI cez API; sú v roadmape ako možnosť, nie ako cieľ verzie 1. Projekt hodnotí aj **vyučujúci**, ktorý očakáva zrozumiteľný a obhájiteľný návrh.

## 5. Ciele a ako ich zmeriame

**G1 · Zachytiť slovo hneď**
Meriame: 1 ťuknutie na **+**, slovo a Enter, appka odpovie do 0,5 s; z inej appky na Androide 2 ťuknutia (NF-01, E2E test).

**G2 · Mať všetky slová na jednom mieste**
Meriame: karta unesie ľubovoľný počet jazykov, tagy a poznámku; vyhľadanie trvá menej ako 1 sekundu aj pri 5 000 slovách (NF-02).

**G3 · Spracovať Inbox bez námahy**
Meriame: 20 slov z Inboxu spracujem cez LLM most vrátane kontroly do 5 minút (zmerané raz na konci fázy 7).

**G4 · Učiť sa efektívne**
Meriame: appka každý deň sama ukáže, čo zopakovať (Leitner); kolo sa spustí jedným ťuknutím a odpoveď sa vyhodnotí okamžite.

**G5 · Učiť sa presne**
Meriame: odpoveď sa hodnotí presne vrátane členov a každú chybu v diakritike či veľkom písmene appka ukáže (pravidlo P-03 v [02](02_SPECIFIKACIA.md)).

**G6 · Prepájať jazyky medzi sebou**
Meriame: režim Multilanguage Thinking sa pýta medzi ľubovoľnými dvoma jazykmi karty, nielen cez slovenčinu.

**G7 · Rovnaký slovník na PC aj mobile**
Meriame: po synchronizácii sú zmeny z oboch zariadení na oboch; nič sa nestratí ani nezdvojí.

**G8 · Súkromie a offline**
Meriame: všetky funkcie fungujú bez siete a bez účtu (NF-03); žiadne dáta neodchádzajú bez akcie používateľa (NF-04). Oboje overujú E2E testy.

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
| Zoznam s prekladmi a počtom naučených, hľadanie, filtre, detail | Filter precvičovania | iPhone verzia |
| Precvičovanie: klasické aj Multilanguage Thinking, písaním aj kartičkami | Tmavý režim | Moja knižnica so štatistikami, Daily s postavičkami |
| Leitnerov systém a „Dnes na zopakovanie“ | Správa tagov | Streak, denné ciele, achievementy, pripomienky |
| Export, import so zlúčením, ručná synchronizácia | Vyplniť hneď, hromadné pridanie | Výslovnosť, hlasové odpovede |
| Offline, inštalácia na Windows a Android | Na PC zoznam a detail vedľa seba | Skutočný widget, PIN, šifrovanie, Google Play, App Store |
| Režim vývojára: ukážkové dáta a posun dňa | | |

## 7. Kľúčové rozhodnutia

Najdôležitejšie rozhodnutia a ich cena. Všetky rozhodnutia v poradí, ako padli, sú v [denníku v 02](02_SPECIFIKACIA.md#11-denník-rozhodnutí).

| Rozhodnutie | Prečo | Čo za to platíme |
| --- | --- | --- |
| **Webová aplikácia (PWA) pre Windows a Android, iPhone neskôr** | Jeden kód pre PC aj mobil, netreba obchod s appkami ani Mac. | Žiadny skutočný widget; pripomienky by potrebovali server; dáta žijú v prehliadači. |
| **Offline-first, dáta lokálne** | Súkromie, nulové náklady na server, okamžitá odozva. | Synchronizácia sa musí riešiť súborom. |
| **Synchronizácia súborom so zlučovaním, bez servera** | Funguje hneď, zadarmo a bez účtu. | Prenos je zatiaľ ručný. |
| **LLM most cez schránku, bez API** | Žiadne kľúče ani náklady, funguje s akýmkoľvek LLM a používateľ vidí, čo odchádza. | Kopírovanie tam a späť; výsledok treba skontrolovať. |
| **Leitnerov systém už pri odovzdaní** | Najjednoduchšie opakovanie v intervaloch a denný dôvod appku otvoriť. | Menej presný ako pokročilé algoritmy (napr. SM-2). |
| **Presné hodnotenie vrátane členov** | Cieľom je naučiť sa slovo napísať správne. | Je to prísne, preto sa diakritika a veľké písmená len upozornia a bod sa započíta. |
| **React + TypeScript** (Vite, Dexie, MUI) | Najrozšírenejšie, AI ich pozná najlepšie, autor JavaScript trochu pozná. | Treba sa naučiť React; detaily v [06](06_TECHNICKY_NAVRH.md). |
| **Automatické testy pravidiel aj obrazoviek** | Kód píše AI; testy zachytia, keď zmena pokazí niečo, čo už fungovalo, a UI kritériá sa overia bez ručného klikania. | Viac kódu a času v každom behu. |

## 8. Roadmap

**Odovzdanie** (3 týždne) po fázach a v nich po malých behoch: jedno pravidlo alebo jedna story s testami. Dni, pravidlá a stories sú v [06, časť 11](06_TECHNICKY_NAVRH.md#11-poradie-implementácie).

0. **Založenie a technická sonda:** projekt, nasadenie na GitHub Pages, inštalácia a overenie zdieľania, súborov a offline na telefóne a PC
1. **Jadro:** databáza s odvodenými ID, Moje jazyky, pravidlá pre slovník a Leitnera, ukážkové dáta a posun dňa
2. **Slovník:** karty, tvary, tagy, vlastné jazyky, duplicity
3. **Zachytenie:** Quick Add, Inbox, zdieľanie na Androide, inštalácia, prvé E2E testy
4. **Prehliadanie:** zoznam s prekladmi, hľadanie, filtre, detail
5. **Precvičovanie:** hodnotenie odpovede, oba režimy, Leitner, kartičky
6. **Dáta:** export, import so zlúčením, synchronizácia
7. **LLM most**
8. **Doladenie a overenie:** offline, prázdne stavy, chyby, rozloženie na PC, ručné kritériá, scenáre, test s 3 ľuďmi

| Týždeň | Fázy | Kontrolný bod na konci týždňa |
| --- | --- | --- |
| 1. | 0, 1, 2 | sonda prešla, jadro má testy, v nainštalovanej appke sa dajú karty vytvoriť, upraviť a zmazať |
| 2. | 3, 4, 5 | celý cyklus zachyť → spracuj → precvič funguje na telefóne aj PC |
| 3. | 6, 7, 8 | synchronizácia, LLM most, overenie na zariadeniach, príprava na obhajobu |

Deň v pláne je jeden pracovný blok (zhruba 3 až 4 hodiny). Po každej fáze sa do plánu zapíše, kedy bola naozaj hotová. Ak je na kontrolnom bode 2. týždňa sklz viac ako 3 dni, platí **poistka** z 06: za odovzdanie sa presunú kartičky, úpravy textu v náhľade LLM mostu a rozloženie pre PC.

**Verzia 1** (po odovzdaní): druhý stĺpec tabuľky v časti 6.

**Verzia 1.x:** Moja knižnica so štatistikami, streak a denné ciele, pokročilejšie opakovanie (SM-2), výslovnosť.

**Verzia 2:** iPhone, Daily s postavičkami, zvuková výslovnosť, zabezpečenie (PIN, šifrovanie).

**Možno, skôr pre iných používateľov:** automatická synchronizácia cez Google Drive, AI cez API s vlastným kľúčom používateľa, lokálny AI model, Google Play (TWA).

## 9. Riziká

| Riziko | Pravdepodobnosť | Dopad | Čo s tým |
| --- | --- | --- | --- |
| Prehliadač zmaže lokálne dáta (vymazanie dát prehliadača, odinštalovanie) | Nízka až stredná | Vysoký | Žiadosť o trvalé úložisko, kópia na druhom zariadení vďaka synchronizácii, pripomienka exportu. |
| Konflikt pri synchronizácii (tá istá karta upravená na dvoch zariadeniach) | Nízka | Nízky | Vyhrá novšia zmena (P-12); nové slová a pokusy sa nikdy nebijú. |
| LLM vráti chybný preklad alebo člen | Stredná | Stredný | Náhľad pred uložením, upozornenie na podstatné mená v DE a ES bez člena; kontrola je súčasť učenia. |
| Únik API kľúča (pri budúcom AI cez API) | Vysoká, ak by bol kľúč v kóde | Vysoký | Kľúč autora nikdy v kóde; len vlastný kľúč používateľa uložený v jeho zariadení (P-14). |
| Rozsah projektu a sklz v harmonograme (víkendy, iné predmety) | Vysoká | Stredný | Jasná hranica odovzdania (Must), malé behy, kontrolné body každý týždeň, rezerva a poistka v [06, časť 11](06_TECHNICKY_NAVRH.md#11-poradie-implementácie). |
| Na obhajobe nie je čo ukázať z Leitnera (karta je naučená najskôr po ~15 dňoch) | Istá bez prípravy | Stredný | Režim vývojára s ukážkovými dátami a posunom dňa (US-8.3). |
| Synchronizácia vytvorí duplicitné jazyky, tagy alebo verzie | Vysoká pri náhodných ID | Vysoký | Odvodené ID (P-12) a scenár D ako test. |
| Správna odpoveď vyhodnotená ako chyba (iný platný preklad, synonymum) | Stredná | Stredný | Viac tvarov jednej verzie a „Počítať ako správne“. |
| Preplnené UI pri karte s mnohými jazykmi | Stredná | Stredný | Len vyplnené jazyky, Moje jazyky ako čipy, menej podstatné veci pod „Viac“. |
| Telefón sa správa inak, ako plán predpokladá (zdieľanie, súbory, úložisko) | Stredná | Vysoký | Technická sonda v dňoch 1 a 2, ešte pred stavbou funkcií. |

## 10. Kedy je funkcia hotová

- [ ] Spĺňa všetky akceptačné kritériá svojej story v [04](04_USER_STORIES.md).
- [ ] Testy pravidiel a E2E testy tokov, ktorých sa zmena týka, prechádzajú (`npm test`, `npm run test:e2e`).
- [ ] Kritériá označené *(ručne)* sú overené na Androide (Chrome) alebo Windowse (Edge, Chrome).
- [ ] Dodržiava pravidlá v [02](02_SPECIFIKACIA.md) a funguje bez internetu.
- [ ] Texty sú po slovensky, dátumy v tvare `7. 3. 2026`; pri probléme appka ostane funkčná a zobrazí jasnú správu.
- [ ] Dokumentácia je aktuálna; zmena pravidla sa najprv zapíše do 02.

## 11. Spôsob vývoja: s AI podľa špecifikácie

Kód bude vznikať s pomocou AI podľa špecifikácie (po anglicky *spec-driven development*), teda presne podľa týchto dokumentov, nie „od oka“:

1. **Dokumenty sú zadanie:** čo a podľa akých pravidiel (02), ako to vyzerá (05), kedy je čo hotové (04).
2. **Pred prvým riadkom kódu** je hotový technický návrh ([06](06_TECHNICKY_NAVRH.md)) a pokyny pre AI ([CLAUDE.md](../CLAUDE.md)).
3. **Kód vzniká po behoch:** jeden beh je jedno pravidlo alebo jedna story s testami a commitom. AI v ňom číta len story, jej pravidlá a príslušnú časť 06, nie celú dokumentáciu.
4. **Po behu** autor spustí testy, ručne overí len kritériá označené *(ručne)*, odškrtne kritériá v 04 a zmenu uloží do Gitu.
5. **Najprv dokument, potom kód:** zmena pravidla alebo rozhodnutia sa zapíše do dokumentov a až potom do kódu.

## 12. Ako vznikal návrh

Dokumentácia nevznikla naraz, ale v niekoľkých krokoch:

1. **Nápad:** pôvodný dokument „Môj slovník“ s hlavnou myšlienkou (osobný viacjazyčný slovník), Quick Add, precvičovaním, offline prístupom a budúcimi funkciami.
2. **Prvá verzia dokumentácie:** iniciatíva, špecifikácia, epicy, user stories, UI a wireframy, ktoré sa potom prepracovali do súčasnej štruktúry 01 až 05.
3. **Kritické hodnotenie a prepracovanie:** pomenovanie slabých miest a ich riešenie: Leitnerov systém, LLM most, synchronizácia bez servera, zachytávanie mimo appky, presné hodnotenie s členmi, platformy Windows a Android, wireframy pre Android.
4. **Review a technický návrh:** prísnejšie pravidlo pre naučené slová, počet naučených v hlavičke, harmonogram na 3 týždne, automatické testy, technický návrh ([06](06_TECHNICKY_NAVRH.md)) a pokyny pre AI ([CLAUDE.md](../CLAUDE.md)).
5. **Nezávislá kontrola:** celú dokumentáciu skontroloval nezávislý AI review. Opravili sa diery v dátovom modeli pre synchronizáciu, Leitnerov systém, pravidlo hodnotenia, zdieľanie súboru na Androide, rozsah odovzdania a rozpory medzi dokumentmi; pribudli wireframy kartičky a náhľadu LLM mostu.
6. **Hodnotenie repozitára:** po zverejnení na GitHube. Fáza 1 sa rozdelila na malé behy a pravidlá sa presunuli pred obrazovky, ktoré ich potrebujú; pribudla technická sonda, týždenné kontrolné body a porovnanie plánu so skutočnosťou; UI kritériá sú merateľné a overujú ich E2E testy; dokumentácia je kratšia a bez iPhone wireframov.

Konkrétne rozhodnutia z krokov 3 až 6 a ich dôvody sú v [denníku rozhodnutí v 02](02_SPECIFIKACIA.md#11-denník-rozhodnutí).
