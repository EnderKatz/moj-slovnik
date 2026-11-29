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

| Oblasť | Voľba | Prečo |
| --- | --- | --- |
| Jazyk | **TypeScript** (strict) | JavaScript s kontrolou typov; chyby sa nájdu skôr a AI píše presnejší kód. |
| UI framework | **React** | Najrozšírenejší, AI ho pozná najlepšie, najviac návodov. |
| Nástroj na zostavenie | **Vite** | Rýchly vývoj, jednoduchá konfigurácia, výstupom sú statické súbory. |
| PWA | **vite-plugin-pwa** (Workbox) | Vygeneruje service worker (offline) a manifest (inštalácia, Zdieľať, skratky). |
| Databáza | **Dexie.js** nad IndexedDB, `dexie-react-hooks` | Jednoduché API, migrácie schémy, obrazovky sa samy obnovia pri zmene dát (`useLiveQuery`). |
| Komponenty a vzhľad | **MUI** (Material UI) s vlastnou témou | Hotové komponenty (zoznamy, dialógy, spodná lišta…); téma približne podľa Material Design 3. |
| Dlhé zoznamy | **@tanstack/react-virtual** | Vykreslí len viditeľné riadky, takže zoznam s 5 000 kartami sa posúva plynulo aj na mobile (NF-02). |
| Smerovanie | **React Router** (HashRouter) | Navigácia medzi obrazovkami; hash adresy fungujú na GitHub Pages bez ďalších trikov. |
| Overenie súborov | **zod** | Bezpečne overí importovaný alebo synchronizačný súbor skôr, než sa niečo zapíše (P-08). |
| Testy | **Vitest**, `fake-indexeddb` | Rýchle automatické testy pravidiel aj databázy priamo vo Vite. |
| Kvalita kódu | **ESLint**, **Prettier** | Jednotný štýl, odhalenie chýb ešte pred spustením. |
| Hosting | **GitHub Pages** + GitHub Actions | Zadarmo, HTTPS (PWA ho vyžaduje), automatické nasadenie po každom pushi. |

Písmo je systémové (Roboto na Androide, Segoe UI na Windowse). Žiadne písma ani knižnice sa nenačítavajú z cudzích serverov, aby appka fungovala offline a nič neodchádzalo bez akcie používateľa (NF-04). Jazyky sa označujú **skratkou a farbou**, nie emoji vlajkou, lebo Windows vlajky nezobrazuje. Poradie Mojich jazykov sa mení **šípkami hore a dole**, takže netreba knižnicu na ťahanie.

## 3. Štruktúra projektu

