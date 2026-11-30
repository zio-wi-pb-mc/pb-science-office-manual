# Roadmapa zespołów A–F — 30 listopada 2026

**Stan 30.11.2026:** `dev` = `aa93c8f8`, [CI PASS](https://github.com/zio-wi-pb-mc/pb-science-office/actions/runs/45660791018). Studenci zintegrowali [#235](https://github.com/zio-wi-pb-mc/pb-science-office/pull/235), [#237](https://github.com/zio-wi-pb-mc/pb-science-office/pull/237) i [#236](https://github.com/zio-wi-pb-mc/pb-science-office/pull/236). Niezależny odbiór Demo [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) jeszcze trwa (brak raportu końcowego).

## Najbliższe dni i kolejny tydzień

| Zespół | Najbliższe dni | Następny etap |
|---|---|---|
| A | [#248](https://github.com/zio-wi-pb-mc/pb-science-office/pull/248) sprawdzić integrację z dev i peer review; następnie [#250](https://github.com/zio-wi-pb-mc/pb-science-office/pull/250) → [#251](https://github.com/zio-wi-pb-mc/pb-science-office/pull/251) → [#252](https://github.com/zio-wi-pb-mc/pb-science-office/pull/252) | Odbiór finansów i saldo, raporty [#215](https://github.com/zio-wi-pb-mc/pb-science-office/issues/215) |
| B | F02: [#261](https://github.com/zio-wi-pb-mc/pb-science-office/pull/261) → [#262](https://github.com/zio-wi-pb-mc/pb-science-office/pull/262) → [#263](https://github.com/zio-wi-pb-mc/pb-science-office/pull/263); #263 przenieść z main, ograniczyć diff | Testy #244/#245, odbiór obu formularzy |
| C | [#246](https://github.com/zio-wi-pb-mc/pb-science-office/issues/246) odbiór na dev; [#239](https://github.com/zio-wi-pb-mc/pb-science-office/pull/239) raport F01; [#230](https://github.com/zio-wi-pb-mc/pb-science-office/issues/230) niezależny backup/restore | Staging #217 po udostępnieniu VM; naprawa [#247](https://github.com/zio-wi-pb-mc/pb-science-office/pull/247) i wsparcie SAML2 |
| D | [#259](https://github.com/zio-wi-pb-mc/pb-science-office/pull/259) review adaptera, uzgodnić tożsamość w różnych latach | Próbny import zanonimizowanego dumpa poza repo; finanse po #248–252 |
| E | #240 ograniczyć do brakujących poprawek na dev; #120/#181 kontrakt ról | [#249](https://github.com/zio-wi-pb-mc/pb-science-office/issues/249) lokalny test SAML2 i metadane; uprawnienia operatora i finansów |
| F | #254 usunięcie fallbacku, [#257](https://github.com/zio-wi-pb-mc/pb-science-office/pull/257) konflikt/CI, #256 wydziały | Odbiór #221, wsparcie integracji A/D, poprawki po #246 |

Prace zależne przygotowujemy równolegle. Studenci scalają własne PR-y po review i zielonym CI. Wydanie do main wykonuje prowadzący.

## Pokaz i serwer testowy

Najpierw #246 na zintegrowanym dev: dwa konta, CRUD, F01 i kontrola dostępu. Staging i SAML2 rozwijamy równolegle. Proponowany adres `nauka.pb.edu.pl/test/`, dostępność VM do potwierdzenia. Pokaz na danych syntetycznych; dump legacy wyłącznie w izolowanym środowisku po sprawdzeniu anonimizacji.

## Bramki terminowe

| Termin | Kryterium |
|---|---|
| **Najbliższy termin po odbiorze #246** | Ograniczony pokaz F01, listy/szczegółów/budżetu i ewentualnie CRUD — **tylko jeśli #246 potwierdzi PASS** |
| **Początek grudnia** | Odbiór zintegrowanych projektów i CRUD, naprawa uwag z odbioru F01 |
| **18.12** | Podstawowe operacje finansowe na trwałych danych i sprawdzony bilans |
| **08.01** | CSV/raporty i importer z kontrolą jakości |
| **15.01** | Planowany feature freeze uzgodnionego zakresu |
| **Druga połowa stycznia** | Testy użytkownika, bezpieczeństwo, hosting, backup i dokumentacja operatorska |
| **31.01** | Odbiór i przekazanie działającej aplikacji |

**Ryzyko biznesowe:** nie potwierdzono pełnego pokrycia legacy. Przy pierwszym pokazie Dział Nauki powinien wskazać zakres MUST (w tym F02, role, operacje i raporty), a nie zakładać wykonanie wszystkich opisanych formularzy.

[Start](index.md) · [Bieżące zadania](16-propozycje-zadan-po-audycie.md) · [Dashboard](19-dashboard-projektu.md) · [Plan do końca stycznia](23-plan-do-31-stycznia.md)
