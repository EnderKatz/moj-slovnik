# 04 · User stories

## Ako čítať tento dokument

- Každá story má tvar **Ako** *kto* **chcem** *čo*, **aby** *prečo*.
- Číslo story začína číslom epicu: **US-2.4** = štvrtá story epicu **E2** (pozri [03](03_EPICY.md)).
- Pri story je **priorita** a **odhad** prácnosti (**S** malá, **M** stredná, **L** veľká). **Must** = patrí do odovzdania (rozsah na 3 týždne), **Should** = verzia 1 po odovzdaní, **Could** = ak zostane čas. Stĺpec *Kedy* v prehľade to hovorí priamo.
- **Akceptačné kritériá** sú zaškrtávacie políčka. Pri vývoji sa odškrtávajú, až keď je kritérium overené. Story je hotová, keď sú odškrtnuté všetky.
- Pri kľúčových stories je navyše **príklad** v tvare *Daný stav → Akcia → Výsledok*.

Jediný typ používateľa je **používateľ**, v prvom rade autor, ktorý appku používa na PC (pracovisko) a na mobile s Androidom (do vrecka). Stories US-8.x a US-10.1 sú z pohľadu **autora** projektu.

Pravidlá aplikácie (P-xx) sú zapísané len v [02, časť 7](02_SPECIFIKACIA.md#7-pravidlá-aplikácie); stories na ne iba odkazujú.

## Prehľad

| ID | Názov | Priorita | Odhad | Kedy |
| --- | --- | --- | --- | --- |
| **E1 · Osobný slovník** | | | | |
| US-1.1 | Nové slovo vo viacerých jazykoch | Must | M | odovzdanie |
| US-1.2 | Viac správnych tvarov | Must | S | odovzdanie |
| US-1.3 | Tagy a poznámka | Must | S | odovzdanie |
| US-1.4 | Úprava a zmazanie karty | Must | S | odovzdanie |
| US-1.5 | Vlastný jazyk | Must | S | odovzdanie |
| US-1.6 | Upozornenie na duplicitu | Must | S | odovzdanie |
| **E2 · Zachytenie a Inbox** | | | | |
| US-2.1 | Rýchle pridanie slova tlačidlom + | Must | M | odovzdanie |
| US-2.2 | Viac slov za sebou | Must | S | odovzdanie |
| US-2.3 | Počet slov v Inboxe | Must | S | odovzdanie |
| US-2.4 | Spracovanie Inboxu po jednom | Must | M | odovzdanie |
| US-2.5 | Vyplniť hneď | Could | S | verzia 1 |
| US-2.6 | Zdieľať slovo z inej appky (Android) | Must | M | odovzdanie |
| US-2.7 | Ikona „Nové slovo“ | Should | S | verzia 1 |
| US-2.8 | Pravé tlačidlo v prehliadači na PC | Could | M | verzia 1 |
| **E3 · Prehliadanie a vyhľadávanie** | | | | |
| US-3.1 | Zoznam kariet | Must | M | odovzdanie |
| US-3.2 | Vyhľadávanie | Must | M | odovzdanie |
| US-3.3 | Filtre jazyk a tag | Must | S | odovzdanie |
| US-3.4 | Detail karty | Must | S | odovzdanie |
| US-3.5 | Zakrývanie prekladov | Should | S | verzia 1 |
| **E4 · Precvičovanie a Leitner** | | | | |
| US-4.1 | Precvičovanie jedným ťuknutím | Must | S | odovzdanie |
| US-4.2 | Klasický režim | Must | M | odovzdanie |
| US-4.3 | Multilanguage Thinking | Must | M | odovzdanie |
| US-4.4 | Filter precvičovania | Should | S | verzia 1 |
| US-4.5 | Vyhodnotenie odpovede | Must | M | odovzdanie |
| US-4.6 | Oprava vyhodnotenia | Must | S | odovzdanie |
| US-4.7 | Výsledok kola | Must | S | odovzdanie |
| US-4.8 | História pokusov | Must | S | odovzdanie |
| US-4.9 | Leitnerov systém | Must | M | odovzdanie |
| US-4.10 | Dnes na zopakovanie | Must | S | odovzdanie |
| US-4.11 | Kartičky | Must | S | odovzdanie |
| **E5 · Nastavenia a moje jazyky** | | | | |
| US-5.1 | Moje jazyky | Must | M | odovzdanie |
| US-5.2 | Tmavý režim | Should | S | verzia 1 |
| US-5.3 | Správa tagov | Could | S | verzia 1 |
| **E6 · Offline, export a import** | | | | |
| US-6.1 | Bez internetu a bez účtu | Must | M | odovzdanie |
| US-6.2 | Inštalácia na plochu | Must | S | odovzdanie |
| US-6.3 | Export slovníka | Must | S | odovzdanie |
| US-6.4 | Import slovníka | Must | M | odovzdanie |
| **E7 · UX a spoľahlivosť** | | | | |
| US-7.1 | Prázdne stavy | Must | S | odovzdanie |
| US-7.2 | Chyby bez pádu | Must | S | odovzdanie |
| US-7.3 | Mobil aj počítač | Must | M | odovzdanie |
| **E8 · Zverejnenie a dokumentácia** | | | | |
| US-8.1 | Zverejnenie cez odkaz | Must | S | odovzdanie |
| US-8.2 | Dokumentácia na obhajobu | Must | M | odovzdanie |
| US-8.3 | Ukážkové dáta a posun dňa | Must | S | odovzdanie |
| **E9 · LLM most** | | | | |
| US-9.1 | Kopírovať pre LLM | Must | S | odovzdanie |
| US-9.2 | Vložiť z LLM s náhľadom | Must | M | odovzdanie |
| US-9.3 | Hromadné pridanie nových slov | Could | S | verzia 1 |
| **E10 · Synchronizácia** | | | | |
| US-10.1 | Dáta pripravené na synchronizáciu | Must | S | odovzdanie |
| US-10.2 | Ručná synchronizácia PC ↔ mobil | Must | M | odovzdanie |

**Na odovzdanie:** 40 stories (Must). **Po odovzdaní, vo verzii 1:** 8 stories (Should a Could) a na PC zoznam s detailom vedľa seba (rozšírenie US-7.3).

---

## E1 · Osobný slovník

### US-1.1 · Nové slovo vo viacerých jazykoch
`Must` · `M`

> Ako používateľ chcem vytvoriť slovo a zapísať ho vo viacerých jazykoch, aby som mal všetky jeho verzie pokope.

- [ ] Formulár ponúka Moje jazyky ako čipy so skratkou a farbou jazyka; ťuknutím na čip pribudne pole pre daný jazyk.
- [ ] Cez „+ jazyk“ sa dá pridať aj jazyk mimo Mojich jazykov.
- [ ] Zobrazujú sa len pridané jazyky, nie prázdne polia pre všetky.
- [ ] Bez aspoň jednej vyplnenej verzie sa karta neuloží a zobrazí sa hláška.
- [ ] Jeden jazyk je na karte najviac raz.
- [ ] Text prijme akékoľvek písmo (diakritika, ß, kana, kandži, azbuka).
- [ ] Pri jazykoch s povinným členom (DE, ES) pole pripomenie, že podstatné mená sa zapisujú s členom (*der Apfel*, *la manzana*), pozri P-03.
- [ ] Uložená karta je v zozname aj po zatvorení prehliadača.

### US-1.2 · Viac správnych tvarov
`Must` · `S`

> Ako používateľ chcem k jazykovej verzii pridať ďalšie správne tvary, aby som mohol mať napríklad *りんご* aj *ringo* alebo dve rovnocenné slová.

- [ ] Verzia má hlavný tvar a voliteľné ďalšie tvary.
- [ ] V precvičovaní platí ktorýkoľvek tvar ako správna odpoveď.
- [ ] V zozname aj v detaile sa tvary zobrazujú oddelené „/“.

### US-1.3 · Tagy a poznámka
`Must` · `S`

> Ako používateľ chcem kartu označiť tagmi a pridať poznámku, aby som slová triedil podľa tém a pamätal si, kde som ich stretol.

- [ ] Pri písaní tagu sa našepkávajú existujúce tagy; Enter vytvorí nový.
- [ ] Karta môže mať ľubovoľný počet tagov, každý sa dá odobrať krížikom.
- [ ] *Chémia* a *chémia* je ten istý tag.
- [ ] Poznámka je nepovinná (napr. príklad vety alebo kde som slovo videl).

### US-1.4 · Úprava a zmazanie karty
`Must` · `S`

> Ako používateľ chcem kartu upraviť alebo zmazať, aby som opravil chybu alebo sa zbavil zbytočného slova.

- [ ] Úprava otvorí rovnaký formulár s vyplnenými údajmi; zmenu hneď vidno v detaile aj v zozname.
- [ ] Jazykovú verziu možno z karty odobrať.
- [ ] Zmazanie chce potvrdenie a zmaže aj históriu pokusov karty.
- [ ] Po zmazaní sa na pár sekúnd zobrazí **Späť**.

### US-1.5 · Vlastný jazyk
`Must` · `S`

> Ako používateľ chcem vytvoriť vlastný „jazyk“, napríklad latinčinu alebo chemické značky, aby som slovník využil aj na školské predmety.

- [ ] Vlastný jazyk má názov, kód (2 až 4 písmená, napr. *LAT*), farbu a voliteľne zoznam členov (P-03).
- [ ] Kód je jedinečný; rovnaký kód vytvorený na dvoch zariadeniach je po synchronizácii ten istý jazyk (P-12).
- [ ] Správa sa ako každý iný jazyk: formulár, filtre, precvičovanie.
- [ ] Pred zmazaním používaného vlastného jazyka aplikácia povie, koľkých kariet sa to týka.

### US-1.6 · Upozornenie na duplicitu
`Must` · `S`

> Ako používateľ chcem vedieť, že slovo už mám, aby som ho nemal v slovníku dvakrát.

- [ ] Duplicita sa hľadá podľa P-04, aj pri rýchlom zachytení bez jazyka.
- [ ] Pri ručnom pridaní hláška ponúkne „Otvoriť existujúce“ alebo „Uložiť ako novú kartu“ (pre iný význam, napr. *bank*).
- [ ] Pri zdieľaní sa slovo uloží vždy a hláška duplicitu len oznámi (US-2.6).

---

## E2 · Zachytenie a Inbox

### US-2.1 · Rýchle pridanie slova tlačidlom +
`Must` · `M`

> Ako používateľ chcem jedným ťuknutím uložiť len samotné slovo, aby som ho zachytil hneď a doplnil neskôr.

- [ ] Tlačidlo **+** je vpravo dole na obrazovkách Slovník, Inbox a Nastavenia a nezakrýva poslednú kartu.
- [ ] Ťuknutie otvorí okno odspodu s jedným poľom; kurzor je v ňom a klávesnica sa otvorí sama.
- [ ] Enter alebo **Uložiť** zapíše slovo do Inboxu; prázdne pole sa neuloží.
- [ ] Po uložení sa zobrazí „*Ferrum* uložené do Inboxu“ s tlačidlom **Späť**.
- [ ] Okno sa zavrie krížikom, potiahnutím dole alebo klávesom Esc.
- [ ] Na počítači je tlačidlo **+ Nové slovo** v bočnom paneli a okno otvorí aj klávesová skratka **N**.
- [ ] Celé to trvá najviac 3 sekundy.

**Príklad**
*Daný stav:* som v zozname slov na mobile.
*Akcia:* ťuknem na **+**, napíšem *Ferrum*, stlačím Enter.
*Výsledok:* zobrazí sa hláška o uložení, na záložke Inbox pribudne 1 a okno ostane otvorené pre ďalšie slovo.

### US-2.2 · Viac slov za sebou
`Must` · `S`

> Ako používateľ chcem pridať viac slov bez zatvárania okna, aby som rýchlo prepísal slovíčka z učebnice.

- [ ] Po uložení sa pole vyprázdni a kurzor v ňom ostane.
- [ ] Okno ukazuje, koľko slov som v tejto dávke pridal.

### US-2.3 · Počet slov v Inboxe
`Must` · `S`

> Ako používateľ chcem vidieť, koľko slov čaká, aby som na ne nezabudol.

- [ ] Záložka Inbox ukazuje počet nespracovaných kariet; pri nule sa číslo skryje.
- [ ] Počet sa zmení hneď po pridaní alebo spracovaní.

### US-2.4 · Spracovanie Inboxu po jednom
`Must` · `M`

> Ako používateľ chcem slová v Inboxe spracovať jedno po druhom, aby to išlo rýchlo a bez hľadania.

- [ ] Inbox zoradí slová od najstaršieho a ukáže dátum pridania.
- [ ] Ťuknutím na slovo sa otvorí formulár karty s už zapísaným textom; zvolím jeho jazyk a doplním preklady a tagy.
- [ ] **Uložiť a ďalšie →** uloží kartu a otvorí ďalšie slovo z Inboxu.
- [ ] Karta opustí Inbox, keď má aspoň dve jazykové verzie (P-01). Pri karte v Inboxe je vidieť, čo jej chýba: *bez jazyka* alebo *chýba preklad*.
- [ ] Slovo z Inboxu sa dá zmazať (napr. preklep).
- [ ] Prázdny Inbox zobrazí „Všetko spracované 🎉“.
- [ ] Inbox ponúka aj hromadné spracovanie cez LLM most (US-9.1, US-9.2).

**Príklad**
*Daný stav:* v Inboxe sú 3 slová, prvé je *Ferrum*.
*Akcia:* otvorím *Ferrum*, zvolím *Latinčina*, pridám EN *iron* a SK *železo*, ťuknem na **Uložiť a ďalšie →**.
*Výsledok:* *Ferrum* je v slovníku, Inbox ukazuje 2 a otvorilo sa druhé slovo.

### US-2.5 · Vyplniť hneď
`Could` · `S`

> Ako používateľ chcem slovo vyplniť celé hneď pri pridaní, keď mám práve čas.

- [ ] V okne Quick Add je odkaz „Vyplniť hneď →“, ktorý otvorí celý formulár so zapísaným textom.
- [ ] Karta uložená s jazykom sa do Inboxu nedostane.

### US-2.6 · Zdieľať slovo z inej appky (Android)
`Must` · `M`

> Ako používateľ chcem označiť slovo v ktorejkoľvek appke a cez Zdieľať ho poslať do Inboxu, aby som ho nemusel prepisovať.

- [ ] Nainštalovaná appka sa na Androide zobrazí v ponuke **Zdieľať** ako „Môj slovník“.
- [ ] Zdieľaný text sa uloží rovno do Inboxu a zobrazí sa hláška s tlačidlami **Upraviť** a **Späť**.
- [ ] Ak je slovo duplicitné, hláška to len oznámi, bez ďalšieho okna (P-04).
- [ ] Appka prečíta text z ktoréhokoľvek poľa, ktoré zdieľajúca appka pošle (text, názov alebo odkaz).
- [ ] Od označenia textu stačia 2 ťuknutia (Zdieľať, Môj slovník).
- [ ] Ak zdieľam celú vetu, uloží sa celá a v Inboxe ju môžem skrátiť.
- [ ] Funguje aj offline.

**Príklad**
*Daný stav:* čítam článok v Chrome na Androide.
*Akcia:* označím *Ferrum*, ťuknem **Zdieľať → Môj slovník**.
*Výsledok:* zobrazí sa „*Ferrum* uložené do Inboxu“ a na záložke Inbox pribudne 1.

### US-2.7 · Ikona „Nové slovo“
`Should` · `S`

> Ako používateľ chcem mať ikonu „Nové slovo“ hneď po ruke, aby som slovo zapísal jedným ťuknutím bez hľadania appky.

- [ ] **Android:** po podržaní ikony appky sa ukáže skratka **Nové slovo**; dá sa pripnúť na plochu ako samostatná ikona.
- [ ] **Windows:** skratka **Nové slovo** je v ponuke po kliknutí pravým tlačidlom na ikonu appky v paneli úloh a v ponuke Štart.
- [ ] Skratka otvorí appku rovno v okne Quick Add s fokusom v poli. Či sa klávesnica otvorí sama, závisí od Androidu a overí sa na telefóne.
- [ ] Skutočný widget na ploche nie je súčasťou (vie ho len natívna appka).

### US-2.8 · Pravé tlačidlo v prehliadači na PC
`Could` · `M`

> Ako používateľ chcem na PC označiť slovo na webovej stránke a cez pravé tlačidlo ho pridať do Inboxu, aby som nemusel prepínať okná.

- [ ] Malé vlastné rozšírenie pre Edge a Chrome pridá do ponuky pravého tlačidla položku **Pridať do Inboxu** (len pri označenom texte).
- [ ] Slovo sa uloží do Inboxu appky v tom istom počítači a zobrazí sa potvrdenie.
- [ ] Rozšírenie neposiela text nikam inam.
- [ ] V iných programoch (Word, PDF) funguje Ctrl+C a v appke **N** a Ctrl+V.

---

## E3 · Prehliadanie a vyhľadávanie

### US-3.1 · Zoznam kariet
`Must` · `M`

> Ako používateľ chcem vidieť všetky svoje slová, aby som mal prehľad o svojej slovnej zásobe.

- [ ] Riadok ukazuje názov karty (P-05), skratky jej jazykov a pod nimi preklady, napr. *ferrum · iron · das Eisen*.
- [ ] Dlhý riadok prekladov sa skráti s „…“; tagy sú v detaile karty.
- [ ] Pri zapnutom **Zakryť preklady** (US-3.5) sa riadok s prekladmi skryje.
- [ ] Zoradenie: najnovšie (predvolené) alebo abecedne.
- [ ] Hore je počet kariet a koľko z nich je naučených (priečinok 5), napr. „248 slov · 61 naučených“. Podrobné štatistiky prídu neskôr (Moja knižnica).
- [ ] Posúvanie je plynulé aj pri 5 000 kartách.
- [ ] Slová z Inboxu v zozname nie sú.

### US-3.2 · Vyhľadávanie
`Must` · `M`

> Ako používateľ chcem nájsť slovo v akomkoľvek jazyku, aby som rýchlo zistil, či ho mám a čo znamená.

- [ ] Hľadá sa vo všetkých tvaroch všetkých verzií, v tagoch aj poznámke.
- [ ] Veľkosť písmen a diakritika nehrajú rolu (*zelezo* nájde *železo*).
- [ ] Výsledky sa ukazujú počas písania, do 1 sekundy aj pri 5 000 kartách.
- [ ] Na počítači sa do hľadania dostanem klávesom **/**.
- [ ] Ak sa nič nenájde, ponúkne sa „Pridať *hľadaný text* ako nové slovo“.

### US-3.3 · Filtre jazyk a tag
`Must` · `S`

> Ako používateľ chcem filtrovať podľa jazyka a tagu, aby som videl napríklad len nemecké slová o jedle.

- [ ] Filter jazyka ukáže karty, ktoré majú verziu v danom jazyku.
- [ ] Filter tagu ukáže karty s daným tagom.
- [ ] Filtre a hľadanie sa kombinujú; vidím počet výsledkov.
- [ ] „Všetky“ filter zruší.

### US-3.4 · Detail karty
`Must` · `S`

> Ako používateľ chcem otvoriť kartu, aby som videl všetko, čo k slovu mám.

- [ ] Detail ukazuje všetky verzie (aj s ďalšími tvarmi), tagy, poznámku a dátum pridania.
- [ ] Ukazuje aj Leitnerov priečinok a ďalšie opakovanie (napr. „priečinok 3 z 5 · znova o 4 dni“), pri priečinku 4 aj „Na naučenie ju raz napíš presne“, a stručnú históriu: počet pokusov, úspešnosť.
- [ ] Z detailu sa dá kartu upraviť alebo zmazať.
- [ ] Ťuknutie na tag otvorí zoznam kariet s týmto tagom.

### US-3.5 · Zakrývanie prekladov
`Should` · `S`

> Ako používateľ chcem preklady zakryť a odkrývať, aby som sa mohol učiť ako zo zošita.

- [ ] Prepínač „Zakryť preklady“ nechá viditeľnú len verziu, ktorá je názvom karty (P-05).
- [ ] Ťuknutím na zakrytú verziu sa odkryje len tá.
- [ ] Prepínač funguje v detaile aj v celom zozname.

---

## E4 · Precvičovanie a Leitner

### US-4.1 · Precvičovanie jedným ťuknutím
`Must` · `S`

> Ako používateľ chcem začať precvičovať jedným ťuknutím, aby som sa mohol učiť hneď.

- [ ] Záložka **Precvičiť** ukazuje počet kariet **Dnes na zopakovanie** (US-4.10) a veľké tlačidlo **Začať** s posledným režimom, spôsobom odpovede a filtrom.
- [ ] Kolo má najviac zvolený počet otázok (5 / 10 / 20, predvolene 10); zvyšné karty na dnes ostanú na ďalšie kolo.
- [ ] Do kola idú len karty podľa P-02.
- [ ] Ak takých kariet nie je dosť, appka povie, koľko chýba, a ponúkne cestu do slovníka alebo Inboxu.
- [ ] Kolo sa dá kedykoľvek ukončiť; zodpovedané otázky ostanú uložené.

### US-4.2 · Klasický režim
`Must` · `M`

> Ako používateľ chcem dostať slovo v jednom jazyku a napísať ho v inom, aby som si precvičil preklad.

- [ ] Zvolím zdrojový a cieľový jazyk (napr. SK → DE).
- [ ] Otázka ukáže slovo a skratku cieľového jazyka: „*jablko* → DE“.
- [ ] Vyberajú sa len karty s oboma zvolenými jazykmi.
- [ ] Pole na odpoveď je aktívne hneď; Enter odpoveď potvrdí.

### US-4.3 · Multilanguage Thinking
`Must` · `M`

> Ako používateľ chcem, aby aplikácia náhodne miešala jazyky, aby som si vytváral spojenia medzi cudzími jazykmi priamo, nie cez slovenčinu.

- [ ] Pri každej otázke sa náhodne vyberie zdrojový a cieľový jazyk spomedzi verzií karty.
- [ ] Zdrojový a cieľový jazyk nie sú nikdy rovnaké.
- [ ] Pri filtri jazykov sa vyberá len z nich.
- [ ] Rovnaká dvojica jazykov nejde viac ako dvakrát za sebou, ak to karty dovolia.

**Príklad**
*Daný stav:* karta *jablko* má SK, EN, DE, ES a JP.
*Akcia:* spustím Multilanguage Thinking.
*Výsledok:* môžem dostať napr. „*Apfel* → EN“ (správne: *apple*) alebo „*manzana* → JP“ (správne: *りんご* aj *ringo*).

### US-4.4 · Filter precvičovania
`Should` · `S`

> Ako používateľ chcem precvičovať len vybrané jazyky alebo tagy, aby som sa pripravil napríklad na písomku z chémie.

- [ ] Pred začatím môžem zvoliť jazyky a tagy.
- [ ] Vidím, koľko kariet filtru vyhovuje.
- [ ] Voľba **Len dnešné opakovanie** (predvolené) alebo **Všetky karty** (napr. pred písomkou). Správne odpovede na karty, ktoré nie sú na rade, priečinok nemenia (P-11).
- [ ] Posledný filter sa zapamätá.

### US-4.5 · Vyhodnotenie odpovede
`Must` · `M`

> Ako používateľ chcem hneď vedieť, či som odpovedal správne a presne, aby som sa slovo naučil písať správne.

- [ ] Písaná odpoveď sa vyhodnotí presne podľa pravidla **P-03** v [02](02_SPECIFIKACIA.md#p-03--hodnotenie-odpovede) (členy, diakritika, veľké písmená).
- [ ] Výsledok sa zobrazí okamžite: správne (zelená), správne s upozornením (žltá, s textom, čo opraviť), nesprávne (červená, so správnou odpoveďou, zvýrazneným rozdielom a dôvodom, ak ho appka pozná).
- [ ] Po vyhodnotení vidím všetky verzie karty a tlačidlo **Ďalej** (aj Enter).
- [ ] Tlačidlo **Neviem** je vždy po ruke.

**Príklad**
*Daný stav:* otázka „*jablko* → DE“, správne je *der Apfel*.
*Akcia a výsledok:* *Apfel* → nesprávne, „Chýba člen: der Apfel“. *der apfel* → správne s upozornením na veľké písmeno. *der Apfell* → nesprávne, písmeno navyše je zvýraznené.

### US-4.6 · Oprava vyhodnotenia
`Must` · `S`

> Ako používateľ chcem označiť odpoveď za správnu, keď poznám iný platný preklad, aby ma aplikácia zbytočne netrestala.

- [ ] Pri nesprávnej odpovedi je tlačidlo **Počítať ako správne** (napr. pri inom platnom preklade).
- [ ] Oprava nastaví pri pokuse príznak *opravený*; platný výsledok je potom *správne* a v Leitnerovi posunie kartu najviac do priečinka 4 (P-03, P-11).

### US-4.7 · Výsledok kola
`Must` · `S`

> Ako používateľ chcem na konci vidieť, ako mi to išlo, aby som vedel, čo zopakovať.

- [ ] Počet správnych, správnych s upozornením a nesprávnych odpovedí a úspešnosť v % (upozornenie sa počíta ako správne).
- [ ] Zoznam slov na zopakovanie (nesprávne aj s upozornením) so správnym zápisom.
- [ ] Koľko kariet sa posunulo vyššie a koľko sa vrátilo do priečinka 1.
- [ ] Tlačidlá **Zopakovať chybné** a **Nové kolo**.

### US-4.8 · História pokusov
`Must` · `S`

> Ako používateľ chcem mať pri každom slove záznam svojich odpovedí, aby som videl, čo už ovládam a kde sa mýlim.

- [ ] Každá odpoveď sa uloží ako pokus: karta, zdrojový a cieľový jazyk, spôsob (písanie / kartička), odpoveď, výsledok, čas a zariadenie.
- [ ] Detail karty ukazuje súhrn pokusov (US-3.4).
- [ ] História je súčasťou exportu (US-6.3).

### US-4.9 · Leitnerov systém
`Must` · `M`

> Ako používateľ chcem, aby appka sama určila, kedy mám ktoré slovo zopakovať, aby som sa učil efektívne a nezabúdal.

- [ ] Každá karta v precvičovaní je v jednom z 5 priečinkov a posúva sa podľa pravidla **P-11** v [02](02_SPECIFIKACIA.md#p-11--leitnerov-systém).
- [ ] Priečinok sa nikde neukladá, vždy sa vypočíta z histórie pokusov.
- [ ] Detail karty ukazuje priečinok a ďalšie opakovanie (US-3.4).
- [ ] Karta v priečinku 5 sa počíta ako naučená. Dostane sa tam len presnou písanou odpoveďou; kartičky, odpovede s upozornením a opravené odpovede ju posunú najviac do priečinka 4 (P-11).
- [ ] Správna odpoveď na kartu, ktorá nie je na rade, priečinok nemení; nesprávna ju vždy vráti do priečinka 1 (P-11).

**Príklad**
*Daný stav:* karta *motýľ* je v priečinku 2, naposledy hodnotená predvčerom, teda dnes je na rade.
*Akcia:* dnes odpoviem správne.
*Výsledok:* karta je v priečinku 3 a znova príde o 4 dni. Keby som odpovedal nesprávne, vráti sa do priečinka 1 a príde zajtra.

### US-4.10 · Dnes na zopakovanie
`Must` · `S`

> Ako používateľ chcem po otvorení appky vidieť, koľko slov mám dnes zopakovať, aby som mal každý deň jasný dôvod sa učiť.

- [ ] Záložka **Precvičiť** a na PC bočný panel ukazujú počet kariet na dnešné opakovanie.
- [ ] **Začať** spustí práve tieto karty (po kolách podľa zvoleného počtu otázok).
- [ ] Keď je dnes všetko zopakované, appka to povie a ponúkne **Precvičiť aj tak**.

### US-4.11 · Kartičky
`Must` · `S`

> Ako používateľ chcem na mobile precvičovať rýchlo aj bez písania: pozriem sa na slovo, otočím kartičku a sám sa ohodnotím.

- [ ] Pred začatím kola sa dá zvoliť **Odpovedám: Písaním / Kartičkami**; voľba sa zapamätá zvlášť pre mobil a PC.
- [ ] Kartička ukáže slovo a cieľový jazyk; ťuknutím (na PC medzerníkom) sa otočí a ukáže správnu odpoveď so všetkými verziami.
- [ ] Tlačidlá **Vedel som** / **Nevedel som** zapíšu pokus a posunú kartu v Leitnerovi podľa P-11: „Vedel som“ najviac do priečinka 4, do priečinka 5 vedie len presná písaná odpoveď.
- [ ] V histórii je pri pokuse vidieť, či bol písaný, alebo len ohodnotený na kartičke.

---

## E5 · Nastavenia a moje jazyky

### US-5.1 · Moje jazyky
`Must` · `M`

> Ako používateľ chcem vybrať jazyky, ktoré sa učím, aby som ich pri každom slove nemusel hľadať v dlhom zozname.

- [ ] Pri prvom spustení appka ponúkne výber Mojich jazykov (dá sa preskočiť).
- [ ] Jazyky sa vyberajú zo zabudovaného zoznamu s vyhľadávaním; dá sa pridať aj vlastný (US-1.5).
- [ ] Poradie sa mení šípkami hore a dole; prvý jazyk určuje názov karty (P-05).
- [ ] Moje jazyky sa ponúkajú vo formulári, filtroch aj precvičovaní.
- [ ] Každý jazyk má všade rovnakú skratku a farbu (emoji vlajky sa nepoužívajú, Windows ich nezobrazuje).
- [ ] Pri jazyku sa dá upraviť **zoznam členov**; predvolene nemčina (*der, die, das*) a španielčina (*el, la, los, las*), pozri P-03.

### US-5.2 · Tmavý režim
`Should` · `S`

> Ako používateľ chcem tmavý vzhľad, aby ma pri večernom učení neoslňoval displej.

- [ ] Voľby: Svetlý / Tmavý / Podľa systému (predvolené).
- [ ] Voľba sa zapamätá a platí všade.
- [ ] Kontrast textu je dostatočný v oboch režimoch.

### US-5.3 · Správa tagov
`Could` · `S`

> Ako používateľ chcem tagy premenovať a mazať, aby som v nich mal poriadok.

- [ ] Pri každom tagu vidím počet kariet.
- [ ] Premenovanie sa prejaví všade; premenovanie na existujúci tag ich zlúči.
- [ ] Zmazanie tagu chce potvrdenie; karty ostanú.

---

## E6 · Offline, export a import

### US-6.1 · Bez internetu a bez účtu
`Must` · `M`

> Ako používateľ chcem appku používať bez internetu a bez registrácie, aby som sa mohol učiť kdekoľvek a moje dáta ostali u mňa.

- [ ] Po prvom načítaní fungujú všetky funkcie verzie 1 aj v režime lietadlo.
- [ ] Nie je žiadna registrácia ani prihlasovanie.
- [ ] Dáta slovníka sa neposielajú na žiadny server.
- [ ] Appka požiada prehliadač o trvalé úložisko.

### US-6.2 · Inštalácia na plochu
`Must` · `S`

> Ako používateľ chcem mať appku na ploche, aby som ju otváral ako bežnú aplikáciu.

- [ ] **Android:** Chrome ponúkne **Inštalovať aplikáciu**; appka sa potom zobrazí medzi ostatnými aplikáciami a v zozname posledných aplikácií.
- [ ] **Windows:** inštalácia cez Edge alebo Chrome; appka sa otvára vo vlastnom okne a je v ponuke Štart.
- [ ] Nainštalovaná sa otvára na celú obrazovku s vlastnou ikonou a názvom.
- [ ] V Nastaveniach je krátky návod na inštaláciu pre daný prehliadač.

### US-6.3 · Export slovníka
`Must` · `S`

> Ako používateľ chcem slovník uložiť do súboru, aby som o neho neprišiel a mohol ho preniesť.

- [ ] Nastavenia → **Exportovať** vytvorí súbor so slovníkom: na PC sa stiahne `moj-slovnik_RRRR-MM-DD.json`, na Androide sa otvorí systémové zdieľanie so súborom `.txt` s rovnakým obsahom (Chrome nedovolí zdieľať `.json`).
- [ ] Súbor obsahuje karty (aj z Inboxu), verzie, jazyky z databázy (Moje jazyky aj vlastné), tagy, históriu pokusov a verziu formátu; lokálne nastavenia (vzhľad, ID zariadenia) nie.
- [ ] Ak zdieľanie súboru nie je dostupné, súbor sa stiahne.
- [ ] V Nastaveniach vidím dátum posledného exportu a synchronizácie; pripomienka podľa P-10.
- [ ] Pri exporte je upozornenie, že súbor nie je šifrovaný.

### US-6.4 · Import slovníka
`Must` · `M`

> Ako používateľ chcem slovník načítať zo súboru, aby som obnovil dáta alebo ich preniesol z mobilu na počítač.

- [ ] Nastavenia → **Importovať** otvorí výber súboru (`.json` aj `.txt`).
- [ ] Import sa správa podľa pravidla P-08: súbor sa najprv celý overí, pokazený alebo cudzí sa odmietne s vysvetlením a dáta sa nezmenia.
- [ ] Pred importom vidím počet kariet v súbore a vyberiem **Nahradiť všetko** (s potvrdením) alebo **Zlúčiť** (podľa P-12, rovnako ako pri synchronizácii).

**Príklad**
*Daný stav:* na počítači mám prázdny slovník, z mobilu mám export s 248 kartami.
*Akcia:* importujem súbor a zvolím **Nahradiť všetko**.
*Výsledok:* na počítači je 248 kariet s rovnakými tagmi a históriou.

---

## E7 · UX a spoľahlivosť

### US-7.1 · Prázdne stavy
`Must` · `S`

> Ako používateľ chcem, aby mi prázdna obrazovka poradila, čo ďalej, aby som sa hneď zorientoval.

- [ ] Prázdny slovník: „Zatiaľ nemáš žiadne slová. Ťukni na + a pridaj prvé.“
- [ ] Prázdny Inbox: „Všetko spracované 🎉“.
- [ ] Málo kariet na precvičovanie: koľko chýba a odkaz do slovníka.
- [ ] Hľadanie bez výsledku: ponuka pridať slovo (US-3.2).

### US-7.2 · Chyby bez pádu
`Must` · `S`

> Ako používateľ chcem pri probléme dostať jasnú správu namiesto zamrznutej obrazovky, aby som neprišiel o rozpísanú prácu.

- [ ] Chyba úložiska (plné úložisko, súkromné okno prehliadača) ukáže zrozumiteľnú hlášku a radu.
- [ ] Neočakávaná chyba ukáže „Niečo sa pokazilo“ s tlačidlom **Načítať znova**, nie bielu obrazovku.
- [ ] Rozpísaný formulár sa pri chybe ukladania nestratí.

### US-7.3 · Mobil aj počítač
`Must` · `M`

> Ako používateľ chcem appku pohodlne ovládať palcom aj klávesnicou, aby bola rýchla na každom zariadení.

- [ ] Mobil: spodná lišta, **+** v dosahu palca, veľkosť ovládacích prvkov podľa NF-06.
- [ ] Android: systémové tlačidlo / gesto **Späť** zavrie otvorené okno alebo vráti na predchádzajúcu obrazovku; uprostred precvičovania sa najprv opýta, či ukončiť kolo.
- [ ] Android: vzhľad podľa Material Design 3 (pozri [05](05_UI_A_OBRAZOVKY.md#40-android-a-iphone)).
- [ ] Počítač: navigácia v bočnom paneli a obsah v jednom strednom stĺpci, ktorý sa neroztiahne na celú šírku (zoznam a detail vedľa seba až vo verzii 1).
- [ ] Klávesové skratky podľa [05, časť 7](05_UI_A_OBRAZOVKY.md#7-klávesové-skratky-počítač).
- [ ] Každá hlavná akcia je najviac na 2 ťuknutia / kliknutia.
- [ ] Rozhranie je po slovensky, dátumy v tvare `7. 3. 2026`.

---

## E8 · Zverejnenie a dokumentácia

### US-8.1 · Zverejnenie cez odkaz
`Must` · `S`

> Ako autor chcem appku zverejniť na verejnej adrese, aby si ju ktokoľvek otvoril na mobile aj počítači.

- [ ] Appka beží cez HTTPS (napr. GitHub Pages).
- [ ] Každý návštevník má dáta len vo svojom zariadení.
- [ ] Nová verzia sa stiahne na pozadí a appka ponúkne **Obnoviť** (nikdy nie uprostred kola); dáta používateľa ostanú.

### US-8.2 · Dokumentácia na obhajobu
`Must` · `M`

> Ako autor chcem, aby bol návrh aplikácie spísaný prehľadne a na jednom mieste, aby som ho pri obhajobe vedel ukázať a zdôvodniť.

- [x] README, CLAUDE.md a dokumenty 01–06 v priečinku `docs/`.
- [x] Wireframy hlavných obrazoviek pre Android, iPhone a počítač ([05](05_UI_A_OBRAZOVKY.md#4-wireframy)).
- [ ] Chýbajúce wireframy podľa zoznamu v [05, časť 9](05_UI_A_OBRAZOVKY.md#9-chýbajúce-wireframy).
- [x] Technický návrh ([06](06_TECHNICKY_NAVRH.md)) a pokyny pre AI ([CLAUDE.md](../CLAUDE.md)) pred začiatkom vývoja.
- [ ] Projekt v repozitári na GitHube.

### US-8.3 · Ukážkové dáta a posun dňa
`Must` · `S`

> Ako autor chcem načítať ukážkový slovník s históriou a posunúť „dnešok“, aby som vedel otestovať Leitnerov systém a na obhajobe ukázať appku v reálnom stave bez čakania 15 dní.

- [ ] V skrytom režime vývojára v Nastaveniach je **Načítať ukážkové dáta**: zhruba 60 kariet v 5 jazykoch a história pokusov za 30 dní, všetko s tagom `ukážka`.
- [ ] Ukážkové dáta sa dajú jedným kliknutím zmazať.
- [ ] **Posun dňa** (+1 deň, +7 dní, späť na dnes) mení „dnešok“ pre celú appku, teda pre Leitnera aj pre čas nových pokusov.
- [ ] Kým je posun zapnutý, appka to výrazne ukazuje.
- [ ] Pri bežnom používaní je režim vývojára skrytý; zobrazí sa po piatich ťuknutiach na spodný riadok Nastavení ([05, časť 4.10](05_UI_A_OBRAZOVKY.md#410-nastavenia)).

---

## E9 · LLM most

### US-9.1 · Kopírovať pre LLM
`Must` · `S`

> Ako používateľ chcem jedným ťuknutím skopírovať slová z Inboxu spolu so zadaním pre LLM, aby som ich mohol hromadne doplniť vo svojom LLM bez API.

- [ ] V Inboxe je tlačidlo **Kopírovať pre LLM**; do schránky skopíruje zadanie a slová vo formáte podľa [02, časť 8](02_SPECIFIKACIA.md#8-formát-llm-mostu).
- [ ] Zadanie obsahuje Moje jazyky a pravidlá (členy v DE a ES, ďalšie tvary oddelené „/“).
- [ ] Dajú sa vybrať len niektoré slová (predvolene všetky).
- [ ] Skopíruje sa len to, čo povoľuje P-13 (žiadne poznámky ani história).
- [ ] Na PC sa dá text uložiť aj ako .txt.

### US-9.2 · Vložiť z LLM s náhľadom
`Must` · `M`

> Ako používateľ chcem vložiť odpoveď z LLM a pred uložením ju skontrolovať, aby sa mi do slovníka nedostali chyby.

- [ ] V Inboxe je tlačidlo **Vložiť z LLM**; text vložím zo schránky alebo otvorím .txt.
- [ ] Appka ukáže náhľad: každý riadok ako karta (jazyky, tvary, tagy), priradená k slovu z Inboxu podľa čísla `[n]`.
- [ ] Riadky, ktoré nevie prečítať, ukáže ako chybu aj s pôvodným textom; nič sa nestratí.
- [ ] Označí duplicity (P-04) a podstatné mená bez člena v jazykoch so zoznamom členov.
- [ ] Odpoveď je v upraviteľnom poli a náhľad kariet pod ním sa pri každej zmene prepočíta; chyby opravím priamo v texte.
- [ ] Appka znesie bežné „ozdoby“ od LLM (blok ```, `**`, odrážky), pozri [02, časť 8](02_SPECIFIKACIA.md#8-formát-llm-mostu).
- [ ] Kartu môžem v náhľade vynechať; **Uložiť** uloží ostatné a karty s aspoň dvoma verziami vyradí z Inboxu (P-01).
- [ ] Bez potvrdenia sa nič neuloží (P-13).

**Príklad**
*Daný stav:* v Inboxe sú *Ferrum*, *Schadenfreude* a *ringo*, odpoveď z LLM má 3 riadky.
*Akcia:* ťuknem **Vložiť z LLM** a v náhľade potvrdím všetky tri.
*Výsledok:* vzniknú 3 karty (*Ferrum* ako latinčina so SK, EN, DE, ES), Inbox je prázdny.

### US-9.3 · Hromadné pridanie nových slov
`Could` · `S`

> Ako používateľ chcem vložiť celý zoznam slov naraz, napríklad z odfotenej strany učebnice, ktorú mi LLM prepíše do formátu, aby som nemusel pridávať slová po jednom.

- [ ] Riadky bez čísla `[n]` sa v náhľade zobrazia ako nové karty.
- [ ] Inak platí rovnaký náhľad a kontrola ako v US-9.2.

---

## E10 · Synchronizácia

### US-10.1 · Dáta pripravené na synchronizáciu
`Must` · `S`

> Ako autor chcem, aby mal každý záznam od začiatku jedinečné ID a čas zmeny, aby sa synchronizácia dala doplniť bez prerábania databázy.

- [ ] Karty a pokusy majú náhodné ID (UUID); jazyk, tag a jazyková verzia majú ID odvodené podľa P-12 (kód, normalizovaný názov, karta + jazyk).
- [ ] Každý záznam okrem pokusu má čas vytvorenia, čas zmeny a ID zariadenia, ktoré ho zmenilo; pokusy sa len pridávajú.
- [ ] Zmazanie sa len označí (P-09), aby sa dalo preniesť na druhé zariadenie.
- [ ] Každé zariadenie má vlastné ID.
- [ ] Je hotové už vo fáze 1, spolu s prvou verziou databázy.

### US-10.2 · Ručná synchronizácia PC ↔ mobil
`Must` · `M`

> Ako používateľ chcem preniesť zmeny medzi mobilom a PC cez súbor, aby som mal na oboch zariadeniach ten istý slovník bez servera.

- [ ] Tlačidlo **Odoslať zmeny** vytvorí synchronizačný súbor a otvorí zdieľanie (Quick Share, e-mail, Drive…).
- [ ] Na druhom zariadení **Importovať → Zlúčiť** zlúči zmeny podľa P-12; nič sa nestratí ani nezdvojí.
- [ ] Po zlúčení appka ukáže súhrn (napr. „+5 nových slov, 3 upravené karty, 12 pokusov“) a ponúkne **Poslať zlúčený súbor späť**, aby mali obe zariadenia rovnaký stav.
- [ ] V Nastaveniach je čas poslednej synchronizácie; pripomienka podľa P-10.

**Príklad**
*Daný stav:* na mobile som pridal 3 slová a odohral kolo, na PC som upravil 2 karty.
*Akcia:* na mobile ťuknem **Odoslať zmeny**, súbor pošlem cez Quick Share na PC a tam zvolím **Zlúčiť**; zlúčený súbor pošlem späť a na mobile ho tiež zlúčim.
*Výsledok:* na oboch zariadeniach sú 3 nové slová, 2 upravené karty aj výsledky kola a priečinky v Leitnerovi sedia.

---

## Nápady na neskôr

Nie sú súčasťou verzie 1; poradie v rámci skupín nie je záväzné. Kam patria v čase, je v [01, časť 8](01_INICIATIVA.md#8-roadmap).

**Moja knižnica**
- Prehľad ako knižnica na Steame: koľko slov mám v ktorom jazyku, koľko je naučených (priečinok 5), rast v čase, najčastejšie chyby.
- Voliteľne verejná stránka len na čítanie, ako ukážka toho, čo viem.

**Motivácia a návyky**
- *Daily:* krátka denná sada úloh; jazyky ako postavičky, ktoré kladú otázky a miešajú jazyky.
- Streak a denné ciele (napr. 10 slov denne).
- Achievementy a odznaky, náhodné výzvy.
- Pripomienky na učenie. Vo webovej appke ich spoľahlivo v určitý čas pošle len server (Web Push), preto zatiaľ nie; nahrádza ich „Dnes na zopakovanie“ v appke.

**Lepšie učenie**
- Pokročilejší algoritmus opakovania (napr. SM-2) namiesto Leitnera.
- Leitnerov priečinok pre každú dvojicu jazykov zvlášť.
- Iné typy otázok: výber z možností, priraďovanie dvojíc.

**AI**
- AI cez API jedným klikom, skôr pre iných používateľov: len s **vlastným kľúčom používateľa**, uloženým v jeho zariadení, predvolene vypnuté (P-14). Kľúč autora nikdy v kóde.
- Lokálny AI model na PC: nič neopustí počítač, kvalita býva slabšia.

**Výslovnosť a hlas**
- Výslovnosť ako text pri jazykovej verzii (napr. *[ˈæp.əl]*).
- Prehratie výslovnosti (syntéza reči), vlastná nahrávka, neskôr vyhodnotenie výslovnosti.
- Hlasové odpovede.

**Pohodlie**
- Pridanie odpovede ako ďalšieho správneho tvaru priamo z vyhodnotenia.

**Platformy a zverejnenie**
- iPhone verzia (wireframy sú pripravené, pozri [05, časť 4.0](05_UI_A_OBRAZOVKY.md#40-android-a-iphone)).
- Google Play: webová appka zabalená ako Android aplikácia (TWA).
- Skutočný widget na ploche (vyžaduje natívnu appku).

**Dáta a synchronizácia**
- Automatická synchronizácia cez Google Drive, skôr pre iných používateľov; autorovi stačí ručná (nemusí sa realizovať).
- Kolekcie / balíčky slov a ich zdieľanie cez súbor.
- Import z CSV alebo iných aplikácií (napr. Anki).
- PIN, biometria, šifrovanie dát aj exportu.

Pridanie slova fotoaparátom (OCR) z pôvodného zoznamu nahrádza LLM most: fotku strany dám svojmu LLM a výsledok vložím cez US-9.3.
