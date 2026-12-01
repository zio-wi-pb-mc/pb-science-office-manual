# Co robić teraz — 1 grudnia

**Stan 01.12.2026:** `dev` = `ce2a3290`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/46715476453). Projekty są odczytywane z PostgreSQL, bez automatycznego fallbacku (#269). CRUD i testy dwóch kont są na dev. Odbiór Demo [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) pozostaje do wykonania.

## Najbliższe zajęcia i kolejny tydzień

| Zespół | Najbliższe zadania | Kolejny krok |
|---|---|---|
| A | [#248](https://github.com/zio-wi-pb-mc/pb-science-office/pull/248) — aktualizacja po #269, review; potem #250 → #251 → #252. [#264](https://github.com/zio-wi-pb-mc/pb-science-office/issues/264) niezależny odbiór. | CSV [#215](https://github.com/zio-wi-pb-mc/pb-science-office/issues/215), porównanie kwot, podłączenie wspólnego słownika #256. |
| B | [#261](https://github.com/zio-wi-pb-mc/pb-science-office/pull/261) → [#262](https://github.com/zio-wi-pb-mc/pb-science-office/pull/262) → [#268](https://github.com/zio-wi-pb-mc/pb-science-office/pull/268) oraz [#263](https://github.com/zio-wi-pb-mc/pb-science-office/pull/263) po modelu i formularzu. Testy [#245](https://github.com/zio-wi-pb-mc/pb-science-office/issues/245). | #253, odbiór obu formularzy, pomoc w UI i testach finansów po domknięciu F02. |
| C | [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) na dev, [#230](https://github.com/zio-wi-pb-mc/pb-science-office/issues/230) restore, [#239](https://github.com/zio-wi-pb-mc/pb-science-office/pull/239) poprawki raportu. | [#233](https://github.com/zio-wi-pb-mc/pb-science-office/issues/233)/#247 naprawa CI; [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266) reverse proxy i TLS, wsparcie E/D. |
| D | [#259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) i [#265](https://github.com/zio-wi-pb-mc/pb-science-office/issues/265) — zweryfikować rekordy wieloletnie; potwierdzenie mapowania wydziałów #256 na danych źródłowych. | Próbna migracja, raport zgodności, uzgodnić z A zakres finansów. |
| E | [#173](https://github.com/zio-wi-pb-mc/pb-science-office/issues/173)/#272 peer review, [#270](https://github.com/zio-wi-pb-mc/pb-science-office/pull/270) dokumentacja odmów, [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) macierz ról. | [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249) lokalny SAML2 i metadane; review #271. |
| F | [#257](https://github.com/zio-wi-pb-mc/pb-science-office/pull/257) review i integracja, [#256](https://github.com/zio-wi-pb-mc/pb-science-office/issues/256) słownik wydziałów (priorytet), [#271](https://github.com/zio-wi-pb-mc/pb-science-office/pull/271) panel przypisań. | Koordynacja integracji A/D/E, #213 i odbiór #246. |

Studenci samodzielnie scalają PR-y do dev po review i zielonym CI. Najpierw domykamy bieżące prace. Liderzy uzgadniają zależności i recenzentów w istniejących Issues; nowe zadania tylko w razie potrzeby.

## Zadania i wykonawcy

| Kto | Zadanie | Oczekiwany wynik |
|---|---|---|
| A — @dperkowski | [#214](https://github.com/zio-wi-pb-mc/pb-science-office/issues/214), PR #248/250/251/252 | Trwałe operacje, saldo, integracja i testy |
| A — @Olinda-M | [#264](https://github.com/zio-wi-pb-mc/pb-science-office/issues/264) | Niezależny odbiór finansów, kwoty i uprawnienia na #252 |
| A — @mielonxd | [#215](https://github.com/zio-wi-pb-mc/pb-science-office/issues/215) | CSV pełnej przefiltrowanej listy dostępnych projektów; wspólny filtr #257, raport kwot na #252 |
| B — @Camed | [#241](https://github.com/zio-wi-pb-mc/pb-science-office/issues/241), [#253](https://github.com/zio-wi-pb-mc/pb-science-office/issues/253) | Model F02; następnie poprawka niestabilnego testu F01 |
| B — @karichil | [#242](https://github.com/zio-wi-pb-mc/pb-science-office/issues/242) | Formularz i walidacja F02 |
| B — @Hackeristi | [#243](https://github.com/zio-wi-pb-mc/pb-science-office/issues/243) | Po #261/#262 pozostawić tylko widoki i szablony; zachować migrację 0002 |
| B — @patrycjachocko | [#244](https://github.com/zio-wi-pb-mc/pb-science-office/issues/244) | PR #268: aktualizacja testów po zmianach #262, CI |
| B — @Zapsiu | [#245](https://github.com/zio-wi-pb-mc/pb-science-office/issues/245) | Testy widoków, CSRF, odmowy dostępu na gałęzi F02 |
| C — @Grinnazar | [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) | Odbiór dwóch kont i CRUD na dev, PASS/FAIL |
| C — @wersosn | [#238](https://github.com/zio-wi-pb-mc/pb-science-office/issues/238), [PR #239](https://github.com/zio-wi-pb-mc/pb-science-office/pull/239) | Dokończyć odbiór raportu; niezależne review/testy C |
| C — @Maciek-Sawicki | [#230](https://github.com/zio-wi-pb-mc/pb-science-office/issues/230) | Niezależne potwierdzenie backup/restore na osobnej bazie |
| C — @kolyasiquez | [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266) | Reverse proxy i HTTPS na osobnym hoście; wsparcie SAML2 |
| C — @Leucist | [#217](https://github.com/zio-wi-pb-mc/pb-science-office/issues/217), [#233](https://github.com/zio-wi-pb-mc/pb-science-office/issues/233) | Koordynacja stagingu i naprawa CI #247 |
| D — @TS40 | [#216](https://github.com/zio-wi-pb-mc/pb-science-office/issues/216), [PR #259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) | Adapter ORM #259; klucz z rokiem potwierdzony przez F; sprawdzić przypadki źródłowe i wydzial.id_w (#256) |
| D — @Orangunio | [#265](https://github.com/zio-wi-pb-mc/pb-science-office/issues/265) | Niezależna kontrola migracji: liczby, lata, odrzucenia, sumy |
| E — @CzaroAmaro | [#173](https://github.com/zio-wi-pb-mc/pb-science-office/issues/173) | Testy #272 scalone; potwierdzić kontrakt i peer review #173, ustalić przypisania z F |
| E — @Emili-d | [#181](https://github.com/zio-wi-pb-mc/pb-science-office/issues/181), [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) | PR #270: aktualizacja scenariuszy; z A uzgodnić testy odmów finansów |
| E — @michalborawski | [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249), [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) | SAML2 lokalnie, metadane i kontrakt uprawnień |
| F — @Pawelkoz201 | [#213](https://github.com/zio-wi-pb-mc/pb-science-office/issues/213), review #272 | #254 zakończone; koordynacja integracji i kontraktów A/D/E |
| F — @lukaszbondar1 | [#255](https://github.com/zio-wi-pb-mc/pb-science-office/issues/255), [PR #257](https://github.com/zio-wi-pb-mc/pb-science-office/pull/257) | Wyszukiwanie ORM i paginacja: CI PASS, peer review i integracja |
| F — @Patryk-Bura | [#221](https://github.com/zio-wi-pb-mc/pb-science-office/issues/221), [#256](https://github.com/zio-wi-pb-mc/pb-science-office/issues/256) | CRUD #221 zakończone; wdrożyć uzgodniony słownik wydziałów (M), niezależnie od weryfikacji dumpa |
| F — @NacomiTagiera | [#267](https://github.com/zio-wi-pb-mc/pb-science-office/issues/267) | Bezpieczne nadawanie i odbieranie przypisań w Django admin |

Po zakończeniu bieżącego zadania zgłoś liderowi gotowość do review lub pomocy przy następnym. Nie otwieraj konkurencyjnego rozwiązania. Rozmiary zadań i punkty zgodnie z [#86](https://github.com/zio-wi-pb-mc/pb-science-office/issues/86).

## Wsparcie i zaległe odbiory

- C wspiera D w kontroli migracji (#265) i E w TLS/kontenerach (#249/#266).
- Po F02 B pomaga A w testach i UX bez przepisywania działającego UI.
- Recenzje zaległych prac: #224, #229, #228, #185, #225, #226, #272. Konkretni recenzenci wskazani w wątkach PR.
- Odbiór #230 i #204: podlinkować rzeczywiste wyniki. Zasady rozliczenia w #86.

[Start](index.md) · [Bieżące zadania](16-propozycje-zadan-po-audycie.md) · [Dashboard](19-dashboard-projektu.md) · [Plan do 31 stycznia](23-plan-do-31-stycznia.md)
