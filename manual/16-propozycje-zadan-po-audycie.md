# Co robić teraz — zadania na początek grudnia

**Stan 30.11.2026:** trwały model projektów, CRUD i kontrola dostępu są już na `dev` (`aa93c8f8`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/45660791018)). Najpierw niezależny odbiór [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) i pokaz Działowi Nauki. Serwer testowy jest w uzgodnieniu; lokalnych testów nie odkładamy.

## Najbliższe zajęcia i kolejny tydzień

| Zespół | Najbliższe zadania | Kolejny krok |
|---|---|---|
| A | Finanse [PR #248](https://github.com/zio-wi-pb-mc/pb-science-office/pull/248) → [PR #250](https://github.com/zio-wi-pb-mc/pb-science-office/pull/250) → [PR #251](https://github.com/zio-wi-pb-mc/pb-science-office/pull/251) → [PR #252](https://github.com/zio-wi-pb-mc/pb-science-office/pull/252); niezależny odbiór [#264](https://github.com/zio-wi-pb-mc/pb-science-office/issues/264) | Raporty i CSV [#215](https://github.com/zio-wi-pb-mc/pb-science-office/issues/215), porównanie sald |
| B | F02 [PR #261](https://github.com/zio-wi-pb-mc/pb-science-office/pull/261) → [PR #262](https://github.com/zio-wi-pb-mc/pb-science-office/pull/262) → [PR #263](https://github.com/zio-wi-pb-mc/pb-science-office/pull/263), testy [#244](https://github.com/zio-wi-pb-mc/pb-science-office/issues/244)/[#245](https://github.com/zio-wi-pb-mc/pb-science-office/issues/245) | Naprawa testu F01 [#253](https://github.com/zio-wi-pb-mc/pb-science-office/issues/253); odbiór obu formularzy |
| C | Odbiór Demo [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246), backup [#230](https://github.com/zio-wi-pb-mc/pb-science-office/issues/230), reverse proxy [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266) | Wdrożenie testowe [#217](https://github.com/zio-wi-pb-mc/pb-science-office/issues/217) po udostępnieniu VM; role DB [PR #247](https://github.com/zio-wi-pb-mc/pb-science-office/pull/247) |
| D | Importer [PR #259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) i niezależna kontrola migracji [#265](https://github.com/zio-wi-pb-mc/pb-science-office/issues/265) | Mapowanie wydziałów i finansów z A/F |
| E | Uzgodnienie [#173](https://github.com/zio-wi-pb-mc/pb-science-office/issues/173)/[#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120), testy odmów [#181](https://github.com/zio-wi-pb-mc/pb-science-office/issues/181), SAML2 [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249) | Wspólne uprawnienia z F i metadane do administratora |
| F | Seed [#254](https://github.com/zio-wi-pb-mc/pb-science-office/issues/254), wyszukiwanie [#255](https://github.com/zio-wi-pb-mc/pb-science-office/issues/255), wydziały [#256](https://github.com/zio-wi-pb-mc/pb-science-office/issues/256), przypisania [#267](https://github.com/zio-wi-pb-mc/pb-science-office/issues/267) | Odbiór CRUD [#221](https://github.com/zio-wi-pb-mc/pb-science-office/issues/221), wsparcie integracji finansów i importera |

**Nie czekamy na inne zespoły:** testy i zależne PR-y przygotowujemy na uzgodnionych gałęziach. Po integracji powtarzamy CI na `dev`. Studenci samodzielnie scalają zaakceptowane PR-y.

## Zadania i wykonawcy

| Kto | Zadanie | Oczekiwany wynik |
|---|---|---|
| A — @dperkowski | [#214](https://github.com/zio-wi-pb-mc/pb-science-office/issues/214), PR #248/250/251/252 | Trwałe operacje, saldo, integracja i testy |
| A — @Olinda-M | [#264](https://github.com/zio-wi-pb-mc/pb-science-office/issues/264) **nowe** | Niezależny odbiór finansów, kwoty i uprawnienia na #252 |
| A — @mielonxd | [#215](https://github.com/zio-wi-pb-mc/pb-science-office/issues/215) | CSV listy projektów już na dev; raport kwot na gałęzi finansów |
| B — @Camed | [#241](https://github.com/zio-wi-pb-mc/pb-science-office/issues/241), [#253](https://github.com/zio-wi-pb-mc/pb-science-office/issues/253) | Model F02; następnie poprawka niestabilnego testu F01 |
| B — @karichil | [#242](https://github.com/zio-wi-pb-mc/pb-science-office/issues/242) | Formularz i walidacja F02 |
| B — @Hackeristi | [#243](https://github.com/zio-wi-pb-mc/pb-science-office/issues/243) | Widoki F02 na dev; bez przebudowy F01 |
| B — @patrycjachocko | [#244](https://github.com/zio-wi-pb-mc/pb-science-office/issues/244) | Testy modelu i formularza na gałęziach #261/#262 |
| B — @Zapsiu | [#245](https://github.com/zio-wi-pb-mc/pb-science-office/issues/245) | Testy widoków, CSRF, odmowy dostępu na gałęzi F02 |
| C — @Grinnazar | [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) | Odbiór dwóch kont i CRUD na dev, PASS/FAIL |
| C — @wersosn | [#238](https://github.com/zio-wi-pb-mc/pb-science-office/issues/238), [PR #239](https://github.com/zio-wi-pb-mc/pb-science-office/pull/239) | Dokończyć odbiór raportu; niezależne review/testy C |
| C — @Maciek-Sawicki | [#230](https://github.com/zio-wi-pb-mc/pb-science-office/issues/230) | Niezależne potwierdzenie backup/restore na osobnej bazie |
| C — @kolyasiquez | [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266) **nowe** | Lokalny reverse proxy /test/, static, przekierowania, cookies |
| C — @Leucist | [#217](https://github.com/zio-wi-pb-mc/pb-science-office/issues/217), [#233](https://github.com/zio-wi-pb-mc/pb-science-office/issues/233) | Koordynacja stagingu i naprawa CI #247 |
| D — @TS40 | [#216](https://github.com/zio-wi-pb-mc/pb-science-office/issues/216), [PR #259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) | Adapter ORM i uzgodnienie klucza historycznego |
| D — @Orangunio | [#265](https://github.com/zio-wi-pb-mc/pb-science-office/issues/265) **nowe** | Niezależna kontrola migracji: liczby, lata, odrzucenia, sumy |
| E — @CzaroAmaro | [#173](https://github.com/zio-wi-pb-mc/pb-science-office/issues/173) | Zachować tylko brakujące poprawki z #240, ustalić przypisania z F |
| E — @Emili-d | [#181](https://github.com/zio-wi-pb-mc/pb-science-office/issues/181), [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) | Macierz i wykonywalne testy odmów, także finansów |
| E — @michalborawski | [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249), [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) | SAML2 lokalnie, metadane i kontrakt uprawnień |
| F — @Pawelkoz201 | [#254](https://github.com/zio-wi-pb-mc/pb-science-office/issues/254) | Jawny seed i usunięcie fallbacku, wsparcie integracji |
| F — @lukaszbondar1 | [#255](https://github.com/zio-wi-pb-mc/pb-science-office/issues/255), [PR #257](https://github.com/zio-wi-pb-mc/pb-science-office/pull/257) | Wyszukiwanie i paginacja, rozwiązać konflikt, CI |
| F — @Patryk-Bura | [#221](https://github.com/zio-wi-pb-mc/pb-science-office/issues/221), [#256](https://github.com/zio-wi-pb-mc/pb-science-office/issues/256) | Odbiór CRUD i słownik wydziałów dla A/D |
| F — @NacomiTagiera | [#267](https://github.com/zio-wi-pb-mc/pb-science-office/issues/267) **nowe** | Bezpieczne nadawanie i odbieranie przypisań w Django admin |

Po zakończeniu bieżącego zadania zgłoś liderowi gotowość do review lub pomocy przy następnym. Nie otwieraj konkurencyjnego rozwiązania. Rozmiary zadań i punkty zgodnie z [#86](https://github.com/zio-wi-pb-mc/pb-science-office/issues/86).

## Pokaz i serwer testowy

- [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246): login, dwa konta, odmowy HTML/JSON, CRUD, F01; wynik na aktualnym `dev`.
- [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266): lokalna próba adresu `/test/` przed udostępnieniem VM.
- [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249): SAML2 równolegle; pierwszy pokaz może korzystać z kont testowych.
- [#265](https://github.com/zio-wi-pb-mc/pb-science-office/issues/265): zanonimizowany dump wyłącznie w izolowanym środowisku po sprawdzeniu warunków dostępu; pokaz na danych syntetycznych.

[Start](index.md) · [Aktualne zadania](16-propozycje-zadan-po-audycie.md) · [Dashboard i leaderboard](19-dashboard-projektu.md) · [Roadmapa](21-roadmap-3-tygodnie.md) · [Środowiska](18-srodowiska-mvp.md) · [Plan do 31 stycznia](23-plan-do-31-stycznia.md)
