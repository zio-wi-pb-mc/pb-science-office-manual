# Co robić teraz — 2 grudnia

**Stan 02.12.2026:** `dev` = `cbb89a82`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/46867241625). Model F02 (#261), wyszukiwanie i paginacja (#257) oraz podstawowe operacje finansowe (#248) są na dev. Odbiór Demo [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) pozostaje do wykonania.

## Najbliższe zajęcia i kolejny tydzień

| Zespół | Najbliższe zadania | Kolejny krok |
|---|---|---|
| A | #248 scalony; [#250](https://github.com/zio-wi-pb-mc/pb-science-office/pull/250) review i integracja. #251 po #250 oraz uzgodnieniu #273; następnie #252. [#264](https://github.com/zio-wi-pb-mc/pb-science-office/issues/264) niezależny odbiór. | CSV [#215](https://github.com/zio-wi-pb-mc/pb-science-office/issues/215), porównanie kwot, podłączenie wspólnego słownika z #273 po integracji. |
| B | #261 scalony; [#262](https://github.com/zio-wi-pb-mc/pb-science-office/pull/262) poprawić model/migrację → [#268](https://github.com/zio-wi-pb-mc/pb-science-office/pull/268) oraz [#263](https://github.com/zio-wi-pb-mc/pb-science-office/pull/263) po modelu i formularzu. Testy [#245](https://github.com/zio-wi-pb-mc/pb-science-office/issues/245). | #253, odbiór obu formularzy, pomoc w UI i testach finansów po domknięciu F02. |
| C | [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) na dev, [#230](https://github.com/zio-wi-pb-mc/pb-science-office/issues/230) restore, [#239](https://github.com/zio-wi-pb-mc/pb-science-office/pull/239) poprawki raportu. | [#233](https://github.com/zio-wi-pb-mc/pb-science-office/issues/233)/#247 naprawa CI; [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266) reverse proxy i TLS, wsparcie E/D. |
| D | [#259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) i [#265](https://github.com/zio-wi-pb-mc/pb-science-office/issues/265) — zweryfikować rekordy wieloletnie; potwierdzenie mapowania wydziałów #256 na danych źródłowych. | Próbna migracja, raport zgodności, uzgodnić z A zakres finansów. |
| E | #173 zakończone; [#270](https://github.com/zio-wi-pb-mc/pb-science-office/pull/270) scenariusze, [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) macierz ról. | [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249) lokalny SAML2 i metadane; review #271. |
| F | #257 scalony; wsparcie eksportu #215, [#273](https://github.com/zio-wi-pb-mc/pb-science-office/pull/273) słownik wydziałów: konflikt po #248, aktualizacja i testy z finansami, [#271](https://github.com/zio-wi-pb-mc/pb-science-office/pull/271) panel przypisań. | Koordynacja integracji A/D/E, #213 i odbiór #246. |

Studenci samodzielnie scalają PR-y do dev po review i zielonym CI. Najpierw domykamy bieżące prace. Liderzy uzgadniają zależności i recenzentów w istniejących Issues; nowe zadania tylko w razie potrzeby.

## Zadania i wykonawcy

| Kto | Zadanie | Oczekiwany wynik |
|---|---|---|
| A — @dperkowski | [#214](https://github.com/zio-wi-pb-mc/pb-science-office/issues/214), PR #250/251/252 | #248 na dev; domknąć korekty, rezerwy i UI; uzgodnić #273 |
| A — @Olinda-M | [#264](https://github.com/zio-wi-pb-mc/pb-science-office/issues/264) | Niezależny odbiór finansów, kwoty i uprawnienia na #252 |
| A — @mielonxd | [#215](https://github.com/zio-wi-pb-mc/pb-science-office/issues/215) | CSV pełnej przefiltrowanej listy dostępnych projektów; wspólny filtr #257, raport kwot na #252 |
| B — @Camed | [#253](https://github.com/zio-wi-pb-mc/pb-science-office/issues/253) | Model F02 #241 zakończony; teraz poprawka testu F01 #253 |
| B — @karichil | [#242](https://github.com/zio-wi-pb-mc/pb-science-office/issues/242) | Formularz F02: usunąć rozbieżność due_date model/migracja 0002 |
| B — @Hackeristi | [#243](https://github.com/zio-wi-pb-mc/pb-science-office/issues/243) | Po #261/#262 pozostawić tylko widoki i szablony; zachować migrację 0002 |
| B — @patrycjachocko | [#244](https://github.com/zio-wi-pb-mc/pb-science-office/issues/244) | PR #268: testy po ujednoliceniu modelu i migracji #262, CI |
| B — @Zapsiu | [#245](https://github.com/zio-wi-pb-mc/pb-science-office/issues/245) | Testy widoków, CSRF, odmowy dostępu na gałęzi F02 |
| C — @Grinnazar | [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) | Odbiór dwóch kont i CRUD na dev, PASS/FAIL |
| C — @wersosn | [#238](https://github.com/zio-wi-pb-mc/pb-science-office/issues/238), [PR #239](https://github.com/zio-wi-pb-mc/pb-science-office/pull/239) | Dokończyć odbiór raportu; niezależne review/testy C |
| C — @Maciek-Sawicki | [#230](https://github.com/zio-wi-pb-mc/pb-science-office/issues/230) | Niezależne potwierdzenie backup/restore na osobnej bazie |
| C — @kolyasiquez | [#266](https://github.com/zio-wi-pb-mc/pb-science-office/issues/266) | Reverse proxy i HTTPS na osobnym hoście; wsparcie SAML2 |
| C — @Leucist | [#217](https://github.com/zio-wi-pb-mc/pb-science-office/issues/217), [#233](https://github.com/zio-wi-pb-mc/pb-science-office/issues/233) | Koordynacja stagingu i naprawa CI #247 |
| D — @TS40 | [#216](https://github.com/zio-wi-pb-mc/pb-science-office/issues/216), [PR #259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) | Adapter ORM #259; klucz z rokiem potwierdzony przez F; sprawdzić przypadki źródłowe i wydzial.id_w (#256) |
| D — @Orangunio | [#265](https://github.com/zio-wi-pb-mc/pb-science-office/issues/265) | Niezależna kontrola migracji: liczby, lata, odrzucenia, sumy |
| E — @CzaroAmaro | [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120), review #271 | #173 zakończone i rozliczone; uzgodnić szersze role oraz review panelu przypisań |
| E — @Emili-d | [#181](https://github.com/zio-wi-pb-mc/pb-science-office/issues/181), [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) | PR #270: aktualizacja scenariuszy; z A uzgodnić testy odmów finansów |
| E — @michalborawski | [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249), [#120](https://github.com/zio-wi-pb-mc/pb-science-office/issues/120) | SAML2 lokalnie, metadane i kontrakt uprawnień |
| F — @Pawelkoz201 | [#213](https://github.com/zio-wi-pb-mc/pb-science-office/issues/213), review #273 | #254 zakończone; koordynacja integracji i kontraktów A/D/E |
| F — @lukaszbondar1 | #215, #214 (review) | #255 zakończone; wsparcie eksportu, review #250 i integracji finansów |
| F — @Patryk-Bura | [#221](https://github.com/zio-wi-pb-mc/pb-science-office/issues/221), [#256](https://github.com/zio-wi-pb-mc/pb-science-office/issues/256) | PR #273: rozwiązać konflikt po #248, sprawdzić blokadę zmiany wydziału na rzeczywistych zapisach finansowych i testy regresji |
| F — @NacomiTagiera | [#267](https://github.com/zio-wi-pb-mc/pb-science-office/issues/267) | PR #271: poprawki współbieżności, CI PASS, końcowe review E/F |

Po zakończeniu bieżącego zadania zgłoś liderowi gotowość do review lub pomocy przy następnym. Nie otwieraj konkurencyjnego rozwiązania. Rozmiary zadań i punkty zgodnie z [#86](https://github.com/zio-wi-pb-mc/pb-science-office/issues/86).

## Wsparcie i zaległe odbiory

- C wspiera D w kontroli migracji (#265) i E w TLS/kontenerach (#249/#266).
- Po F02 B pomaga A w testach i UX bez przepisywania działającego UI.
- Recenzje zaległych prac: #224, #229, #228, #185, #225, #226. #272 rozliczone. Konkretni recenzenci wskazani w wątkach PR.
- Odbiór #230 i #204: podlinkować rzeczywiste wyniki. Zasady rozliczenia w #86.

[Start](index.md) · [Bieżące zadania](16-propozycje-zadan-po-audycie.md) · [Dashboard](19-dashboard-projektu.md) · [Plan do 31 stycznia](23-plan-do-31-stycznia.md)
