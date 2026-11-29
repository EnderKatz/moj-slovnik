# 📖 Môj slovník

> Osobný viacjazyčný slovník. **Tvoje slová, tvoje dáta.**

Školský a zároveň osobný projekt · webová aplikácia (PWA) pre **Windows a Android** (iPhone neskôr) · funguje offline · bez účtu a bez servera

**Stav:** 📝 fáza návrhu: dokumentácia, wireframy a technický návrh sú hotové, kód ešte nevznikol. Verzia dokumentácie: **0.4** (po nezávislej kontrole).

---

## O čo ide

Môj slovník nie je prekladač. Je to miesto, kam si ukladám slová, na ktoré narazím: na hodine, v knihe, v seriáli, v hre alebo na webe. Ku každému slovu postupne doplním, ako sa povie v ďalších jazykoch, a potom si ho precvičujem. Z roztrúsených slovíčok tak vzniká **moja knižnica slov**, niečo ako knižnica hier na Steame: všetko, čo som sa naučil, pokope a s prehľadom, čo už viem.

## Ako to funguje

1. **Zachyť:** slovo uložím za pár sekúnd. Tlačidlom **+** alebo cez **Zdieľať → Môj slovník** z inej appky na Androide (neskôr aj **pravým tlačidlom** v prehliadači na PC). Slovo počká v Inboxe.
2. **Spracuj:** na PC doplním jazyk a preklady. Ručne alebo hromadne: skopírujem Inbox do svojho LLM a jeho odpoveď vložím späť (bez API).
3. **Precvič:** appka mi každý deň povie, čo mám zopakovať (Leitnerov systém). Odpovedám písaním alebo kartičkami, klasicky (*jablko → DE*) alebo krížom medzi jazykmi (*la manzana → JP*).

Takto môže vyzerať jedna karta:

```
JABLKO
  SK  jablko
  EN  apple
  DE  der Apfel
  ES  la manzana
  JP  りんご / ringo
  #   ovocie, food, everyday
```

Funguje to aj mimo bežných jazykov, napríklad pre latinčinu či chémiu:

```
ŽELEZO
  LAT ferrum
  EN  iron
  SK  železo
  #   chémia, kov, element
```

## Dve zariadenia, dve roly

| Zariadenie | Rola |
| --- | --- |
| **PC (Windows)** | pracovisko: budovanie slovníka, spracovanie Inboxu, LLM most, precvičovanie písaním |
| **Mobil (Android)** | do vrecka: zachytenie slova, pozretie slovníka, precvičovanie písaním (aj perom) alebo kartičkami |

Dáta sa medzi nimi prenášajú **synchronizačným súborom** so zlúčením zmien. Nie je na to potrebný vlastný server.

## Dokumentácia

| # | Dokument | O čom je |
| --- | --- | --- |
| 01 | [Iniciatíva](docs/01_INICIATIVA.md) | Prečo projekt vzniká, pre koho je, ciele, rozsah, rozhodnutia, riziká, spôsob vývoja |
| 02 | [Špecifikácia](docs/02_SPECIFIKACIA.md) | Požiadavky, dátový model, **pravidlá aplikácie**, formát LLM mostu, scenáre, rozhodnutia |
| 03 | [Epicy](docs/03_EPICY.md) | Veľké celky práce a ich závislosti |
| 04 | [User stories](docs/04_USER_STORIES.md) | Príbehy používateľa s akceptačnými kritériami |
| 05 | [UI a obrazovky](docs/05_UI_A_OBRAZOVKY.md) | UI princípy, navigácia, wireframy pre Android, iPhone a počítač, toky |
| 06 | [Technický návrh](docs/06_TECHNICKY_NAVRH.md) | Technológie, architektúra, štruktúra kódu, dátový model v kóde, testy, poradie implementácie |
| AI | [CLAUDE.md](CLAUDE.md) | Návod pre AI asistenta: postup po stories, pevné obmedzenia, štýl kódu a testy |

Odporúčané poradie čítania: **01 → 02 → 05 → 03 → 04 → 06**. Pravidlá (napr. ako sa hodnotí odpoveď) sú zapísané **len v 02**, ostatné dokumenty na ne odkazujú.

## Rozsah v skratke

**Na odovzdanie** (3 týždne, všetky stories s prioritou Must):
- slovník: slovo vo viacerých jazykoch a tvaroch, tagy, poznámka, vlastné „jazyky“ (latinčina, odborné pojmy),
- Quick Add, Inbox a zdieľanie slova z inej appky na Androide,
- LLM most: hromadné spracovanie Inboxu cez vlastné LLM, s náhľadom pred uložením,
- zoznam s prekladmi a počtom naučených slov, vyhľadávanie, filtre, detail,
- precvičovanie: klasické aj Multilanguage Thinking, písaním aj kartičkami, presné hodnotenie vrátane členov,
- Leitnerov systém a „Dnes na zopakovanie“,
- export, import so zlúčením a ručná synchronizácia medzi PC a mobilom,
- offline, inštalácia na Windows a Android, ukážkové dáta na obhajobu.

**Po odovzdaní, vo verzii 1:** ikona „Nové slovo“, pravé tlačidlo v prehliadači na PC, zakrývanie prekladov, filter precvičovania, tmavý režim, správa tagov a ďalšie drobnosti. Čo príde ešte neskôr (Moja knižnica so štatistikami, Daily s postavičkami, iPhone…), je v [Iniciatíve, časť Roadmap](docs/01_INICIATIVA.md#8-roadmap).

## Technológie

| Oblasť | Voľba | Prečo |
| --- | --- | --- |
| Platforma | Webová aplikácia (PWA) | Jeden kód pre Windows aj Android (neskôr iPhone); inštaluje sa cez Edge alebo Chrome ako bežný program či appka |
| Jazyk a framework | TypeScript + React, Vite | Najrozšírenejšie, najlepšia podpora AI |
| Vzhľad | MUI s témou podľa Material Design 3, jazyky ako skratka a farba | Hotové komponenty, prirodzené na Androide, dobré aj na PC |
| Dlhé zoznamy | @tanstack/react-virtual | Plynulé posúvanie aj pri 5 000 kartách |
| Dáta | IndexedDB cez knižnicu Dexie | Bez servera, súkromie, okamžitá odozva |
| Offline a inštalácia | Service worker a manifest (vite-plugin-pwa) | Appka funguje bez internetu, je v ponuke Zdieľať na Androide |
| Synchronizácia | Súbor so zlúčením zmien | Bez vlastného servera; automatický prenos len možno neskôr |
| AI v appke | Žiadne API vo verzii 1 | LLM most cez schránku; vlastné LLM používateľa |
| Testy | Vitest | Automatické testy všetkých pravidiel |
| Hosting | GitHub Pages + GitHub Actions | Zadarmo, HTTPS, nasadenie po každom pushi |

Podrobnosti a dôvody sú v [technickom návrhu](docs/06_TECHNICKY_NAVRH.md).

## Ako vzniká

Kód bude vznikať **s pomocou AI podľa špecifikácie** (po anglicky *spec-driven development*): dokumenty v `docs/` sú zadanie, kód sa píše postupne story po story a každá sa overí podľa svojich akceptačných kritérií. Postup je v [Iniciatíve, časť 11](docs/01_INICIATIVA.md#11-spôsob-vývoja-s-ai-podľa-špecifikácie), pokyny pre AI v [CLAUDE.md](CLAUDE.md) a poradie práce na 3 týždne v [technickom návrhu](docs/06_TECHNICKY_NAVRH.md#11-poradie-implementácie).

## Autor

EnderKatz · 2026
