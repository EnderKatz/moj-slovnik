# Môj slovník – pokyny pre AI asistenta

Tento súbor si AI asistent (Claude Code) načíta automaticky pri práci na projekte. Obsahuje pravidlá spolupráce a technický ťahák; podrobnosti sú v dokumentácii, na ktorú odkazuje.

## O projekte

- Osobný viacjazyčný slovník: zachytávanie slov, Inbox, LLM most, precvičovanie s Leitnerovým systémom, ručná synchronizácia PC ↔ mobil.
- **Webová aplikácia (PWA)** pre Windows (Edge, Chrome) a Android (Chrome), offline, **bez servera** a bez účtu. iPhone až neskôr.
- Stack: **React + TypeScript (strict), Vite, vite-plugin-pwa, Dexie (IndexedDB), MUI, @tanstack/react-virtual, React Router, zod, Vitest, Playwright**.
- **Na odovzdanie** sú stories s prioritou Must; Should a Could sa robia až po odovzdaní (docs/04, stĺpec *Kedy*).
- Autor sa učí programovať a JavaScript/TypeScript trochu pozná.

## Kde je čo

| Otázka | Kde hľadať |
| --- | --- |
| Čo appka robí a podľa akých pravidiel | [docs/02_SPECIFIKACIA.md](docs/02_SPECIFIKACIA.md), pravidlá P-01 až P-14 sú **len tam** |
| Kedy je story hotová | [docs/04_USER_STORIES.md](docs/04_USER_STORIES.md), akceptačné kritériá |
| Ako to má vyzerať | [docs/05_UI_A_OBRAZOVKY.md](docs/05_UI_A_OBRAZOVKY.md) a wireframy pre Android a PC (11 ukazuje cieľ verzie 1) |
| Ako je appka postavená | [docs/06_TECHNICKY_NAVRH.md](docs/06_TECHNICKY_NAVRH.md) |
| Prečo a v akom poradí | [docs/01_INICIATIVA.md](docs/01_INICIATIVA.md) |

**Čo čítať v jednom behu:** tento súbor, story z docs/04 (alebo pravidlo z docs/02, časť 7), pravidlá, na ktoré story odkazuje, jej obrazovku v docs/05 a časť docs/06, ktorej sa beh týka. Celú dokumentáciu naraz nečítaj.

Ak si dokumenty protirečia alebo niečo chýba, **zastav sa a spýtaj sa autora.** Nehádaj.

## Ako pracujeme

