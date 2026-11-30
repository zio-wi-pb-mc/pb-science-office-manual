# Plan dostawy ZIO — do 31 stycznia 2027

**Cel: wdrożony, przetestowany i odebrany system.**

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

## Etapy prac i kryteria odbioru

| Orientacyjny okres | Etap | Sprawdzamy |
|---|---|---|
| **W najbliższych dniach** | Uzgodnienie współpracy i kontraktu | Liderzy ustalają identyfikację projektu, granice prac E/F/C, B/F, D/F i A/F oraz kto odpowiada za integrację. Zapisują obecny wynik Demo PASS/FAIL i uzgadniają kolejne prace |
| **W kolejnym tygodniu** | Pierwsze przyrosty implementacji | Małe PR-y/testy dla przypisań, modelu projektów, formularzy i finansów; próba dwóch kont oraz ustalenie braków |
| **Na przełomie listopada i grudnia** | Pierwszy pokaz i przegląd współpracy | Pokaz bezpiecznych, działających funkcji; uwagi Działu Nauki i uzgodnienie zakresu potrzebnego do odbioru; ocena współpracy między zespołami |
| **Na początku grudnia** | Projekty w PostgreSQL | Model/migracje, właściwy typ/rok/projekt, F3 i F4 bez odczytu z `SyntheticProject` |
| **W pierwszej połowie grudnia** | Operacje na projektach i F01 | Operator tworzy/edytuje projekt; F01 przechodzi tworzenie, zapis i ponowny odczyt, kontrola właściciela |
| **Przed przerwą świąteczną** | Główna ewidencja finansowa | Trwałe plany, rezerwacje, wydatki, saldo i korekty; testy finansów |
| **Na początku stycznia** | Eksport i migracja próbna | Raport CSV/druk z bazy; importer z walidacją, idempotencją i raportem niezgodności |
| **Po domknięciu funkcjonalności** | Feature freeze | Wszystkie wymagane funkcje gotowe do testów, zgłoszone luki mają jasny status |
| **Około połowy stycznia** | Wdrożona aplikacja | System działa w uzgodnionym środowisku, dostępne konta, migracje i backup |
| **W drugiej połowie stycznia** | Testy użytkowników i odbiór | Pracownicy Działu Nauki przechodzą scenariusze i zgłaszają poprawki |
| **Przed odbiorem końcowym** | Retesty i stabilizacja | Bezpieczeństwo, backup/restore, odtwarzalny instalator, instrukcja operatora |
| **31.01** | **Gotowy system** | Aplikacja wdrożona, przetestowana i odebrana |

## Krytyczna ścieżka

1. **E/F:** dostęp per projekt ([#173](https://github.com/zio-wi-pb-mc/pb-science-office/issues/173)). Bez tego nie ma bezpiecznego demonstratora.
2. **F/C:** usunięcie blokady `DEBUG=False` ([#219](https://github.com/zio-wi-pb-mc/pb-science-office/issues/219)) i test użytkownika, nie tylko health.
3. **F/D:** kanoniczny model projektu ([#220](https://github.com/zio-wi-pb-mc/pb-science-office/issues/220)) jest wymagany przez CRUD ([#221](https://github.com/zio-wi-pb-mc/pb-science-office/issues/221)), finanse ([#214](https://github.com/zio-wi-pb-mc/pb-science-office/issues/214)) i importer ([#216](https://github.com/zio-wi-pb-mc/pb-science-office/issues/216)).
4. **B:** F01 [PR #222](https://github.com/zio-wi-pb-mc/pb-science-office/pull/222)/[PR #223](https://github.com/zio-wi-pb-mc/pb-science-office/pull/223)/[PR #224](https://github.com/zio-wi-pb-mc/pb-science-office/pull/224) jest scalona; pozostał odbiór integracyjny, nie kolejny model.
5. **A/F/D:** zapis finansowy → raporty i importer docelowy. Rozwijamy zapis danych i pełny przebieg operacji w rzeczywistej bazie.
6. **C + uczelnia:** hosting, dostęp, bezpieczeństwo środowiska, backup i sposób przekazania — uzgodnić teraz, nie w styczniu.

**Etapy pośrednie planujemy elastycznie, na podstawie postępów i zależności między zespołami.**

**Ryzyko terminowe:** dla ograniczonego, uzgodnionego zakresu plan może być wykonalny przy sprawnej integracji. Pełnego zastąpienia wszystkich funkcji legacy nie potwierdza aktualny stan repozytorium. Zakres musi zostać zatwierdzony przez Dział Nauki, bez dodawania nieustalonych nowych formularzy.

## Propozycje kierunków A–F

| Zespół | Praktyczny wkład do wyboru |
|---|---|
| **A** | Reguły i zapisy finansowe, test salda, eksport |
| **B** | Integracja F01 i następne uzgodnione formularze/operacje |
| **C** | Demo/E2E, wdrożenie, backup, instrukcje operatora |
| **D** | Import do ORM, zgodność danych, porównanie z legacy |
| **E** | Przypisania, role i brak dostępu do cudzych danych |
| **F** | Projekty w bazie, CRUD, integracja budżetu i Demo |

Każdy zespół wybiera sensowne zadania, a wspólnym kryterium jest **działający, sprawdzalny rezultat** i końcowy odbiór aplikacji.

[Roadmap zespołów](21-roadmap-3-tygodnie.md) · [Audyt legacy](22-audyt-legacy-parity.md) · [Dashboard](19-dashboard-projektu.md)
