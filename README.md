# 📖 Môj slovník

> Osobný viacjazyčný slovník. **Tvoje slová, tvoje dáta.**

Školský a zároveň osobný projekt · webová aplikácia (PWA) pre **Windows a Android** · funguje offline · bez účtu a bez servera

**Stav:** 📝 fáza návrhu: dokumentácia, wireframy a technický návrh sú hotové, kód ešte nevznikol. Verzia dokumentácie: **0.5** (po hodnotení repozitára).

---

## O čo ide

Môj slovník nie je prekladač. Je to miesto, kam si ukladám slová, na ktoré narazím: na hodine, v knihe, v seriáli, v hre alebo na webe. Ku každému slovu postupne doplním, ako sa povie v ďalších jazykoch, a potom si ho precvičujem. Z roztrúsených slovíčok tak vzniká **moja knižnica slov**, niečo ako knižnica hier na Steame.

## Ako to funguje

1. **Zachyť:** slovo uložím tlačidlom **+** a Enterom alebo cez **Zdieľať → Môj slovník** z inej appky na Androide. Počká v Inboxe.
2. **Spracuj:** na PC doplním jazyk a preklady, ručne alebo hromadne cez svoje LLM (skopírujem Inbox a odpoveď vložím späť, bez API).
3. **Precvič:** appka mi každý deň povie, čo zopakovať (Leitnerov systém). Odpovedám písaním alebo kartičkami, klasicky (*jablko → DE*) alebo krížom medzi jazykmi (*la manzana → JP*).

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

PC je pracovisko (Inbox, LLM most, písanie), mobil je do vrecka (zachytenie, krátke kolo, kartičky). Dáta sa medzi nimi prenášajú **synchronizačným súborom** so zlúčením zmien, bez vlastného servera.

## Dokumentácia

| # | Dokument | O čom je |
| --- | --- | --- |
| 01 | [Iniciatíva](docs/01_INICIATIVA.md) | Prečo projekt vzniká, ciele, rozsah, rozhodnutia, roadmapa, riziká |
| 02 | [Špecifikácia](docs/02_SPECIFIKACIA.md) | Požiadavky, dátový model, **pravidlá aplikácie**, formát LLM mostu, scenáre, denník rozhodnutí |
| 03 | [Epicy](docs/03_EPICY.md) | Veľké celky práce a ich závislosti |
| 04 | [User stories](docs/04_USER_STORIES.md) | Príbehy používateľa s akceptačnými kritériami |
| 05 | [UI a obrazovky](docs/05_UI_A_OBRAZOVKY.md) | Princípy, navigácia, wireframy pre Android a počítač, toky |
| 06 | [Technický návrh](docs/06_TECHNICKY_NAVRH.md) | Technológie, architektúra, dátový model v kóde, testy, plán po behoch |
| AI | [CLAUDE.md](CLAUDE.md) | Návod pre AI asistenta: práca po behoch, pevné pravidlá, štýl kódu a testy |

Odporúčané poradie čítania: **01 → 02 → 05 → 03 → 04 → 06**. Pravidlá (napr. ako sa hodnotí odpoveď) sú zapísané **len v 02**, ostatné dokumenty na ne odkazujú.

**Rozsah:** na odovzdanie (3 týždne) sú všetky stories s prioritou Must, ostatné prídu vo verzii 1. Prehľad je v [Iniciatíve, časť 6](docs/01_INICIATIVA.md#6-rozsah), presný zoznam v [user stories](docs/04_USER_STORIES.md).

**Technológie:** React + TypeScript, Vite, Dexie (IndexedDB), MUI, PWA, Vitest a Playwright, GitHub Pages. Podrobnosti a dôvody sú v [technickom návrhu](docs/06_TECHNICKY_NAVRH.md#2-technológie).

## Ako vzniká

Kód bude vznikať **s pomocou AI podľa špecifikácie** (po anglicky *spec-driven development*): dokumenty v `docs/` sú zadanie a kód sa píše po malých behoch, jedno pravidlo alebo jedna story s testami. Postup je v [Iniciatíve, časť 11](docs/01_INICIATIVA.md#11-spôsob-vývoja-s-ai-podľa-špecifikácie), plán na 3 týždne v [technickom návrhu](docs/06_TECHNICKY_NAVRH.md#11-poradie-implementácie).

## Autor

EnderKatz · 2026