1. **Jeden beh = jedna úloha:** jedno pravidlo alebo jedna story (väčšiu story rozdeľ na viac behov), v poradí podľa [docs/06, časť 11](docs/06_TECHNICKY_NAVRH.md#11-poradie-implementácie), pokiaľ autor nepovie inak. Beh končí testami a commitom.
2. **Najprv krátky plán** (2 až 6 bodov): ktoré súbory zmeníš, aké testy pridáš, čo sa bude overovať ručne. Pri väčšej zmene počkaj na súhlas autora.
3. **Kód aj testy.** Pravidlo P-xx sa implementuje len v `src/domain` a vždy s testami; zmena hlavného toku dostane alebo upraví E2E test (časť *Testy*).
4. **Kontrola pred ohlásením „hotovo“:** `npm run lint`, `npm test`, `npm run build` a pri zmene obrazovky `npm run test:e2e`. Ak niečo zlyhá, oprav to.
5. **Záverečné zhrnutie:** čo sa zmenilo, ktoré akceptačné kritériá pokrývajú testy, ktoré kritériá označené *(ručne)* musí autor overiť na zariadení a krátke vysvetlenie (časť *Vysvetľovanie*).
6. **Akceptačné kritériá v docs/04 odškrtáva autor** po overení, nie AI.
7. **Commity sú malé** a začínajú ID story, napr. `US-2.1: okno Quick Add`. Commit a push sa robí na pokyn autora.
8. **Nič navyše:** funkcie, ktoré nie sú v dokumentácii, nepridávaj. Ak ťa niečo napadne, navrhni to autorovi.

## Pevné pravidlá

- **Žiadny server, žiadne API kľúče ani iné tajomstvá v kóde** (P-14).
- **Nič neodchádza zo zariadenia bez akcie používateľa:** žiadna analytika, žiadne písma, skripty ani obrázky z cudzích serverov (NF-04).
- **Všetko funguje offline** po prvom načítaní.
- **Dáta len v IndexedDB cez Dexie** (`src/db`); localStorage sa nepoužíva.
- **Každý synchronizovaný záznam** má `id`, `createdAt`, `updatedAt`, `updatedBy` a `deleted`. Nič sa fyzicky nemaže (P-09, P-12).
- **ID podľa P-12:** karty a pokusy `crypto.randomUUID()`; jazyk = kód malými písmenami (`de`), tag = normalizovaný názov, jazyková verzia = `${cardId}:${languageId}`. Inak by synchronizácia vytvárala duplicity.
- **Čas a náhoda len cez parameter.** Funkcie v `src/domain` nečítajú `Date.now()` ani `Math.random()`; aktuálny čas v appke dáva len `src/services/clock.ts` (posun dňa v režime vývojára, US-8.3).
- **Existujúca verzia schémy Dexie sa nemení**; zmena = nová verzia s migráciou.
- **Pravidlá P-xx žijú len v `src/domain`** ako čisté funkcie. UI ani databáza ich nesmú počítať druhýkrát po svojom.
- **Zmena pravidla:** najprv dohoda s autorom a zápis do docs/02, potom test, potom kód.
- **Texty UI** sú len v `src/texts/sk.ts`, po slovensky; dátumy v tvare `7. 3. 2026`.

## Prostredie

- Autor pracuje na **Windowse**. Príkazy uvádzaj tak, aby fungovali v PowerShelli.
- Nástroje: Node.js (LTS), npm, Git, VS Code; na testovanie Edge alebo Chrome na PC a Chrome na telefóne s Androidom.
- **Nový balíček** sa inštaluje cez `npm install` až po súhlase autora. Commituje sa aj `package-lock.json`.
- Knižnice sa menia. Pri API, ktorým si nie si istý (MUI, Dexie, vite-plugin-pwa, React Router), **over aktuálnu dokumentáciu** a nespoliehaj sa na staré príklady.
- Ak zmena vyžaduje reštart `npm run dev`, nové `npm install` alebo preinštalovanie appky na telefóne (zmena manifestu alebo service workera), **povedz to výslovne**.
- Keď autor hlási chybu, vypýtaj si presný text z terminálu alebo z konzoly prehliadača, prípadne screenshot.

## Technický ťahák

**Štruktúra** (podrobne v [docs/06, časť 3](docs/06_TECHNICKY_NAVRH.md#3-štruktúra-projektu)):

```
src/app/          smerovanie, rozloženie mobil / PC, téma MUI
src/screens/      obrazovky, jedna obrazovka = jeden súbor
src/components/   znovupoužiteľné časti
src/domain/       pravidlá P-xx ako čisté funkcie + *.test.ts
src/db/           Dexie: schéma, migrácie, repozitáre
src/services/     export a import, zdieľanie, schránka, URL akcie
src/hooks/        useBackToClose, useShortcuts…
src/texts/sk.ts   všetky texty UI
e2e/              E2E testy hlavných tokov (Playwright)
extension/        rozšírenie pre Edge a Chrome
```

**Dáta** (podrobne v [docs/06, časť 4](docs/06_TECHNICKY_NAVRH.md#4-dátový-model-v-kóde)):
- Tabuľky `cards`, `versions`, `languages`, `tags`, `attempts`, `settings`.
- Časy sú čísla v milisekundách (`Date.now()`). Leitner počíta s kalendárnymi dňami v miestnom čase.
- Stav karty (Inbox / spracovaná) ani priečinok v Leitnerovi sa neukladajú; počítajú ich `cardStatus()` a `leitnerState()` z verzií a pokusov (P-01, P-11).
- Pokusy sa len pridávajú; „Počítať ako správne“ nastaví `corrected`, platný výsledok je `corrected ? 'correct' : result`.
- Zabudovaný zoznam jazykov je v `src/data/languages.ts` (kód, názov, farba, členy).
- IndexedDB nevie indexovať `true` / `false`; podľa `deleted` sa filtruje v kóde, nie indexom.
- `settings` je len pre dané zariadenie (ID zariadenia, vzhľad, mapa LLM mostu, režim vývojára…) a nesynchronizuje sa.
- Jazyky sa v UI označujú **skratkou a farbou**, nie emoji vlajkou (Windows vlajky nezobrazuje).
- Dlhé zoznamy sa vykresľujú cez `@tanstack/react-virtual`.

**PWA a prehliadač:**
- Service worker, inštalácia, Zdieľať aj `crypto.randomUUID()` fungujú len cez **HTTPS alebo `localhost`**.
- Appka beží v podpriečinku GitHub Pages: `base: '/moj-slovnik/'`, `start_url` a `scope` sú `./`, smerovanie cez `HashRouter`.
- Zdieľanie, skratka „Nové slovo“ a rozšírenie prichádzajú ako URL akcie (`?text=`, `?akcia=nove-slovo`, `?pridat=`). Spracúva ich len `src/services/urlActions.ts`.
- Nová verzia service workera sa aktivuje až po potvrdení „Obnoviť“, nikdy nie uprostred kola.
- Na Androide každé okno pridá záznam do histórie (`useBackToClose`), aby systémové Späť zatvorilo okno, nie celú appku.
- Odpoveď z LLM sa vkladá do textového poľa; čítanie schránky cez API sa nepoužíva.
- Synchronizačný súbor sa na Androide zdieľa ako `.txt` (`text/plain`), lebo Chrome nedovolí zdieľať `.json`; na PC sa sťahuje `.json`. Import berie oba.

**Testovanie na telefóne:** po pushi do `main` sa appka cez GitHub Actions nasadí na GitHub Pages. Na ladenie: telefón cez USB, v Chrome na PC `chrome://inspect` → *Port forwarding* `5173 → localhost:5173`.

## Štýl kódu

- TypeScript strict, bez `any` a bez `@ts-ignore`.
- Funkčné komponenty a hooks. Komponent nad zhruba 150 riadkov sa rozdelí.
- Identifikátory (súbory, funkcie, premenné) v angličtine; komentáre v slovenčine, stručné a iba tam, kde nie je zrejmé *prečo*.
- Farby, písmo a tvary len z témy MUI v `src/app`; žiadne farby natvrdo v komponentoch.
- Mobil: spodná lišta, ovládacie prvky aspoň 48 dp. PC: bočný panel a klávesové skratky (docs/05).
- **Nová knižnica len so súhlasom autora**; stack je v [docs/06, časť 2](docs/06_TECHNICKY_NAVRH.md#2-technológie).

## Testy

- Každá funkcia v `src/domain` má testy v súbore `*.test.ts` vedľa seba.
- Príklady z docs/02 a časti *Príklad* v docs/04 sú povinné testovacie prípady.
- Pri chybe najprv test, ktorý ju zachytí, potom oprava.
- Na začiatok súborov s pravidlami P-03, P-11 a P-12 napíš krátke vysvetlenie algoritmu po slovensky, aby ho autor vedel vysvetliť na obhajobe.
- Testy nezávisia od dnešného dátumu ani od náhody: dátum a náhodný generátor sa odovzdávajú ako parameter (Leitner, Multilanguage).
- Databáza sa v testoch simuluje cez `fake-indexeddb`.
- **E2E testy** (Playwright, priečinok `e2e/`) prechádzajú hlavné toky ako používateľ, v rozmere telefónu aj PC: počítajú kroky, merajú odozvu podľa NF-01 a NF-02 a kontrolujú kontrast a veľkosť prvkov (NF-06). Zoznam tokov je v [docs/06, časť 10](docs/06_TECHNICKY_NAVRH.md#10-testovacia-stratégia).
- Každé kritérium v docs/04 bez značky *(ručne)* musí pokrývať test. Limity časov z docs/02 nezvyšuj.

## Príkazy

```bash
npm run dev       # vývoj: http://localhost:5173
npm test          # testy pravidiel a databázy (Vitest)
npm run test:e2e  # E2E testy (Playwright)
npm run lint      # kontrola kódu
npm run build     # zostavenie
npm run preview   # skúška zostavenej appky
```

## Vysvetľovanie

Autor sa na projekte učí. Pri každej story preto:
- pridaj 2 až 5 viet o tom, čo kód robí a prečo je napísaný práve takto,
- nový pojem (napr. hook, transakcia, service worker) vysvetli jednou až dvoma vetami pri jeho prvom použití,
- nepíš dlhé prednášky; ak autor chce viac, spýta sa.

## Keď si nie si istý

- Pýtaj sa radšej skôr ako neskôr a navrhni 2 možnosti s odporúčaním.
- Ak sa niečo nedá spraviť tak, ako hovorí dokumentácia (napr. obmedzenie prehliadača), povedz to a navrhni úpravu dokumentu.
