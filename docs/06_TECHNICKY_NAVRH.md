# 06 · Technický návrh

- **Autor:** EnderKatz
- **Nadväzuje na:** [02 Špecifikácia](02_SPECIFIKACIA.md) (čo a podľa akých pravidiel) · [05 UI](05_UI_A_OBRAZOVKY.md) (ako to vyzerá) · [04 User stories](04_USER_STORIES.md) (kedy je hotovo)

Tento dokument hovorí, **ako** bude Môj slovník postavený: technológie, architektúra, štruktúra kódu, dátový model v kóde, testy a poradie práce. Pravidlá správania sú len v [02, časť 7](02_SPECIFIKACIA.md#7-pravidlá-aplikácie); tu je, kde a ako sa implementujú. Pokyny pre AI asistenta sú v [CLAUDE.md](../CLAUDE.md).

## 1. Prehľad architektúry

Aplikácia je **statická webová appka (PWA)** bez servera. Všetko beží v prehliadači na Windowse alebo Androide a dáta sú uložené v jeho databáze (IndexedDB).

```mermaid
flowchart TB
    subgraph UI["UI: React + MUI"]
        SCR[Obrazovky] --> CMP[Komponenty]
    end
    subgraph DOM["Pravidlá: src/domain, čisté funkcie s testami"]
        G["Hodnotenie P-03"]
        L["Leitner P-11"]
        M["Zlúčenie P-12"]
        F["LLM formát P-13"]
    end
    subgraph DATA["Dáta: src/db, Dexie nad IndexedDB"]
        R[Repozitáre]
    end
    subgraph SYS["Prehliadač a systém"]
        SW["Service worker: offline"]
        MAN["Manifest: inštalácia, Zdieľať, skratky"]
        FS["Súbory: export, import, synchronizácia"]
        CB["Schránka: LLM most"]
        EXT["Rozšírenie Edge/Chrome"]
    end
    SCR --> DOM
    SCR --> R
    R --> DOM
    SCR --> FS
    SCR --> CB
    MAN -->|"URL akcie"| SCR
    EXT -->|"URL akcia"| SCR
```

Tri vrstvy a jedno pravidlo medzi nimi:

| Vrstva | Čo robí | Čo nesmie |
| --- | --- | --- |
| **UI** (`src/screens`, `src/components`) | zobrazuje dáta, reaguje na používateľa | počítať pravidlá na vlastnú päsť |
| **Pravidlá** (`src/domain`) | stav karty, hodnotenie, Leitner, zlúčenie, LLM formát, duplicity… ako **čisté funkcie** (vstup → výstup, bez databázy a bez UI) | čítať databázu, meniť stav, volať prehliadač, čítať aktuálny čas |
| **Dáta** (`src/db`) | ukladanie a načítanie, migrácie, transakcie | obsahovať logiku pravidiel |

Vďaka tomu sa každé pravidlo dá otestovať samostatne, za pár milisekúnd a bez spúšťania appky.

## 2. Technológie

| Oblasť | Voľba | Prečo | Zvažované |
| --- | --- | --- | --- |
| Jazyk | **TypeScript** (strict) | chyby sa nájdu skôr, AI píše presnejší kód | JavaScript |
| UI | **React** | najrozšírenejší, AI ho pozná najlepšie, autor JavaScript trochu pozná | Vue, Svelte |
| Zostavenie a PWA | **Vite**, **vite-plugin-pwa** (Workbox) | statické súbory bez servera; service worker (offline) a manifest (inštalácia, Zdieľať, skratky) | Next.js (zbytočne zložitý) |
| Databáza | **Dexie.js** nad IndexedDB, `dexie-react-hooks` | jednoduché API, migrácie, obrazovky sa pri zmene dát samy obnovia (`useLiveQuery`) | čistá IndexedDB, SQLite (WASM), localStorage (malé) |
| Komponenty | **MUI** s vlastnou témou | hotové komponenty, téma približne podľa Material Design 3 | Material Web, Tailwind |
| Dlhé zoznamy | **@tanstack/react-virtual** | vykreslí len viditeľné riadky (NF-02) | react-window |
| Smerovanie | **React Router** (HashRouter) | hash adresy fungujú na GitHub Pages bez ďalších trikov | BrowserRouter |
| Overenie súborov | **zod** | overí importovaný súbor skôr, než sa niečo zapíše (P-08) | ručné kontroly |
| Testy pravidiel a databázy | **Vitest**, `fake-indexeddb` | rýchle, priamo vo Vite | Jest |
| Testy obrazoviek (E2E) | **Playwright**, `@axe-core/playwright` | prekliká appku v prehliadači ako používateľ, počíta kroky, meria odozvu a kontroluje kontrast (časť 10) | Cypress, len ručné testy |
| Kvalita kódu | **ESLint**, **Prettier** | jednotný štýl, chyby ešte pred spustením | – |
| Hosting | **GitHub Pages** + GitHub Actions | zadarmo, HTTPS (PWA ho vyžaduje), testy a nasadenie po každom pushi | Netlify, Vercel |

Písmo je systémové (Roboto na Androide, Segoe UI na Windowse) a nič sa nenačítava z cudzích serverov (NF-04). Jazyky označuje skratka a farba, lebo Windows nezobrazuje vlajky; poradie jazykov sa mení šípkami, takže netreba knižnicu na ťahanie. Ostatné rozhodnutia aj s dôvodmi sú v [denníku v 02](02_SPECIFIKACIA.md#11-denník-rozhodnutí).

## 3. Štruktúra projektu

```
moj-slovnik/
├─ docs/                  # dokumentácia 01–06 a wireframy
├─ e2e/                   # E2E testy hlavných tokov (Playwright)
├─ public/                # ikony appky (aj maskable pre Android)
├─ extension/             # rozšírenie pre Edge/Chrome (US-2.8, verzia 1)
├─ src/
│  ├─ main.tsx            # štart appky, registrácia service workera
│  ├─ app/                # smerovanie, rozloženie mobil / PC, téma MUI
│  ├─ screens/            # obrazovky (Dictionary, Inbox, Process, CardDetail,
│  │                      #   PracticeStart, Quiz, Flashcard, Result, Settings,
│  │                      #   LlmPreview, Sync)
│  ├─ components/         # QuickAddSheet, CardRow, LanguageBadge, AnswerFeedback…
│  ├─ domain/             # pravidlá ako čisté funkcie + ich testy (*.test.ts)
│  ├─ data/languages.ts   # zabudovaný zoznam jazykov (kód, názov, farba, členy)
│  ├─ db/                 # Dexie: schéma, migrácie, repozitáre (+ testy)
│  ├─ services/           # export/import, zdieľanie, schránka, URL akcie,
│  │                      #   úložisko, clock.ts (hodiny appky)
│  ├─ dev/                # režim vývojára: ukážkové dáta, posun dňa (US-8.3)
│  ├─ hooks/              # useBackToClose, useShortcuts, useMyLanguages…
│  └─ texts/sk.ts         # všetky slovenské texty UI na jednom mieste
├─ CLAUDE.md              # pokyny pre AI asistenta
├─ README.md
└─ vite.config.ts         # Vite + PWA (manifest, Zdieľať, skratky)
```

Kód (názvy súborov, funkcií, premenných) je **po anglicky**, texty v UI **po slovensky** (všetky v `src/texts/sk.ts`), komentáre v kóde **po slovensky** a stručne.

## 4. Dátový model v kóde

Prevod pojmov z [02, časť 6](02_SPECIFIKACIA.md#6-konceptuálny-dátový-model) do kódu:

| V dokumentácii | V kóde | ID |
| --- | --- | --- |
| Karta | `Card` | náhodné UUID |
| Jazyková verzia | `Version` | `${cardId}:${languageId}` |
| Jazyk | `Language` | kód malými písmenami (`de`, `lat`) |
| Tag | `Tag` | normalizovaný názov (`chémia`) |
| Pokus | `Attempt` | náhodné UUID |

Keďže ID tagu je jeho normalizovaný názov, premenovanie tagu (US-5.3, verzia 1) vytvorí tag s novým ID, karty sa preznačia a starý tag sa označí ako zmazaný.

```ts
// spoločné polia pre synchronizáciu (P-12)
interface Syncable {
  id: string;          // pozri tabuľku vyššie
  createdAt: number;   // čas vytvorenia (ms)
  updatedAt: number;   // čas poslednej zmeny (ms)
  updatedBy: string;   // ID zariadenia, ktoré zmenu urobilo
  deleted: boolean;    // zmazanie sa len označí (P-09)
}

interface Card extends Syncable {
  rawText?: string;    // text z rýchleho zachytenia
  source: 'quick_add' | 'share' | 'extension' | 'llm' | 'manual';
  note?: string;
  tagIds: string[];
  // stav Inbox / spracovaná sa NEUKLADÁ, počíta ho cardStatus() (P-01)
}

interface Version extends Syncable {
  cardId: string;
  languageId: string;
  main: string;            // napr. "der Apfel"
  alternatives: string[];  // napr. ["ringo"]
}

interface Language extends Syncable {
  code: string;            // "DE", "LAT"
  name: string;            // "nemčina"
  color: string;           // farba skratky v UI
  articles: string[];      // ["der", "die", "das"]; prázdne = bez členov (P-03)
  custom: boolean;
  order: number | null;    // poradie v Mojich jazykoch, null = nie je medzi nimi
}

interface Tag extends Syncable { name: string; }

interface Attempt {        // pokusy sa len pridávajú (P-12)
  id: string;
  cardId: string;
  from: string;            // ID zdrojového jazyka
  to: string;              // ID cieľového jazyka
  mode: 'typing' | 'flashcard';
  answer?: string;         // pri kartičke prázdne
  result: 'correct' | 'warning' | 'wrong';
  corrected: boolean;      // „Počítať ako správne“; platný výsledok = corrected ? 'correct' : result
  deviceId: string;
  at: number;
}
```

Schéma databázy (Dexie, verzia 1, databáza `moj-slovnik`):

```ts
db.version(1).stores({
  cards: 'id, updatedAt, *tagIds',
  versions: 'id, cardId, languageId',
  languages: 'id, order',
  tags: 'id',
  attempts: 'id, cardId, at',
  settings: 'key',   // len lokálne: ID zariadenia, vzhľad, posledný režim, časy, mapa LLM mostu, režim vývojára
});
```

- **Odvodené ID** ([02, časť 6](02_SPECIFIKACIA.md#6-konceptuálny-dátový-model)): nemčina je na každom zariadení `de`, tag *Chémia* je `chémia` a nemecká verzia karty je `<cardId>:de`.
- **Zabudované jazyky** sú v `src/data/languages.ts`; do databázy sa jazyk zapíše, až keď ho používateľ pridá medzi Moje jazyky alebo vytvorí vlastný.
- **Migrácie:** existujúca verzia schémy sa nikdy nemení. Nové *neindexované* pole nepotrebuje novú verziu; nový index alebo prevod dát áno (`db.version(2)`).
- **Hľadanie:** pri štarte sa z verzií vytvorí v pamäti zoznam normalizovaných textov (bez diakritiky, malými písmenami). Pri 5 000 kartách trvá filtrovanie pár milisekúnd (NF-02).

## 5. Pravidlá v kóde

Každé pravidlo z [02, časť 7](02_SPECIFIKACIA.md#7-pravidlá-aplikácie) má jedno miesto v kóde a vlastné testy. Stĺpec *Fáza* hovorí, kedy pravidlo vznikne (časť 11).

| Pravidlo | Súbor | Hlavná funkcia | Testy | Fáza |
| --- | --- | --- | --- | --- |
| P-01 Inbox | `domain/cardStatus.ts` | `cardStatus(versions)` | `cardStatus.test.ts` | 1 |
| P-04 Duplicita | `domain/duplicates.ts` | `findDuplicates(text, languageId, index)` | `duplicates.test.ts` | 1 |
| P-05 Názov karty | `domain/cardTitle.ts` | `cardTitle(card, versions, myLanguages)` | `cardTitle.test.ts` | 1 |
| P-06 Tagy | `domain/tags.ts` | `tagId(name)` | `tags.test.ts` | 1 |
| P-11 Leitner | `domain/leitner.ts` | `leitnerState(attempts, today)` | `leitner.test.ts` | 1 |
| P-02 a P-07 Precvičovanie | `domain/practice.ts` | `isPracticable(versions)`, `pickLanguagePair(card, history, filter, random)` | `practice.test.ts` | 5 |
| P-03 Hodnotenie odpovede | `domain/grading.ts` | `gradeAnswer(answer, version, language)` | `grading.test.ts` | 5 |
| P-08 Import | `domain/snapshot.ts` | `validateSnapshot(json)` | `snapshot.test.ts` | 6 |
| P-12 Zlúčenie | `domain/merge.ts` | `mergeSnapshots(local, incoming)` | `merge.test.ts` | 6 |
| P-13 LLM most | `domain/llmFormat.ts` | `buildLlmPrompt(cards, languages)`, `parseLlmAnswer(text, inboxMap)` | `llmFormat.test.ts` | 7 |

Spoločné pomocné funkcie (normalizácia textu, odstránenie diakritiky, vzdialenosť a rozdiel dvoch textov) sú v `domain/text.ts`.

**Čas a náhoda ako parameter:** funkcie v `src/domain` nikdy nečítajú `Date.now()` ani `Math.random()`. Dostávajú ich ako parameter. Aktuálny čas v celej appke poskytuje jediná funkcia v `services/clock.ts`, ktorú vie režim vývojára posunúť (US-8.3). Testy tak dávajú vždy rovnaký výsledok.

## 6. Kľúčové algoritmy

Čo pravidlá robia, je len v [02, časť 7](02_SPECIFIKACIA.md#7-pravidlá-aplikácie). Tu sú iba rozhodnutia o implementácii:

- **Hodnotenie (P-03):** text sa upraví cez `normalize('NFKC')`. Diakritika sa odstraňuje cez `normalize('NFD')` len pri latinských písmenách (plus ß → ss), takže japonské a ruské znaky ostanú nezmenené. Preklep sa určí Levenshteinovou vzdialenosťou od najbližšieho tvaru; funkcia vráti aj tento tvar a rozdiel na zvýraznenie.
- **Stav karty (P-01):** `cardStatus(versions)` vráti `'inbox'` alebo `'processed'` a pri Inboxe aj dôvod (`'no-language'`, `'missing-translation'`).
- **Leitner (P-11):** pokusy karty sa prejdú od najstaršieho; pri každom sa zistí, či bola karta vtedy na rade, a priečinok menia len hodnotené odpovede. Výsledok je `{ box, due, nextDue }` pre zadaný `today`.
- **Zlúčenie (P-12):** záznamy sa spoja podľa `id`, pri zmene na oboch stranách vyhrá vyšší `updatedAt`, pri rovnosti vyšší `updatedBy`. Pokusy sa zjednotia a `corrected` sa spojí logickým ALEBO. Zápis prebehne v jednej transakcii.
- **LLM formát (P-13):** mapa `n → id karty` sa ukladá do `settings`. Pred čítaním sa odstránia ozdoby (bloky ```, `**`, odrážky), riadok sa delí podľa `|`, časti `KÓD: text`, `tagy: …`, `poznámka: …` a tvary podľa `/` ([02, časť 8](02_SPECIFIKACIA.md#8-formát-llm-mostu)).

## 7. PWA a integrácia so systémom

**Manifest** (vytvára ho vite-plugin-pwa):

| Pole | Hodnota | Na čo |
| --- | --- | --- |
| `name` / `short_name` | Môj slovník / Slovník | názov pod ikonou |
| `display` | `standalone` | appka bez lišty prehliadača |
| `start_url`, `scope` | `./` | appka beží v podpriečinku na GitHub Pages |
| `icons` | 192 a 512 px, aj maskable | ikona na Androide aj Windowse |
| `share_target` | `action: ./`, `method: GET`, parametre `title`, `text`, `url` | appka sa objaví v ponuke **Zdieľať** na Androide (US-2.6) |
| `shortcuts` | „Nové slovo“ → `./?akcia=nove-slovo` | skratka na ikone a v paneli úloh (US-2.7, verzia 1) |

**URL akcie:** jeden modul `services/urlActions.ts` pri štarte prečíta adresu a vykoná akciu, potom adresu vyčistí, aby sa akcia nezopakovala:
- **zdieľanie:** zoberie `text`, a ak je prázdny, `title` alebo `url` (rôzne appky posielajú text do rôznych polí), uloží ho do Inboxu a ukáže hlášku s **Upraviť** a **Späť** (P-04),
- `?akcia=nove-slovo`: otvorí Quick Add s fokusom v poli (klávesnicu Android pri štarte appky nemusí otvoriť sám, overí sa na telefóne),
- `?pridat=…`: slovo z rozšírenia prehliadača, rovnako ako zdieľanie.

**Ďalšie:**
- **Offline:** service worker uloží celú appku do vyrovnávacej pamäte. Pri novej verzii appka ponúkne **Obnoviť**, nikdy sa sama nereštartuje uprostred kola.
- **Trvalé úložisko:** po uložení prvej karty appka požiada prehliadač o `navigator.storage.persist()`.
- **Späť na Androide:** každé okno (Quick Add, dialóg, náhľad) pridá záznam do histórie. Systémové Späť ho zavrie; uprostred kola sa najprv opýta „Ukončiť kolo?“ (hook `useBackToClose`).
- **Klávesové skratky na PC:** podľa [05, časť 7](05_UI_A_OBRAZOVKY.md#7-klávesové-skratky-počítač) (hook `useShortcuts`).
- **Schránka:** „Kopírovať pre LLM“ používa `navigator.clipboard.writeText`; odpoveď z LLM sa vkladá do textového poľa, takže netreba povolenie na čítanie schránky.

## 8. Súbory a synchronizácia

Export aj synchronizácia používajú **ten istý obsah** s celým slovníkom:

```json
{
  "format": "moj-slovnik",
  "formatVersion": 1,
  "createdAt": "2026-03-07T18:30:00Z",
  "deviceId": "…",
  "data": { "cards": [], "versions": [], "languages": [], "tags": [], "attempts": [] }
}
```

- Exportujú sa všetky karty (aj z Inboxu), verzie, jazyky uložené v databáze (Moje jazyky aj vlastné), tagy a pokusy. Lokálne nastavenia (vzhľad, ID zariadenia…) sa neexportujú.
- **Na Androide** sa súbor odošle cez systémové zdieľanie (Web Share API) ako `moj-slovnik_RRRR-MM-DD.txt` s typom `text/plain`, lebo Chrome nedovolí zdieľať `.json`. Ak zdieľanie súboru nie je dostupné (`navigator.canShare` vráti `false`), súbor sa stiahne.
- **Na PC** sa súbor stiahne ako `.json`.
- **Importovať:** výber súboru (`.json` aj `.txt`) → `JSON.parse` → overenie cez zod a kontrola `formatVersion` → **Nahradiť všetko** alebo **Zlúčiť** (`mergeSnapshots`) → zápis v jednej transakcii → súhrn.
- Prenáša sa vždy celý slovník, nie len zmeny. Je to jednoduchšie a spoľahlivejšie; pri 5 000 kartách má súbor pár MB.

## 9. Rozšírenie prehliadača a režim vývojára

**Rozšírenie (US-2.8, verzia 1):** malé samostatné rozšírenie pre Edge a Chrome (Manifest V3) v priečinku `extension/`. Pridá do ponuky pravého tlačidla položku **Pridať do Inboxu** (len pri označenom texte) a otvorí appku s adresou `…/?pridat=<text>` v novej karte prehliadača. Inštaluje sa ručne v režime vývojára (`edge://extensions` → Načítať rozbalené).

**Režim vývojára (US-8.3):** skrytá časť Nastavení na testovanie a obhajobu; zobrazí sa po piatich ťuknutiach na spodný riadok Nastavení ([05, časť 4.10](05_UI_A_OBRAZOVKY.md#410-nastavenia)).
- **Ukážkové dáta:** vygeneruje zhruba 60 kariet v 5 jazykoch a históriu pokusov za 30 dní, všetky s tagom `ukážka`; dajú sa jedným kliknutím zmazať.
- **Posun dňa:** `services/clock.ts` pripočíta k aktuálnemu času zvolený posun (+1 deň, +7 dní, späť na dnes). Kým je posun zapnutý, appka to výrazne ukazuje.

## 10. Testovacia stratégia

| Úroveň | Čo | Nástroj | Kedy |
| --- | --- | --- | --- |
| **Testy pravidiel** | funkcie v `src/domain` (časť 5) | Vitest | v behu s pravidlom |
| **Testy databázy** | repozitáre, migrácie, import a zlúčenie (NF-09, NF-12) | Vitest + fake-indexeddb | pri zmenách v `src/db` |
| **E2E testy** | hlavné toky (tabuľka nižšie): počet krokov a odozva (NF-01, NF-02, NF-05), offline (NF-03), žiadne požiadavky mimo appky (NF-04), veľkosť prvkov a kontrast (NF-06) | Playwright v Chromiu, rozmer telefónu aj PC | od fázy 3, v behu, ktorý tok mení |
| **Ručne na zariadení** | len kritériá označené *(ručne)* v [04](04_USER_STORIES.md) a scenáre A až H v [02](02_SPECIFIKACIA.md#12-overovacie-scenáre) | Android (Chrome), Windows (Edge) | na konci fázy a v deň 20 |
| **Test s ľuďmi** | NF-05: 3 úlohy, 3 ľudia, ktorí appku nepoznajú | ručne | deň 20 |
| **Na GitHube** | lint, Vitest, zostavenie, E2E na zostavenej appke | GitHub Actions | pri každom pushi; pri chybe sa appka nenasadí |

**E2E toky:**

| Tok | Čo test overí | Fáza |
| --- | --- | --- |
| Quick Add | ťuknutie na **+**, slovo, Enter; okno je pripravené a slovo uložené, každé do 0,5 s (NF-01); viac slov za sebou, duplicita, **Späť** | 3 |
| Zdieľanie | adresa `./?text=Ferrum`, akú pošle Zdieľať, uloží slovo do Inboxu aj offline | 3 |
| Spracovanie Inboxu | otvoriť slovo, zvoliť jazyk, pridať preklad, **Uložiť a ďalšie**; karta prejde do slovníka (P-01) | 3 |
| Slovník | pri 5 000 kartách nájde *zelezo* kartu *železo* do 1 s a v stránke je najviac 50 riadkov (NF-02) | 4 |
| Kolo precvičovania | **Začať**, odpoveď, vyhodnotenie (P-03), oprava, výsledok; každá hlavná akcia na 2 ťuknutia (NF-05) | 5 |
| Export a import | stiahnutie súboru, import so zlúčením, odmietnutie pokazeného súboru (P-08) | 6 |
| LLM most | kopírovanie do schránky, vloženie, oprava v texte, uloženie (P-13) | 7 |

Zásady:
- **Každý príklad z dokumentácie je aj test** (príklady pri pravidlách v 02 a časti *Príklad* v 04).
- **Pri oprave chyby najprv test,** ktorý chybu zachytí, potom oprava.
- **Každé kritérium v 04 overuje automatický test** okrem kritérií označených *(ručne)*. Tie potrebujú skutočné zariadenie: ponuku Zdieľať a inštaláciu na Androide, klávesnicu, panel úloh na Windowse.
- **Časy sa merajú na zostavenej appke** (`npm run preview`). Limit z 02 sa bez zápisu do 02 nezvyšuje, aby sa spomalenie prejavilo ako chyba.

Ukážka testu pravidla a testu toku:

```ts
// pravidlo P-03 (Vitest)
it('chýbajúci člen je chyba', () => {
  expect(gradeAnswer('Apfel', derApfel, german)).toMatchObject({ result: 'wrong', reason: 'missing-article' });
});
it('japonské znamienko nie je diakritika', () => {
  expect(gradeAnswer('かき', gaki, japanese)).toMatchObject({ result: 'wrong' });
});

// tok Quick Add, NF-01 (Playwright)
test('ťuknutie, slovo, Enter', async ({ page }) => {
  await page.goto('./');
  let start = Date.now();
  await page.getByRole('button', { name: 'Pridať slovo' }).click();
  await expect(page.getByRole('textbox', { name: 'Nové slovo' })).toBeFocused();
  expect(Date.now() - start).toBeLessThan(500);
  await page.keyboard.type('Ferrum');
  start = Date.now();
  await page.keyboard.press('Enter');
  await expect(page.getByText('Ferrum uložené do Inboxu')).toBeVisible();
  expect(Date.now() - start).toBeLessThan(500);
});
```

## 11. Poradie implementácie

Tri týždne do odovzdania ([01, časť 8](01_INICIATIVA.md#8-roadmap)). **Deň** je jeden pracovný blok (zhruba 3 až 4 hodiny); víkendy a iné predmety plán posunú, preto je na konci rezerva a poistka.

**Práca po behoch.** Beh je jedna úloha pre AI asistenta: jedno pravidlo alebo jedna story (väčšia story aj na viac behov), jej testy a commit. V behu sa číta len to, čo treba ([CLAUDE.md](../CLAUDE.md)). Pravidlo vzniká vo vlastnom behu **tesne pred prvou obrazovkou, ktorá ho potrebuje**, takže každá story sa dá dokončiť a odškrtnúť v čase, keď sa robí.

| Dni | Fáza | Pravidlá | Stories | Výsledok | Skutočne hotové |
| --- | --- | --- | --- | --- | --- |
| 1–2 | 0 Založenie a sonda | – | US-8.1 | projekt, GitHub Actions, nasadenie na GitHub Pages, inštalácia na telefón a PC, technická sonda | – |
| 3–4 | 1 Jadro | P-01, P-04, P-05, P-06, P-09, P-11 | US-10.1, US-5.1, US-8.3 | databáza s odvodenými ID, hodiny appky, jazyky, ukážkové dáta a posun dňa | – |
| 5–6 | 2 Slovník | – | US-1.1 – 1.6 | karty, tvary, tagy, vlastné jazyky, duplicity | – |
| 7–8 | 3 Zachytenie | – | US-2.1 – 2.4, US-2.6, US-6.2 | Quick Add, Inbox, zdieľanie, inštalácia; prvé E2E testy | – |
| 9–10 | 4 Prehliadanie | – | US-3.1 – 3.4 | zoznam s prekladmi a počtom naučených, hľadanie, filtre, detail | – |
| 11–13 | 5 Precvičovanie | P-02, P-03, P-07 | US-4.9, 4.10, 4.1 – 4.3, 4.5 – 4.8, 4.11 | oba režimy, hodnotenie, oprava, výsledok, história, kartičky | – |
| 14–15 | 6 Dáta | P-08, P-10, P-12 | US-6.3, 6.4, 10.2 | export, import so zlúčením, synchronizácia | – |
| 16–17 | 7 LLM most | P-13 | US-9.1, 9.2 | kopírovanie a vloženie s náhľadom | – |
| 18–19 | 8 Doladenie | – | US-6.1, US-7.1 – 7.3 | offline, prázdne stavy, chyby, rozloženie na PC, skratky | – |
| 20 | 8 Overenie | – | US-8.2 | ručné kritériá a scenáre A až H na zariadeniach, test s 3 ľuďmi (NF-05) | – |
| 21 | – | – | – | rezerva, príprava na obhajobu | – |
| po odovzdaní | – | – | US-2.5, 2.7, 2.8, 3.5, 4.4, 5.2, 5.3, 9.3 | zvyšok verzie 1 vrátane PC so zoznamom a detailom vedľa seba | – |

Stĺpec **Skutočne hotové** sa dopĺňa po každej fáze: deň dokončenia a odchýlka od plánu (napr. „deň 9, +1“). Plán sa tak overuje priebežne a sklz je vidieť hneď, nie až na konci.

**Fáza 1 po behoch** (rovnako sa delia aj ostatné fázy):
1. databáza: schéma, synchronizačné polia, odvodené ID, mazanie len označením (US-10.1, P-09)
2. hodiny appky a ID zariadenia
3. jazyky: zabudovaný zoznam a Moje jazyky (US-5.1)
4. P-01 stav karty
5. P-04 duplicita a normalizácia textu
6. P-05 názov karty a P-06 tagy
7. P-11 Leitner
8. ukážkové dáta a posun dňa (US-8.3)

**Technická sonda (dni 1 a 2).** Skôr, než sa začnú stavať funkcie, sa na autorovom telefóne a PC overí, že platforma robí to, na čom plán stojí:
- appka z GitHub Pages sa nainštaluje na Android aj Windows a spustí sa bez siete,
- text zdieľaný z inej appky (napr. z Chrome) do appky dorazí (`share_target`),
- súbor `.txt` sa dá z telefónu poslať cez systémové zdieľanie a otvoriť na PC,
- dáta v IndexedDB prežijú zatvorenie appky aj reštart telefónu.

Ak niečo z toho nefunguje, plán sa upraví hneď (napr. synchronizácia stiahnutím súboru namiesto zdieľania) a rozhodnutie sa zapíše do denníka v 02. Kód sondy je dočasný, neskôr ho nahradia skutočné obrazovky.

**Kontrolné body:**

| Kedy | Čo musí fungovať na telefóne aj PC |
| --- | --- |
| koniec 1. týždňa (deň 6) | sonda prešla, pravidlá jadra majú testy, v nainštalovanej appke sa dajú karty vytvoriť, upraviť a zmazať a prežijú reštart |
| koniec 2. týždňa (deň 13) | celý cyklus: slovo zachytené tlačidlom **+** aj cez Zdieľať prejde Inboxom do slovníka a dá sa precvičiť; E2E testy prvých tokov prechádzajú |
| deň 20 | všetky stories na odovzdanie, ručné kritériá a scenáre A až H na zariadeniach, test s 3 ľuďmi |

**Poistka:** ak je na kontrolnom bode dňa 13 sklz viac ako 3 dni, presunie sa za odovzdanie v tomto poradí: kartičky (US-4.11), úpravy textu v náhľade LLM mostu (ostane len potvrdenie), rozloženie pre PC (ostane mobilné rozloženie na strede obrazovky). Priority v 04 sa vtedy zmenia na Should. Jadro (pravidlá, Inbox, precvičovanie, synchronizácia) sa nepresúva.

## 12. Spustenie a nasadenie

**Potrebné:** Node.js (LTS), Git, editor (napr. VS Code), Edge alebo Chrome, telefón s Androidom.

```bash
npm install        # nainštaluje závislosti
npm run dev        # vývoj na PC: http://localhost:5173
npm test           # testy pravidiel a databázy (Vitest)
npm run test:e2e   # E2E testy hlavných tokov (Playwright)
npm run lint       # kontrola kódu
npm run build      # zostavenie na nasadenie
npm run preview    # skúška zostavenej appky
```

**Testovanie na telefóne:** funkcie PWA (inštalácia, offline, Zdieľať) fungujú len cez HTTPS alebo `localhost`.
- **Bežne:** každý push do vetvy `main` spustí GitHub Actions: lint a testy → zostavenie → E2E testy → nasadenie na GitHub Pages. Na telefóne sa otvorí verejná adresa.
- **Ladenie:** telefón pripojený USB káblom, v Chrome na PC `chrome://inspect` → *Port forwarding* `5173 → localhost:5173`. Telefón potom vidí vývojovú verziu ako `localhost`.

**Nastavenie pre GitHub Pages:** `base: '/moj-slovnik/'` vo `vite.config.ts` (názov repozitára).

## 13. Známe obmedzenia

- **Spoločný origin na GitHub Pages:** všetky projekty na `enderkatz.github.io` zdieľajú jeden origin, a teda aj IndexedDB a úložisko. Databáza má preto jedinečný názov `moj-slovnik`; iné vlastné projekty na tej istej adrese by k nej technicky mali prístup.
- **URL akcie** (`?pridat=`, zdieľanie) vie vyvolať aj iná stránka. Appka vždy len pridá slovo do Inboxu a ukáže ho s možnosťou **Späť**; nič nezmaže ani neodošle.
- **Výkon Leitnera:** priečinky sa počítajú z pokusov. Počíta sa po kartách (pokusy sú indexované podľa karty) a výsledky sa držia v pamäti do ďalšej zmeny; pri tisícoch pokusov na mobile to treba sledovať.
- Hľadanie beží v pamäti; do zhruba 10 000 kariet je to rýchle, potom by bol potrebný index v databáze.
- Synchronizačný a exportovaný súbor nie je šifrovaný.
- Rozšírenie prehliadača sa inštaluje ručne a pri každom slove otvorí novú kartu prehliadača.
- Zmazané záznamy sa fyzicky nevymazávajú (kvôli synchronizácii); databáza tým rastie len minimálne.
- Ak má zariadenie zle nastavený čas, pri synchronizácii môže vyhrať staršia zmena (P-12). Pri automatickom čase na oboch zariadeniach to nehrozí.
- Rovnaké slovo pridané na oboch zariadeniach pred synchronizáciou vytvorí dve karty; appka na ne po zlúčení upozorní (P-04).
- Material Design 3 je dosiahnutý témou MUI, nie úplne presne podľa Google.