```
moj-slovnik/
├─ docs/                  # dokumentácia 01–06 a wireframy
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

- **Odvodené ID** zabránia duplicitám po synchronizácii: nemčina je na každom zariadení `de`, tag *Chémia* je `chémia` a nemecká verzia karty je `<cardId>:de`.
- **Stav karty a Leitnerov priečinok sa neukladajú**, počítajú ich funkcie v `src/domain` z verzií a pokusov.
- **Zabudované jazyky** sú v `src/data/languages.ts`; do databázy sa jazyk zapíše, až keď ho používateľ pridá medzi Moje jazyky alebo vytvorí vlastný.
- **Migrácie:** existujúca verzia schémy sa nikdy nemení. Nové *neindexované* pole nepotrebuje novú verziu; nový index alebo prevod dát áno (`db.version(2)`).
- **Hľadanie:** pri štarte sa z verzií vytvorí v pamäti zoznam normalizovaných textov (bez diakritiky, malými písmenami). Pri 5 000 kartách trvá filtrovanie pár milisekúnd (NF-02).

## 5. Pravidlá v kóde

Každé pravidlo z [02, časť 7](02_SPECIFIKACIA.md#7-pravidlá-aplikácie) má jedno miesto v kóde a vlastné testy:

| Pravidlo | Súbor | Hlavná funkcia | Testy |
| --- | --- | --- | --- |
| P-01 Inbox | `domain/cardStatus.ts` | `cardStatus(versions)` | `cardStatus.test.ts` |
| P-02 a P-07 Precvičovanie | `domain/practice.ts` | `isPracticable(versions)`, `pickLanguagePair(card, history, filter, random)` | `practice.test.ts` |
| P-03 Hodnotenie odpovede | `domain/grading.ts` | `gradeAnswer(answer, version, language)` | `grading.test.ts` |
| P-04 Duplicita | `domain/duplicates.ts` | `findDuplicates(text, languageId, index)` | `duplicates.test.ts` |
| P-05 Názov karty | `domain/cardTitle.ts` | `cardTitle(card, versions, myLanguages)` | `cardTitle.test.ts` |
| P-06 Tagy | `domain/tags.ts` | `tagId(name)` | `tags.test.ts` |
| P-08 Import | `domain/snapshot.ts` | `validateSnapshot(json)` | `snapshot.test.ts` |
| P-11 Leitner | `domain/leitner.ts` | `leitnerState(attempts, today)` | `leitner.test.ts` |
| P-12 Zlúčenie | `domain/merge.ts` | `mergeSnapshots(local, incoming)` | `merge.test.ts` |
| P-13 LLM most | `domain/llmFormat.ts` | `buildLlmPrompt(cards, languages)`, `parseLlmAnswer(text, inboxMap)` | `llmFormat.test.ts` |

Spoločné pomocné funkcie (normalizácia textu, odstránenie diakritiky, vzdialenosť a rozdiel dvoch textov) sú v `domain/text.ts`.

**Čas a náhoda ako parameter:** funkcie v `src/domain` nikdy nečítajú `Date.now()` ani `Math.random()`. Dostávajú ich ako parameter. Aktuálny čas v celej appke poskytuje jediná funkcia v `services/clock.ts`, ktorú vie režim vývojára posunúť (US-8.3). Testy tak dávajú vždy rovnaký výsledok.

## 6. Kľúčové algoritmy

### Hodnotenie odpovede (P-03)
1. Odpoveď aj každý správny tvar sa upravia: `normalize('NFKC')`, orezanie a zlúčenie medzier, odstránenie interpunkcie ¿ ¡ ? ! . , ; : na začiatku a konci, zjednotenie apostrofov a pomlčiek.
2. Presná zhoda → `correct`.
3. Zhoda po prevedení na malé písmená a/alebo po odstránení diakritiky → `warning` s dôvodom *veľké písmeno* a/alebo *diakritika*. Diakritika sa odstraňuje **len z latinských písmen**: `normalize('NFD')` a odstránenie kombinovaných znamienok iba za latinským písmenom, plus ß → ss. Japonské a ruské znaky ostávajú nezmenené.
4. Ak má jazyk zoznam členov: zhoda s tvarom bez člena → `wrong`, dôvod *chýba člen*; iný člen zo zoznamu a inak zhoda → `wrong`, dôvod *zlý člen*.
5. Inak `wrong`; ak je Levenshteinova vzdialenosť od najbližšieho tvaru ≤ 1 (slová do 5 znakov) alebo ≤ 2 (dlhšie), dôvod *preklep*. Vráti sa aj najbližší tvar a rozdiel na zvýraznenie.

### Stav karty (P-01)
`cardStatus(versions)` vráti `'inbox'`, ak má karta menej ako dve nezmazané verzie, inak `'processed'`. Pri Inboxe vráti aj dôvod: `'no-language'` alebo `'missing-translation'`.

### Leitnerov systém (P-11)
1. Pokusy karty sa zoradia podľa času. Začína sa v priečinku 1, karta je na rade.
2. Pre každý pokus sa zistí, či bola karta v tom čase **na rade** (od poslednej hodnotenej odpovede uplynulo 1, 2, 4, 8 alebo 16 kalendárnych dní podľa priečinka).
3. **Hodnotená odpoveď** (karta na rade, alebo akákoľvek nesprávna odpoveď) zmení priečinok:
   - platný výsledok nesprávne → 1,
   - `correct` z písania, nie opravený → +1, najviac 5,
   - `warning`, kartička „Vedel som“ alebo opravený pokus → +1, najviac 4; z 5 sa neklesá.
4. Ostatné pokusy sa len ponechajú v histórii.
5. Výsledok: `{ box, due, nextDue }` pre zadaný `today`.

### Zlúčenie (P-12)
1. Pre každú tabuľku sa záznamy spoja podľa `id` (vďaka odvodeným ID sa rovnaký jazyk, tag aj verzia spoja automaticky).
2. Záznam len na jednej strane sa pridá. Ak je na oboch, vyhrá vyšší `updatedAt`; pri rovnosti vyšší `updatedBy`.
3. Pokusy sa zjednotia podľa `id`; `corrected` sa spojí logickým ALEBO.
4. Všetko sa zapíše v **jednej transakcii** (celé alebo nič). Vráti sa súhrn zmien a zoznam možných duplicitných kariet (P-04).

### LLM formát (P-13, [02, časť 8](02_SPECIFIKACIA.md#8-formát-llm-mostu))
- **Export:** zadanie (Moje jazyky, formát, pravidlo o členoch) + riadky `[n] slovo`. Mapa `n → id karty` sa uloží do `settings`, aby prežila zatvorenie appky.
- **Import:** najprv sa odstránia „ozdoby“ (bloky ```, `**`, odrážky `-` a `1.`). Každý riadok sa rozdelí podľa `|`; časti v tvare `KÓD: text`, `tagy: …`, `poznámka: …`; tvary podľa `/`. Kódy aj párovanie podľa textu sú bez ohľadu na veľkosť písmen. Neznámy kód alebo nečitateľný riadok = chyba v náhľade, nič sa nezahodí.
- **Náhľad:** text odpovede je v upraviteľnom poli a náhľad kariet pod ním sa pri každej zmene prepočíta. Chyby sa teda opravujú priamo v texte.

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
- **Klávesové skratky na PC:** podľa [05, časť 7](05_UI_A_OBRAZOVKY.md#7-klávesové-skratky-počítač) (hook `useShortcuts`, nereaguje počas písania do poľa).
- **Schránka:** „Kopírovať pre LLM“ používa `navigator.clipboard.writeText`. Odpoveď z LLM sa vkladá do textového poľa (Ctrl+V alebo podržaním), takže netreba povolenie na čítanie schránky.
- **Rozloženie na PC:** pri odovzdaní bočný panel a obsah v jednom strednom stĺpci; zoznam a detail vedľa seba sú cieľ verzie 1.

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
| **Testy pravidiel** | všetky funkcie v `src/domain` (časť 5) | Vitest | pri každej story, pred každým commitom |
| **Testy databázy** | repozitáre, migrácie, import a zlúčenie | Vitest + fake-indexeddb | pri zmenách v `src/db` |
| **Ručné testy** | akceptačné kritériá v [04](04_USER_STORIES.md) a scenáre A až H v [02](02_SPECIFIKACIA.md#12-overovacie-scenáre) | Android (Chrome), Windows (Edge) | po každej fáze a pred odovzdaním |
| **Test s ľuďmi a meranie** | NF-05 (3 ľudia bez návodu), NF-01 (stopky) | ručne | fáza 8 |
| **Automaticky na GitHube** | testy a zostavenie pri každom pushi | GitHub Actions | stále; pri chybe sa appka nenasadí |

Zásady:
- **Každý príklad z dokumentácie je aj test.** Príklady pri pravidlách v 02 a časti *Príklad* v 04 sa prepíšu do testov.
- **Pri oprave chyby najprv test,** ktorý chybu zachytí, potom oprava.
- Neautomatizujeme testy každého tlačidla; UI sa overuje ručne podľa 04.

Ukážka testov pre hodnotenie odpovede (P-03):

```ts
it('chýbajúci člen je chyba', () => {
  expect(gradeAnswer('Apfel', derApfel, german)).toMatchObject({ result: 'wrong', reason: 'missing-article' });
});
it('veľké písmeno je len upozornenie', () => {
  expect(gradeAnswer('der apfel', derApfel, german)).toMatchObject({ result: 'warning', reason: 'case' });
});
it('diakritika je len upozornenie', () => {
  expect(gradeAnswer('zelezo', zelezo, slovak)).toMatchObject({ result: 'warning', reason: 'diacritics' });
});
it('japonské znamienko nie je diakritika', () => {
  expect(gradeAnswer('かき', gaki, japanese)).toMatchObject({ result: 'wrong' });
});
```

## 11. Poradie implementácie

Tri týždne do odovzdania ([01, časť 8](01_INICIATIVA.md#8-roadmap)). **Deň** znamená jeden pracovný blok (zhruba 3 až 4 hodiny); víkendy a iné predmety plán posunú, preto je na konci rezerva a poistka.

Najprv vzniknú **všetky pravidlá ako čisté funkcie s testami** (fáza 1). Neskoršie obrazovky ich už len používajú, takže sa dá každá story dokončiť a odškrtnúť v čase, keď sa robí.

| Dni | Fáza | Stories | Výsledok |
| --- | --- | --- | --- |
| 1 | 0 Založenie | US-8.1 | projekt (Vite, TypeScript, MUI, Dexie, Vitest, PWA), repozitár, **nasadenie prázdnej appky na GitHub Pages a inštalácia na telefón hneď prvý deň** |
| 2–4 | 1 Jadro | US-10.1, US-5.1, US-8.3 | databáza s odvodenými ID a synchronizačnými poľami, zabudované jazyky a Moje jazyky, **pravidlá P-01 až P-13 s testami**, hodiny appky, ukážkové dáta a posun dňa |
| 5–6 | 2 Slovník | US-1.1 – 1.6 | karty, tvary, tagy, vlastné jazyky, duplicity |
| 7–8 | 3 Zachytenie | US-2.1 – 2.4, US-2.6, US-6.2 | Quick Add, Inbox, zdieľanie na Androide, inštalácia |
| 9–10 | 4 Prehliadanie | US-3.1 – 3.4 | virtualizovaný zoznam s prekladmi a počtom naučených, hľadanie, filtre, detail |
| 11–13 | 5 Precvičovanie | US-4.9, 4.10, 4.1 – 4.3, 4.5 – 4.8, 4.11 | Dnes na zopakovanie, oba režimy, hodnotenie, oprava, výsledok, história, kartičky |
| 14–15 | 6 Dáta | US-6.3, US-6.4, US-10.2 | export, import so zlúčením, synchronizácia |
| 16–17 | 7 LLM most | US-9.1, US-9.2 | kopírovanie a vloženie s náhľadom |
| 18–19 | 8 Doladenie | US-6.1, US-7.1 – 7.3 | offline, prázdne stavy, chyby, rozloženie na PC, skratky |
| 20 | 8 Overenie | US-8.2 | scenáre A až H na reálnych zariadeniach, test s 3 ľuďmi (NF-05), meranie NF-01 |
| 21 | – | – | rezerva, príprava na obhajobu (ukážkové dáta, testy, commity po stories) |
| po odovzdaní | – | US-2.5, 2.7, 2.8, 3.5, 4.4, 5.2, 5.3, 9.3 | zvyšok verzie 1 vrátane PC so zoznamom a detailom vedľa seba |

**Poistka:** ak je na konci dňa 13 sklz viac ako 3 dni, presunie sa za odovzdanie v tomto poradí: kartičky (US-4.11), úpravy textu v náhľade LLM mostu (ostane len potvrdenie), rozloženie pre PC (ostane mobilné rozloženie na strede obrazovky). Priority v 04 sa vtedy zmenia na Should. Jadro (pravidlá, Inbox, precvičovanie, synchronizácia) sa nepresúva.

## 12. Spustenie a nasadenie

**Potrebné:** Node.js (LTS), Git, editor (napr. VS Code), Edge alebo Chrome, telefón s Androidom.

```bash
npm install        # nainštaluje závislosti
npm run dev        # vývoj na PC: http://localhost:5173
npm test           # automatické testy
npm run lint       # kontrola kódu
npm run build      # zostavenie na nasadenie
npm run preview    # skúška zostavenej appky
```

**Testovanie na telefóne:** funkcie PWA (inštalácia, offline, Zdieľať) fungujú len cez HTTPS alebo `localhost`.
- **Bežne:** každý push do vetvy `main` spustí GitHub Actions: testy → zostavenie → nasadenie na GitHub Pages. Na telefóne sa otvorí verejná adresa.
- **Ladenie:** telefón pripojený USB káblom, v Chrome na PC `chrome://inspect` → *Port forwarding* `5173 → localhost:5173`. Telefón potom vidí vývojovú verziu ako `localhost`.

**Nastavenie pre GitHub Pages:** `base: '/moj-slovnik/'` vo `vite.config.ts` (názov repozitára).

## 13. Technické rozhodnutia a alternatívy

| Rozhodnutie | Zvažované alternatívy | Prečo takto |
| --- | --- | --- |
| React | Vue, Svelte | najrozšírenejší, najlepšia podpora AI, autor JavaScript trochu pozná |
| TypeScript strict | JavaScript | chyby skôr, presnejší kód od AI |
| Vite + vite-plugin-pwa | Next.js | statická appka bez servera; Next.js je zbytočne zložitý |
| Dexie (IndexedDB) | čistá IndexedDB, SQLite (WASM), localStorage | jednoduché API, migrácie, reaktívne dotazy; localStorage je malé a nevhodné na dáta |
| Odvodené ID pre jazyky, tagy a verzie | náhodné UUID všade | rovnaký záznam z dvoch zariadení je po zlúčení jeden (P-12) |
| MUI s témou M3 | Material Web, vlastné komponenty, Tailwind | hotové a odladené komponenty pre React |
| @tanstack/react-virtual | bez virtualizácie, react-window | plynulý zoznam s 5 000 kartami; funguje s ľubovoľnými komponentmi |
| Šípky na poradie jazykov | knižnica na ťahanie | menej závislostí, ľahšie na mobile aj s klávesnicou |
| Skratka a farba jazyka | emoji vlajky | Windows vlajky nezobrazuje |
| HashRouter | BrowserRouter | GitHub Pages nevie presmerovať neznáme adresy na appku |
| Celý slovník v synchronizačnom súbore | len zmeny (delta) | jednoduchšie a odolnejšie voči chybám |
| `.txt` pri zdieľaní na Androide | `.json` | Chrome nedovolí zdieľať `.json` |
| Vitest | Jest | priamo pre Vite, rýchly, rovnaká konfigurácia |
| GitHub Pages | Netlify, Vercel | zadarmo, rovno pri repozitári, HTTPS |

## 14. Známe obmedzenia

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
